# Supply-Chain Hardening — A Blueprint

> English version · Deutsche Fassung: [[Supply-Chain-Hardening-Blueprint]]

> **Purpose of this document:** a description of how we hardened our build and
> release chain against supply-chain attacks. Deliberately product-neutral —
> meant as a reusable template for any application with an automated build and
> release pipeline.

## 1. Why now

In March 2026, more than 2,500 companies and over 400,000 CI/CD pipelines were
attacked through a single compromised open-source component. The pattern: a
tool that build pipelines fetch unchecked in whatever version is "latest" was
replaced with a malicious build. The malware then ran automatically inside the
victims' release processes and stole credentials and signing keys — **without a
single line changing in the victims' own code.**

The attack worked because pipelines reference third-party components through
*mutable* pointers ("take version 4", "take the latest") instead of
*immutable* ones:

![Attack-path diagram](https://raw.githubusercontent.com/bl0rb/PaddleDoc/main/docs/diagrams/supply-chain-angriffspfad-en.svg)

The decisive moment is **step 3**: the unverified fetch. Everything before it
happens outside our sphere of influence — everything after it is mere
consequence. That transition is exactly where this blueprint intervenes.

## 2. Protection goal

**No part of our build and release process may change without that change
showing up on our side as a visible, review-required code change.** An attacker
who compromises a supplier must not automatically reach our deliverables.

## 3. The five measures in detail

### M1 — Immutable references for pipeline building blocks

**The problem.** CI pipelines are assembled from third-party building blocks
(checkout, build tooling, publish steps), usually referenced through version
labels like `@v4`. Technically, such a label is nothing but a *movable
pointer*: the vendor — or an attacker holding the vendor's credentials — can
repoint it at any time, and every pipeline referencing it will happily execute
the new code on its next run. Repointing already-released version labels was
the core of the incident, and there were real precedents involving widely used
CI components before it.

**The measure.** Every third-party building block is pinned to the
*cryptographic fingerprint* (commit hash) of an exact, reviewed state. A
fingerprint cannot be repointed: it *is* the content. The human-readable
version stays next to it as a comment so the reference remains legible.
Completeness matters: the rule applies to *all* pipelines — the inconspicuous
ones (docs builds, helper workflows) run with the same privileges as the
prominent ones.

**Effect and effort.** A compromised vendor can no longer reach our pipeline
without a visible change appearing on our side first. One-off migration effort
per application: under an hour; ongoing upkeep is handled by the automation in
M5.

### M2 — Authenticity checks for downloaded tools

**The problem.** Pipelines download binary tools at runtime (packaging tools,
deployment helpers) and execute them directly. Transport encryption (HTTPS)
only protects the *path*, not the *source*: if the download server or the
release artifact itself is compromised, the encrypted connection dutifully
delivers the manipulated tool — straight into a pipeline that then continues
with publishing privileges.

**The measure.** For every tool fetched at runtime, the checksum (SHA-256)
*published separately* by the vendor is recorded in the pipeline code. Before
execution, the download is verified against that checksum; any mismatch fails
the build hard ("fail closed"). A tool update thereby becomes a visible
two-line diff: new version, new checksum.

**Effect and effort.** A manipulated artifact — whether through compromised
distribution infrastructure or a swapped release — is detected *before* it
runs. Effort: a few minutes per tool, once.

### M3 — Full hash-locking of product dependencies

**The problem.** The shipped product consists largely of third-party packages —
not just the ones named directly, but a tree of dozens to hundreds of
*transitively* pulled-in packages. Every unpinned spot in that tree means the
next build may contain different code than the last one, without anyone having
changed anything. The incident also demonstrated that package ecosystems can
execute code *at install time* — a poisoned package never needs to be imported
to do damage.

**The measure.** A lock file freezes the *entire* dependency tree: every
package with its exact version *and* the checksums of its artifacts.
Installation runs in strict mode: any artifact whose checksum is missing or
different fails the build — even at an *unchanged version number*. That closes
the second, subtler attack class: swapping an already-published artifact.

Two practical details decide how much this is worth. **First**, the lock file
is generated and validated in exactly the environment that builds the real
releases (same OS, same architecture, same interpreter) — dependency
resolution is platform-dependent, and a lock produced on a developer laptop
can resolve differently in the release build. **Second**, strict resolution
surfaces real inconsistencies: in our case, the newest release of a central
package declared requirements that contradicted those of its own
sub-dependency — the previous unpinned build had silently "somehow" resolved
that conflict for years. The lock makes such states visible and decidable
instead of leaving them to the luck of the individual install run.

**Effect and effort.** Builds become reproducible; neither a malicious new
version nor a swapped old artifact reaches the product unnoticed. One-off
effort: a few hours including validation in the build context; from then on,
M5 maintains the file.

### M4 — A quality gate in front of every release

**The problem.** In many pipelines a single signal — pushing a release tag —
is enough to trigger publication. The incident showed that precisely this
signal can be forged. And even without an attacker: a release that ships
untested is an operational risk.

**The measure.** Before actually publishing, the release pipeline runs the
complete automated verification suite — tests, static analysis, build checks —
on *exactly the state* that is about to be released. Only a fully green run
unlocks the publish steps. The release signal alone no longer moves anything.

**Effect and effort.** A manipulated — or simply broken — state can no longer
be published "silently". Cost: a few extra minutes per release, spent on
exactly the verification the release process exists for.

### M5 — Controlled instead of automatic updates

**The problem.** Pinned states age. Introducing pinning without an update
process trades supply-chain risk for the security risk of outdated components —
and taking updates automatically reopens the door just closed: the incident
spread precisely through unchecked adoption of "the latest".

**The measure.** An automated service checks all pinned references weekly —
pipeline building blocks, product dependencies, base images — and files a
*review-required change request* for every available update: a visible diff,
links to the release notes, an automatic test run. Nothing is adopted without
human review; auto-merge is disabled. The service also maintains the
fingerprints from M1 and the lock files from M3 — it keeps the hardening
operable instead of letting it rot.

**Effect and effort.** Security and currency stop being a trade-off. Ongoing
effort: the weekly review of the proposals — minutes, not hours, and every
minute spent is documented diligence.

### Enforcement points at a glance

Every measure has a clear enforcement point, an enforcing party and a moment
in time — that is what separates a catalog of controls from a statement of
intent:

![Control-catalog diagram](https://raw.githubusercontent.com/bl0rb/PaddleDoc/main/docs/diagrams/supply-chain-massnahmen-en.svg)

## 4. Before / after

| Reference point | Before | After |
|---|---|---|
| CI building blocks (actions) | version label, movable after the fact | commit fingerprint, immutable (M1) |
| Runtime tools | downloaded and executed unchecked | checksum verification before execution (M2) |
| Product dependencies | partly unpinned, "latest wins" | version + checksum, incl. transitive packages (M3) |
| Release trigger | release signal suffices | release signal **and** green verification run (M4) |
| Updates | implicit with the next build | explicit, review-required change requests (M5) |
| A change at a supplier | flows in invisibly | shows up as a visible code change on our side |

## 5. Quality assurance of the rollout

Every pinned fingerprint was independently verified against its original
source, every checksum against the vendor's official publication, and the
installability of the locked dependencies was tested in the real build context
before the changes were adopted. The first real release after the migration
went through the hardened chain end to end — including the quality gate and
hash-verified installation of every locked package.

## 6. Limits and residual risk

Honesty is part of any security concept worth relying on. What this blueprint
does *not* do:
![Residual-risk diagram: what each layer catches — and what remains](https://raw.githubusercontent.com/bl0rb/PaddleDoc/main/docs/diagrams/supply-chain-restrisiko-en.svg)


- **Compromise before pinning.** Pinning a state that was already malicious
  pins the damage with it. These measures freeze trust — they do not create
  it. Reviewing new states (M5) remains the place where trust is earned.
- **Quality of the human review.** M5 replaces automatic adoption with a human
  decision. If every proposal is approved unread, the benefit evaporates.
- **Compromise of our own accounts.** Whoever gains write access to our
  repository or registry bypasses the supply-chain controls. Other layers
  address that: short-lived minimal-privilege tokens, tag/branch protection,
  two-factor authentication.
- **Runtime behaviour.** The measures secure the way *into* the artifact. What
  a legitimately included package does at runtime is out of their scope.

## 7. Extension stages (optional, recommended)

- Protecting release tags and the main branch against retroactive
  overwriting (a platform setting, not code).
- Pinning base container images by fingerprint.
- Eliminating "latest" defaults from deployment configurations.
- Cryptographically signing our own published artifacts.

## 8. Applying it to another application — checklist

1. **Inventory:** record every place the pipeline fetches third-party content
   (CI building blocks, tool downloads, package installs, base images).
2. **M1:** switch CI building blocks to commit fingerprints; keep the version
   number as a comment for readability.
3. **M2:** record the official checksum for every tool download.
4. **M3:** raise unpinned installs to exact versions and move them into a
   hash-locked dependency file; validate in the real build context.
5. **M4:** make the publish pipeline depend on the full verification run.
6. **M5:** enable automated update proposals (without auto-merge) — they also
   maintain the fingerprints from M1 and the locks from M3.
7. **Verification:** independently re-check fingerprints and checksums against
   the original sources before adopting the changes.

Initial effort is in the range of a few hours per application; the ongoing
effort is the weekly review of update proposals.

---

*Source on the incident: CloudSEK, "AI Supply Chain Breach — 2,500 Companies,
434,000 CI/CD Pipelines" (March 2026).*
