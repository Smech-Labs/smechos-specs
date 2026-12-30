# SmechOS Rolling: design draft v0.1

Author: Smech. Date: 2026-12-18. Status: draft for discussion, nothing here is built yet.
Development is closed until RC5 is released: no outside contributors. The repositories themselves are public.
Numbers marked (unmeasured) are guesses until the build-closure measurement in section 4 is done.

## 1. What this is

SmechOS Rolling is a fork of Fedora Rawhide, rebuilt from source in our own build system, published
from our own RPM repository, with a vanilla KDE Plasma and our own branding. It is not a re-skin of
Fedora and it does not use Fedora's repositories at runtime.

Why we are doing it:
- Stop maintaining a whole operating system from scratch (toolchains, cross-compile pipeline, hundreds
  of hand-written recipes). Almost none of that is what makes SmechOS different.
- Move the packaging work onto the Fedora/RPM ecosystem and its tooling, so our effort goes into the
  parts that are ours: policies, desktop choices, packaging decisions, gating and QA.
- Keep running third-party software built for Fedora/RHEL (Chrome and the like).

What stays unique to SmechOS: KDE Plasma defaults and vanilla theming, branding, our release
gating (two channels), our package manager front end, our software center backend, and our policy
choices (for example classic sudo, GNU coreutils, iwd).

Non-goals: rebuilding all of Fedora (we rebuild the closure of what we ship), RHEL compatibility as a
distribution target, and anything that changes the current RC4 line.

## 2. Decisions already made (by Smech)

1. Fork Rawhide, rebuild its source packages, no stock Rawhide repositories at runtime.
2. Two release branches, in the way Rawhide and f45 are branches in Fedora: `rolling-testing`, then `rolling`.
   Each branch has its own repository. There are no `-nonfree` branches or repositories (Smech, 2026-12-18). A system follows one branch.
   New builds land in `rolling-testing` and reach `rolling` only after the holding period and the promotion gate
   (section 5). Both branches are bleeding-edge: both follow Rawhide's versions. `rolling` is the same stream a
   few days to two weeks later and gated, not a stable or long-term-support release, and the docs must never
   describe it as one.
3. Vanilla KDE: build Plasma from upstream KDE tarballs, no Fedora KDE SIG branding or defaults. The login
   manager for KDE is Plasma Login Manager (`plasma-login-manager`), not SDDM; `sddm` is not built or shipped.
4. Distribution tag `.smech1` (macro `%dist`).
5. Keep ABI compatibility and bug-for-bug compatibility with Fedora so Fedora/RHEL-targeted software runs.
6. Rewrite `spk` to use the RPM package format.
7. Our own Discover (software center) plugin, no PackageKit.
8. RPM repository at `rpm.smechlabs.org`, stored in a 150 GB Hetzner Object Storage bucket (section 5), not on the
   CX33. `pkg-worker` is deprecated only after RC5 ships. RC5 can release at any time, because RC5 is where the
   rolling setup becomes the product.
9. Public identity is the pseudonym "Smech" (legal name appears only on the Fedora account for the FPCA).
10. We follow the Rawhide branch (`SMECH_BASE_FEDORA=rawhide`), never a numbered Fedora release, for as long as
    that serves us (see "Not married to Fedora" in section 4).
11. The product name is just "SmechOS" (`PRETTY_NAME`), with no `VARIANT` / `VARIANT_ID` in `os-release`.
    The desktop is chosen by installed meta-packages, so more than KDE can follow later.
12. `VERSION_ID=rolling` (no numeric version, no `IMAGE_VERSION`). `BUILD_ID` does not exist as a field on the
    continuously moving branches; on a `snappy` snapshot it is the snapshot date (`YYYYMMDD`) and `VERSION_ID` is set
    to the same value (Smech, 2026-12-19).
    `PRETTY_NAME` is `SmechOS Rolling` on `rolling`, `SmechOS Testing Branch` on `rolling-testing`, and
    `SmechOS Snappy <date>` on a snapshot, where `VERSION_ID` is also the date. `NAME` and `ID` are `smechos`.
    No `SUPPORT_URL` (not commercial).
13. Documentation lives at github.com/Smech-Labs/smechos-docs. The current pages describe RC4 and will be
    rewritten for the new base; the RC4 version is preserved (tag or branch) while RC4 is supported.
14. Build system is our own Koji cluster with MIT Kerberos authentication. SmechOS is a fork of Fedora that is
    not coupled to it (section 4); SSINCL work will not resume (section 13).
15. No DNF in the product. RPM components stay (librpm, libsolv, ...), `spk` is the package manager, and
    every system pulls from `rpm.smechlabs.org` (section 7).

## 3. Identity (os-release and friends)

```ini
# on rolling (rolling-testing differs only in PRETTY_NAME="SmechOS Testing Branch")
NAME="smechos"
PRETTY_NAME="SmechOS Rolling"
ID=smechos
ID_LIKE=fedora
VERSION_ID=rolling
ANSI_COLOR="0;38;2;80;140;220"
DEFAULT_HOSTNAME="smechos"
CPE_NAME="cpe:/o:smechlabs:smechos"
HOME_URL="https://smechlabs.org/"
DOCUMENTATION_URL="https://github.com/Smech-Labs/smechos-docs"
BUG_REPORT_URL="https://github.com/Smech-Labs/smechlabs-issues/issues"
SMECH_BASE_FEDORA=rawhide
SMECH_CHANNEL=rolling
```

`SMECH_CHANNEL` is `rolling`, `rolling-testing` or `snappy` (Smech, 2026-12-19). On a `snappy` snapshot
(`smechos-release` flavor `snappy`) the lines change: `PRETTY_NAME="SmechOS Snappy 20261219"`, `VERSION_ID=20261219`,
`SMECH_CHANNEL=snappy`, and two new fields appear: `BUILD_ID=20261219` and `SMECH_BUILD_ID=20261219T143005Z`, the snapshot's
build date **and time in UTC** (`YYYYMMDDTHHMMSSZ`). `SMECH_BUILD_ID` exists **only on Snappy**, like `BUILD_ID`: on the moving
branches there is **no `BUILD_ID` and no `SMECH_BUILD_ID` field at all**.
No `LOGO` yet (the icon package does not exist) and no `SUPPORT_URL` (not commercial).

- `VERSION_ID=rolling` is the release identifier (allowed by the os-release format: lowercase letters, digits,
  `.`, `_`, `-`). `BUILD_ID` is absent while the system follows a moving branch and is the snapshot date of the installed
  state once it is on a `snappy` snapshot (`BUILD_ID=20261219`), which is what that field is for. The file follows
  `os-release(5)` and is checked at package build time.
  Risk: some vendor scripts compare `VERSION_ID` as a number (for example "is it at least 40"). Fedora's own
  value is numeric, so `rolling` can break such scripts. The real-software gate (section 5, item 7) must
  include a check for this, and the failures found become documented exceptions or fixes.
- `PRETTY_NAME="SmechOS"` on purpose, and there is no `VARIANT` / `VARIANT_ID` at all: nothing in
  `os-release` names a desktop, because SmechOS will grow beyond KDE. Which desktop a machine runs is
  decided by the installed packages (for example a meta-package such as `smechos-desktop-kde`), not by the
  identity file. "Rolling" is the release model (`VERSION_ID`), not part of the name. Fedora's own
  `VARIANT_ID` is not part of the compatibility contract; if a vendor tool ever needs it, add it then.
- `SMECH_BASE_FEDORA=rawhide` names the branch we follow, not a release number. When a Fedora release
  (for example 46) branches off and becomes stable, SmechOS must not turn into that release. It keeps
  tracking Rawhide, which moves on to the next generation. The numeric generation of the current snapshot
  is recorded in the snapshot metadata and in the release package macros, not in this field.
- The release package `smechos-release` (name to confirm) must also:
  - provide `system-release` and `system-release(releasever)`, because dnf derives `$releasever` from it
    and vendor repo files use that variable. Open question: which number vendor repos should see
    (the Rawhide generation, or the newest stable Fedora). See section 9.
  - ship `/usr/lib/rpm/macros.d/macros.dist` with `%dist .smech1` and also keep `%fedora <N>` and `%fc<N>`
    defined, because unmodified Fedora specs test `%{?fedora}`. Without them many specs build differently.
  - ship `/etc/system-release`, `/etc/system-release-cpe`, and decide whether `/etc/redhat-release` exists
    (some vendor scripts read it). The text must not say "Fedora".
- Branding assets live in `smechos-logos` and `smechos-backgrounds`, never in the release package.

## 4. Sources and rebuilding

- Source of truth: Fedora's dist-git (spec, patches) plus the source tarballs from Fedora's lookaside
  cache, verified against the hashes in each package's `sources` file. An import robot mirrors both into
  our own git forge, one branch per package, with our delta kept as a small patch queue on top
  (like Ubuntu/Debian derivative workflows).
- **Rule (Smech, 2026-12-19): no SmechOS system is allowed to touch Fedora's repositories. SmechOS is the gatekeeper of
  Fedora packages.** Everything a SmechOS system installs comes from `rpm.smechlabs.org`, built by our pipeline and
  promoted by our gate; nothing is fetched from Fedora's mirrors, Koji or Copr at runtime. Consequences: Fedora's
  repository packages (`fedora-repos*`) are obsoleted by `smechos-release` and never shipped; the only Fedora
  repositories we read are the source of our builds (dist-git and the lookaside cache, by the import bot and the Copr
  scripts, never by an installed system) and the Stage 0 build roots; the Rawhide-to-SmechOS migration runs with Fedora
  repositories disabled; tools that enable or add Fedora repositories on a SmechOS system are refused (to build into
  spk as a policy check: a repository whose URL points at Fedora's infrastructure is not enabled).
- **Direction (Smech, 2026-12-19): SmechOS rebuilds Fedora's packages, de-opinionated and debranded towards upstream
  vanilla.** Debranded: no Fedora names, logos, URLs or artwork. De-opinionated: where Fedora or its SIGs changed an
  upstream project's default behavior (configuration defaults, enabled features, policy patches), SmechOS ships the
  upstream behavior instead, unless the change is needed to build or integrate on this system (then it is kept,
  documented and sent upstream). The class names in the recipes README follow this: `branding` and `vanilla` are
  dropped, `build-fix` and `integration` are kept small. The decision for each Fedora patch or default is recorded in
  the package's PROVENANCE file; when in doubt the recipe is checked against upstream, not against Fedora.
- Delta policy: keep the delta from Fedora as small as possible. Keep every Fedora patch that changes
  behavior (bug-for-bug). Drop only branding. Anything else we change is recorded as a deliberate deviation
  with a reason.
- Scope: not all of Fedora. We compute the build closure of our install set (KDE plus the base system)
  and rebuild that. The first task is to measure it: number of source packages, build time on our builders,
  storage per snapshot (all unmeasured).
- KDE: Plasma, Frameworks and Gear come from upstream tarballs (download.kde.org, GPG-verified), with specs
  derived from Fedora's specs. Every Fedora KDE patch and file is classified into: branding (drop), build fix
  for current Rawhide (keep, send upstream), integration glue such as PAM/polkit/SDDM/SELinux (keep or adapt).
- Per-package provenance file: upstream URL, checksum and signature, the Fedora commit we derive from,
  and our delta. Credit upstream and Fedora in the spec headers (Fedora specs are MIT by default; check each).
- Bootstrap in stages:
  - Stage 0: Fedora's own binaries as the build environment.
  - Stage 1: rebuild toolchain and base first (glibc, gcc, binutils, rpm, systemd, ...), then the rest.
  - Stage 2: rebuild everything again using Stage 1 output, to prove nothing depends on Fedora binaries.
  - Order of work (Smech, 2026-12-18): Stage 0 runs first on Copr (CommuHost later), wave by wave, to prove the pipeline,
    the mock/buildroot config and the `.smech1` tag. Only after that works: bootstrap our own kernel, then re-bootstrap
    Stage 0 against our own dependencies (that is Stage 1 above, with our kernel and our packages as the build root). The re-bootstrap includes systemd: it is rebuilt
    in the new base too, not carried over from the Stage 0 result (Smech, 2026-12-18).
- Build system: **Koji**, Fedora's own, run as our own cluster (decision by Smech). It is the same system
  Fedora builds with, which helps bug-for-bug compatibility, and it brings dependency-ordered rebuilds
  (`kojira`), tags, and repository generation. Authentication through **MIT Kerberos** (our own KDC).
  Rough shape: a hub and database (can live on the CX33, which only serves, never builds), `kojid` builder
  hosts running `mock` (local machines for now, separate from the hub), `kojira`, and `kojiweb`. Koji and
  Kerberos are real operations work (backups, keys, upgrades, monitoring); plan time for them.
  Earlier suggestions (OBS, a mock scheduler) are dropped.
- Fedora tooling we host (decision by Smech, 2026-12-18): once the infrastructure exists, SmechOS hosts most of
  the Fedora tooling it needs: **Koji** for the distribution builds and **Copr** for test builds and side
  repositories, plus the pieces around them (Kerberos, signing, the repository, and whatever else turns out to
  be needed). **Forgejo is the exception**: the forge is **GitLab**, not Forgejo. That GitLab is **Redodo**, Smech
  Labs' own self-hosted GitLab (already planned), which also becomes the home of the recipes and tools.
  Consequences to work out: identity is **MIT Kerberos** (decision by Smech, 2026-12-18: switch from SLAS to
  Kerberos, because most Fedora tools expect Kerberos), run as **FreeIPA** (decision by Smech, 2026-12-18): an
  MIT KDC plus a directory, a CA and a web UI, "Active Directory for Linux", which removes most of the
  administration pain of plain MIT Kerberos. One realm serves Koji, `fedpkg`-style tools and ssh (GSSAPI).
  FreeIPA also fits a later plan of Debian-style **porter boxes**: shared machines that porters log in to, with
  central users and groups, ssh keys, host-based access rules and sudo rules, all managed in one place. Decisions
  needed before installing: the realm name (conventionally the uppercase domain, for example `SMECHLABS.ORG`; it
  cannot be renamed later), the IPA server hostnames, and the base the IPA servers run on (a bleeding-edge
  Rawhide base makes IPA upgrades riskier than a stable one; the CX33 is too small and shared for it). Redodo runs **SmechLab**, Smech Labs' own fork of GitLab (the same approach as SLAS for Authentik:
  fork the open core, no paywalls, paid-tier features rebuilt clean-room from public documentation), so web
  sign-in with Kerberos is a feature of SmechLab itself, not a gap. Copr is a larger service than Koji to run
  (frontend, backend, dist-git, signing, builders) and needs its own operations plan; the import bot, which
  authenticates as a GitHub App today, needs a GitLab equivalent (project access tokens or an OAuth
  application) when the recipes move; Koji and Copr take their sources from GitLab URLs. Until then
  `smech/hybris` and `smech/kmcpclientinspector` live on Fedora's Copr and the recipes live on GitHub.
- **Not married to Fedora (Smech, 2026-12-19).** SmechOS follows Fedora Rawhide because that is useful today (Fedora
  applications and ABI run, and Rawhide users can upgrade with DNF), not because it is bound to it. If Fedora does
  something Smech does not like, SmechOS is free to diverge: for one package (carry our own recipe and stop importing
  Fedora's), for a whole subsystem, or completely, as a hard fork that keeps going while Fedora moves on. What makes this
  cheap: our recipes repository is the source of truth for what we build (the upstream-rebuild repository and the import
  bot are one way to get recipes, not a dependency), and we own the build infrastructure, signing keys and repositories.
  A divergence is a deliberate, recorded decision (PROVENANCE `delta` class and a note here), and it states which
  compatibility promise of section 6 it gives up; those promises hold while we follow Fedora.
- Independence: the independence that matters comes from owning
  the build infrastructure (Koji, Kerberos, signing keys, the repository), not from maintaining a separate
  distribution from scratch. SSINCL is closed (see section 13); its ideas are reused here where they help.
- The full stack and Pulp's role (Smech, 2026-12-18): once the infrastructure exists, SmechOS hosts almost the whole
  Fedora stack: Koji, Copr, FreeIPA (identity, with Kerberos) and the forge (SmechLab on Redodo), but **not Bodhi**
  (see below). Pulp serves `rpm.smechlabs.org` for now, as the RPM repository manager with versions, publications
  and distributions. When Koji-fed composes and the mirrors take over the distribution repositories, Pulp is downgraded to what
  Copr uses it for: storage for Copr's results. So the tooling around Pulp (`smechos-repo`) should stay thin and
  must not become a second, Pulp-specific build system.
- **No Bodhi, now or later (Smech, 2026-12-18, final):** Bodhi is meant for stable releases (updates-testing
  soaking, karma, per-release update streams), and Rawhide, which our two branches resemble, does not use it for
  its flow. Fedora's user-facing hosting is Bodhi plus mirrors; ours is the same shape without Bodhi: Koji only builds
  (`kojira` makes the internal build-root repositories); promotion is a Koji tag move done by our own pipeline
  (state machine, status tracker, CI gate and holding-period timer, section 5); a compose job runs `createrepo_c`
  against the tag, signs on the server and publishes the user repositories (`rolling-testing`, `rolling`); the result
  is copied with rsync to a master mirror and spread by MirrorManager (metalinks) and mirrors or a CDN. Pulp is not
  part of that chain; it stays Copr's storage. Until that stack exists, Pulp (and `smechos-repo`) hold the line.
  Revisit only if the project ever adds frozen, stable release branches (Smech: not planned).
- R2 mirror in front of the origin (Smech, 2026-12-18): a second R2 bucket (`smechos-rpm-cache`) serves the
  repository directly to clients through its custom domain (`rpm.smechlabs.org`); a Worker (`smechos-rpm-cache`, in
  `smechos-repo-tools/worker/`) only fills it: on a schedule it copies new metadata and packages from the origin
  (`rpm-origin.smechlabs.org`, Caddy + Pulp; one label deep because the free Cloudflare edge certificate covers no two-level names) into R2, verified by checksum, with `repomd.xml` written last. Reads never
  touch the Worker or the origin, so no Workers request quota applies and the origin stays small and private. The
  Worker never deletes: withdrawing a package means deleting its R2 object (and the old Pulp publications). R2 plus
  Workers is also the sanctioned way to serve large non-HTML content on Cloudflare.
- Branding of our services: every service carries the Smech Labs logo already used on GitHub, plus a text name
  (for example "COPR"; other nicknames as they are chosen), with no Fedora or Red Hat artwork.
- **Service names (Smech, 2026-12-18):**

  | Fedora service | Our name |
  | -------------- | -------- |
  | Copr | Smech Labs CommuHost |
  | Pungi (compose) | Smech Labs RepoHost |
  | GitLab | Redodo (unchanged; runs SmechLab) |
  | dist-git | Smech Labs Dist-Git |
  | Lookaside cache | SLLCS (Smech Labs Lookaside Cache Service) |
  | fedpkg / rpkg | `slpkg`: a fork of fedpkg with our defaults (dist-git, lookaside, Koji, branches) in place of Fedora's |
  | Fedora Review | Smech Labs Review |
  | Fedora Docs | Smech Labs Docs (the same docs toolchain Fedora uses, plus our own sections) |
  | Wiki | Smech Labs Wiki |
  | Discussion / Discourse | Smech Labs Discussions |
  | Bugzilla | Smech Labs Bugs |
  | Koji | Smech Labs SproutHaven |
  | FreeIPA | Smech Labs Login |
  | MirrorManager | Smech Labs Mirror Manager (SLMM) |

  **Infra bucket list (Smech, 2026-12-19): add the lookaside cache, for Koji.** SLLCS is the lookaside cache that Smech Labs
  SproutHaven (Koji) and Smech Labs Dist-Git read source tarballs from (the same job as Fedora's `src.fedoraproject.org`
  lookaside: files stored under name, file, hash type and hash). It is also what `slpkg` uploads to. Today the import bot
  and the Copr source script read Fedora's lookaside instead. Not built; place it on the bucket list with the other
  hosted services (Koji, Dist-Git, FreeIPA, MirrorManager) and do it when they are built.

  Every service in the Fedora stack now has a name. Until the services exist, the Fedora software keeps running under
  its own name (Copr is Fedora's Copr today); the new names apply once we host them. Copr stays on Fedora's
  infrastructure until our own cluster is wired up (Smech: Copr is fast for now). Pungi is named, so RepoHost is the
  compose job of the publishing chain above (it may run Pungi or a smaller `createrepo_c` job at first).
- Architectures: x86_64 first. aarch64 later (needed for the tablet work). Multilib i686: undecided.

## 5. Release branches, repository layout and promotion

`rolling-testing` and `rolling` are release branches, like Rawhide and f45 in Fedora. In dist-git each
package has both branches; in Koji each has its own tags and build target; each publishes its own repository:

```
rpm.smechlabs.org/
  rolling-testing/<arch>/             new builds land here
  rolling/<arch>/                     promoted builds only
  snappy/<YYYYMMDD>/<arch>/           immutable snapshots of rolling (only rolling), kept on purpose
  keys/
```

- `rolling-testing` is **always moving**, and it carries **our modified RPMs**: the builds with SmechOS's customizations
  (debranding, de-opinionating, integration patches) land there first (Smech, 2026-12-19). Because it never settles,
  it is never snapshotted; only `rolling` is.
- Both branches are bleeding-edge. `rolling-testing` is the newest build of everything; `rolling` is that
  same stream after the holding period and gate. Neither freezes versions, and neither is a stable release:
  users get new major versions of KDE and the toolchain as Rawhide ships them. (The kernel is the one
  exception: it follows our own kernel policy, section 6.) The gate lowers
  the chance of a broken update; it does not slow the stream down to a release cadence. User-facing text
  (README, releases.md, installer) says this plainly.
- Every package is rebuilt by our pipeline. There is no `-nonfree` branch (Smech, 2026-12-18): software that cannot
  be rebuilt and redistributed is not in the repositories.
- New builds are tagged into `rolling-testing`. After the holding period and the gate they are promoted to
  `rolling`. Promotion moves the existing build between Koji tags, as Fedora's updates-testing to updates
  does, so `rolling` carries the bytes that were tested. It is not a rebuild. (Open: a rebuild per branch
  would need a branch marker in the dist tag so that NVRs do not collide.)
- **Default schedule (Smech, 2026-12-19): one snapshot a month, on a random day, with a 24-hour window starting at midnight.**
  On that UTC day (00:00 to 24:00) `rolling-testing` takes in no packages, and the snapshot is taken once everything has
  graduated. The day (1 to 26) is drawn once per month and recorded. **When a window runs out, it is done again, at most
  twice more: tomorrow and the day after tomorrow, for the day that was picked** (Smech, 2026-12-19). After the third
  window there is no snapshot that month and intake stays open. Why: the packagers must not wait forever because the
  automatic schedule had problems. Built in `smechos-repo` (`auto`, `schedule`). A snapshot can still be taken by hand with a window.
- **Snapshot cadence (Smech, 2026-12-19): event-driven, not on a clock.** A snapshot is taken **after every package in
  `rolling-testing` has graduated to `rolling`**, so the snapshot is never half-baked with mixed package versions: it
  is a state in which everything that was in testing has been through the holding period and the gate and is in
  `rolling`. Open (Rawhide never sits still, so "everything has graduated" may never be true by itself): the usual way
  is a short **snapshot window**: when the quiet point is near, intake into `rolling-testing` pauses (new builds wait in
  the `source`/`building` states of the tracker), the in-flight packages graduate, the snapshot is taken from
  `rolling`, and intake resumes. **Accepted by Smech (2026-12-19): the snapshot window is fine, and a snapshot only counts
  once its window has completed**: it stops, and snapshots a complete, non-half-baked package set; an interrupted or
  failed window produces no snapshot. Cohorts (soname bumps) already move atomically, so a snapshot never splits one. The
  tracker needs a "snapshot ready" state for this, and a package that is blocked or FTBFS must be resolved, withdrawn
  or explicitly excluded before the window can close.
  **No exceptions during a window (Smech, 2026-12-19): even corrective uploads (fixes) wait while intake into
  `rolling-testing` is blocked, until the window is lifted.** There is no bypass flag; the window is bounded (24 hours,
  at most 2 repeats), so the wait is bounded too.
  **After a snapshot is made, the identity packages are built (Smech, 2026-12-19):** once the snapshot of `rolling` is
  complete, the pipeline builds the identity packages as their snappy flavor (`smechos-release` with `flavor snappy` and
  `build_date <snapshot date>`, plus the `.repo` file pointing at `snappy/<date>`, and any other package that carries
  channel or date information) and adds them to the snapshot, **swapping out their rolling equivalents** with the
  snapshot date and the Snappy-specific information (`PRETTY_NAME`, `VERSION_ID`, `BUILD_ID`, `SMECH_BUILD_ID`,
  `SMECH_CHANNEL=snappy`). The snapshot is not complete (and not published) until these are in it. Not built yet:
  the close step of `smechos-repo window` must call the Copr/Koji build for these and wait for them.
  **Done by a bot (Smech, 2026-12-19)**, not by hand. **During an HEVR or an Evert, the bot is prohibited from importing
  Snappy's identity files:** a revert takes package builds back from a snapshot into `rolling`, but never the snappy
  flavor of `smechos-release`, the snappy `.repo` file or any other identity package, so `rolling` keeps its own identity
  (`SMECH_CHANNEL=rolling`, no `BUILD_ID`) and does not turn into a Snappy system by reverting. The revert tooling
  (and spk's snapshot-only solve) must skip or refuse identity packages from a snapshot; to be covered by tests.
  **A separate bot handles HEVR and Evert (Smech, 2026-12-19):** two bots, two jobs. The snapshot bot builds the identity
  packages after a snapshot; the revert bot (own name to be chosen) carries out HEVR and Evert, and the ban on importing
  Snappy's identity files is a rule of the revert bot.
  **Freezing (Smech, 2026-12-19):** once the packages are snapshotted, and the snapshot bot has auto-generated the
  identity packages and the **provenance files** (what went in: NVRs, source commits, build ids, gate results), the
  snapshot is **frozen**: immutable from then on, never edited, re-signed or pruned. Before that point it is a
  `.partial` and does not count. Freezing is the last step of the window close, after the identity and provenance
  files are in; a failed bot step means no frozen snapshot. Provenance format and signing: to be designed.
  **Frozen solid, no backports (Smech, 2026-12-19):** nothing enters a frozen snapshot, not even a backport. Example:
  a KDE bug found in both Snappy and Rolling is fixed in Rolling first (through rolling-testing and the gate, as
  usual); Snappy keeps the bug and picks up the fix only in the next snapshot window. Consequences: no security or
  fix channel for Snappy (it is a fixed point, not a maintained branch), the revert tooling never writes into
  a snapshot, and a user who needs a fix pivots to the newest snapshot or back to `rolling`.
  A snapshot is frozen in time and **never thaws** (Smech, 2026-12-19). A change can only arrive as a new snapshot,
  either the next regular one or a Snappy-Made Snappy Snapshot (below).
- **Snappy-Made Snappy Snapshots (Smech, 2026-12-30).** A snapshot made **by hand out of an existing snapshot**, to
  ship specific changes that cannot or should not wait for the next regular snapshot. It is **not limited to security**;
  the motivating example is a critical vulnerability, such as OpenSSL in a snapshot, but any change may be a reason. A regular
  snapshot would close the `rolling-testing` queue for that one change; this does not touch that queue.
  Steps:
  1. **Duplicate** the parent snapshot. The parent itself stays frozen and is never changed.
  2. **Thaw** the duplicate.
  3. **Add** only the specific changes (the changed packages and whatever they require, such as a soname cohort).
  4. **Build the release package** for the new snapshot, the same way as for a regular snapshot, with the other
     identity packages and the provenance files. Provenance also records the parent snapshot, what changed and why.
  5. **Freeze** it. From then on it is as immutable as any snapshot.

  **Label (Smech, 2026-12-30): the date it was made**, exactly like a regular snapshot, not its parent's date. Made on
  2027-01-15, it is `SmechOS Snappy 20270115`.

  **Build base (Smech, 2026-12-30):** the changes are built against the **parent snapshot**, not against current `rolling`.

  **No gates (Smech, 2026-12-30):** the holding period and promotion gate that apply to builds on their way to `rolling`
  are skipped. It is a snapshot of another snapshot and never touches `rolling`. A change that `rolling` needs too goes
  there separately, through `rolling-testing` and the gate as usual.

  Not built yet: `smechos-repo` has no duplicate or thaw command.
- **Snappy: immutable snapshots, and the Evert (Smech, 2026-12-19).** **Only `rolling` is snapshotted** (never
  `rolling-testing`; Smech, 2026-12-19). The snapshots are **immutable**, stored in the repository destination **`snappy`** (`rpm.smechlabs.org/snappy/<YYYYMMDD>/<arch>/`;
  now, or as soon as the infrastructure exists). A system may **pivot** from the continuously moving `rolling` to a
  snapshot: it then stays on that state and moves only to the next snapshot, never to individual builds. `BUILD_ID` in
  `os-release` is absent on the moving branches and **appears as the snapshot date on Snappy**; it then changes only when a
  newer snapshot is installed. **Decision (Smech, 2026-12-19): `smechos-release` comes in flavors.** It is built once per
  branch (`--define "flavor rolling|testing"`) and once per snapshot (`--define "flavor snappy" --define "build_date
  YYYYMMDD"`); only the snapshot build sets `BUILD_ID`, and `PRETTY_NAME` follows the flavor. The flavor is part of the
  release field (`0.6.rolling`, `0.6.testing`, `0.6.snappy.20261219`). This is the one deliberate exception to "promotion moves the same bytes": `smechos-release`
  is not promoted but built per snapshot (same version, a release field that carries the date so each snapshot's
  package sorts above the previous one and `rolling`'s sorts predictably against them). Still open: the exact release
  numbering, so that pivoting from `rolling` to a snapshot and back, and an Evert to an older snapshot, all resolve with
  `distro-sync` without epoch games. Snapshots are **kept intentionally**: they are never
  pruned by the normal retention rules, and every package file a snapshot refers to is kept with it.
  **Why: the Evert (Emergency Revert).** If something fishy happens in Fedora and a bad change reaches us, we can
  deliberately downgrade `rolling` itself to a known-good snapshot that does not have the change, then fix forward
  without Fedora's change, or stay away from it. An Evert needs clients to go backwards, which plain upgrades never
  do: spk has `distro-sync` and `downgrade` since 2.7.1 for this. Open: how clients learn that an Evert happened
  (idea: the repository publishes an `evert` marker in its metadata, and `spk upgrade` then runs a distro-sync
  against it, with a clear message), who may order an Evert
  (Smech), and how an Evert is announced to users.
  (Naming, Smech 2026-12-19: **EVR** is the short form of Evert, **HEVR** of Half Evert. RPM's Epoch:Version-Release is
  written **RPMEVR** in SmechOS documents, so "RPMEVR order" means Epoch > Version > Release.)
  **The HEVR, the Half Evert (Smech, 2026-12-19).** Not every bad change needs the whole of `rolling` to go back. A **HEVR
  reverts only selected packages**: the named packages go back to their last good build while everything else stays
  where it is. The ladder, from the smallest tool to the biggest: (1) a **HEVR** for the packages that are bad;
  (2) **if a revert does not work or is not possible** (a cohort or soname bump ties the package to others, an Epoch
  bump or a reused build number makes the older build lose, or the old build is gone), **we apply patches to the
  existing package** instead: a SmechOS patch on the current version that removes the problem, built as a normal newer
  release, which clients take as an ordinary upgrade (no downgrade involved, so Epoch and Release order cannot get in the
  way) until Fedora fixes it upstream, when the patch is dropped; (3) the full **Evert** when the damage is broad. A HEVR
  needs the older builds to still exist (the retention rule keeps the last 5 versions of each package) and uses the same
  marker as the Evert, listing per package the build to go back to and the builds to hide; spk then runs a distro-sync of just those
  packages.
  **Epoch bumps and Release collisions** (a limit of RPM's RPMEVR order (Epoch > Version > Release)): an Evert reverts a package only
  if the build to undo is really absent from the repositories the client solves against, so an Evert is the snapshot
  repository alone (spk restricts the solve to it and warns if another enabled repository still offers a higher build),
  the `evert` marker also lists the withdrawn builds so they stay hidden even where a mirror still has them, an Epoch
  increase over the previous build fails the gate until reviewed, and a build number is never reused (a rebuild changes the
  Release). Details and tests in the spk notes.
- Metadata: `createrepo_c`. Packages signed with the SmechOS key, repository metadata signed too.
- Retention: snapshots in `snappy` are kept on purpose (see above). Storage is the limit, so packages live once in a shared pool
  (see Hosting below); a snapshot is only metadata.
- Hosting: `rpm.smechlabs.org` is served from a **150 GB Hetzner Object Storage bucket (S3-compatible), `smechos-rpm-storage` in Falkenstein**, the same
  pattern as the SLCLUC update channel (bucket behind Cloudflare on a custom domain). The CX33 holds no repository
  data, so a full disk there can never again take down other services (Authentik's Postgres once crashed that way).
- Layout in the bucket: object storage has no hardlinks or symlinks, so RPMs are stored **once** in a shared pool
  and each branch (`rolling-testing`, `rolling`) has only its own repodata, with locations that
  point into the pool. Promotion then copies metadata, not packages; snapshots are metadata only, so rollback
  costs almost no space. A package file is deleted only when no snapshot that is still kept refers to it.
- Upload: builders run `createrepo_c` locally, sign `repomd.xml`, and sync to the bucket (rclone or s3cmd). The
  S3 keys live only on the builder, never in a repository or a chat.
- Sizing (unmeasured until the first builds): the shipped set is about 1,400 binary packages and the full build
  closure about 7,300; 150 GB should hold the pool plus several months of history, but retention (for example
  keep the last N versions or 30 days) must be set once real sizes are known.

### Promotion gate (testing to rolling)

**The gate in one sentence (Smech, 2026-12-19): the automatic package tests pass, and the build has "stabilized" a bit
in `rolling-testing`, so that it is not very unstable.** Both conditions are needed.
- *Automatic package tests* are `smechos-pkgcheck` (per submission) plus the checks listed below (per build or cohort).
- *Stabilized a bit* means the build has sat in `rolling-testing` for its holding period (below) without churn: no newer
  build of the same package has restarted the clock, no open regression report, and its automatic tests did not flap
  (a test that passes and fails on repeated runs counts as unstable). The holding period is how long "a bit" is, and
  it is deliberately short for ordinary packages (1 to 7 days) and longer only where a failure is expensive.
  **Flap rule (Smech, 2026-12-19): the build's automatic tests must pass on every run during the second half of its
  holding period.** One failure in that half is flapping: the build stays in testing and the half restarts from the next
  passing run (the holding period itself is a minimum and is not shortened).

A build is promoted only when it has completed its holding period (below) and all of these pass:
1. Install and boot test of the live image and a fresh install in a VM.
2. Upgrade test from the previous `rolling` snapshot.
3. Plasma session smoke test (login, panel, launcher, KWin, SDDM).
4. Branding scan: every built RPM is checked for user-visible Fedora assets and strings (logos, wallpapers,
   UI text). Compatibility identifiers (`ID_LIKE=fedora`, `Provides: fedora-release`) are allow-listed.
5. ABI check: `abidiff` (libabigail) of each rebuilt shared library against Fedora's build of the same
   version. No unexplained ABI difference, same sonames and symbol versions.
6. Capability check: our repo provides every capability that Fedora's does for the shipped set.
7. Real third-party software: install and start Google Chrome, VS Code, Docker CE, a communications app
   such as Zoom or Slack, and (if multilib is kept) one 32-bit application.
8. Dependency sanity: no broken or conflicting packages (libsolv check and `rpm -Va` on the test install).

### Holding periods

The holding period is the minimum time a build stays in `rolling-testing` before it can be promoted.

| Tier | Holding period | Examples |
| --- | --- | --- |
| Standard | 1 to 7 days | applications, libraries, KDE applications |
| Critical | up to 14 days | toolchains (glibc, gcc, binutils, llvm, rust, golang), systemd, kernel, mesa, Qt, Plasma core, rpm, spk, shim |

- The tier comes from a list in the policy repository, not from the packager. Within 1 to 7 days the length
  scales with risk (size of the change, number of dependents, major version bumps).
- The period restarts when a newer build of the same package lands in `rolling-testing`.
- A toolchain bump and everything rebuilt because of it are promoted as one batch, holding for the toolchain's
  period; dependents do not start separate clocks after it.
- Security fixes may shorten or skip the hold, only with a recorded reason, and the gate checks still apply.
- A build with an open regression report is not promoted, however long it has waited.
- **When tests fail in `rolling-testing` (Smech, 2026-12-19): the package is marked as a failure** in the tracker (state
  `failed`, with the failing check and its log), it does not graduate, and **its owner or maintainer is asked to fix it
  and submit a patch** (a notification to the package owner in Smech Labs Dist-Git, and an issue or merge request on the
  forge with the failure attached). The package stays failed until a patch is merged and a new build passes. Fedora
  maintainers can fix and send patches too. A failed package counts against the snapshot window like any package that
  has not graduated, so it has to be fixed, withdrawn or explicitly excluded before a snapshot can be taken.
- The holding period is a minimum, never a guarantee: a build that fails a gate check stays in testing.

### Per-package promotion, cohorts and the trust boundary (input from a handoff brief, 2026-12-18)

Promotion is a Koji tag move (`rolling-testing` to `rolling`) done by our own pipeline; there is no Bodhi (section 4).
The state machine below is therefore ours: `source -> building -> testing -> gated -> stable`, with `FTBFS` and
`blocked` as side states, each change recorded in the tracker.

- **Promotion is per NVR (per update), not all or nothing.** A leaf package that fails to build (FTBFS) must not hold
  back a kernel build. A failed build stays in `rolling-testing` and is tracked; it is never promoted.
- **Cohorts for soname and ABI bumps.** A library whose soname changes is built in a Koji side-tag together with
  its dependents, and the cohort's tag move to `rolling` happens as one atomic step. A library build must
  not reach `rolling` while dependents in `rolling` still require the old soname.
- **Two more gate checks** (added to the list above): (9) *closure*: every `Requires` of the candidate resolves in
  `rolling` plus its cohort (libsolv against a snapshot with the candidate applied); (10) *reverse-dependency drift*:
  compare provided sonames and `Provides` before and after, list the packages in `rolling` that need what changed;
  drift with dependents outside the cohort blocks the promotion and the list goes into the report. Checks 1 to 3
  and 5 (boot, upgrade, Plasma, ABI) are expensive and run per cohort or on a schedule against the whole
  `rolling-testing` set, not once per package.
- **`smechos-pkgcheck` (Smech, 2026-12-18; to be built later):** a CI job that runs automatically on every package
  submission (a merge request or patch to a recipe repository) and runs the tests that need no promotion:
  spec parses and `rpmlint`; the branding scan (`tools/scan-branding.py`, with its allowlist); `PROVENANCE` and
  `FEDORA-COMMIT` present and consistent; release is `.smech1` and the NVR sorts above Fedora's; `Obsoletes:` exist
  for every removed package or subpackage; a test build (mock, later Koji scratch build) and `rpm -qp` checks of
  the result (names, provides, sonames unchanged against Fedora's build); license tags and `%files` sanity;
  commit trailer rules (`Assisted-by`, `Signed-off-by`). **Strictness equals Debian's (Smech, 2026-12-18):** copyright and
  licenses are verified, not just linted: `License:` must be a valid SPDX expression that matches the sources
  (`licensecheck`/`lrc` over the unpacked sources, compared with the tag), license texts ship with `%license`,
  upstream and Fedora copyright and credit notices stay, and `rpmlint` is clean or every warning is justified.
  Its results are written to the status tracker, and a
  submission cannot enter `rolling-testing` without a pass. The cohort-level checks (closure, drift, boot, migration)
  stay in the promotion gate above; pkgcheck is the cheap per-submission layer in front of it. It runs on the
  forge's CI (SmechLab on Redodo; GitHub Actions in the meantime) and holds no signing keys.
- **Status tracker.** One record per NVR: source commit, Koji task, state (building, FTBFS, testing, gated, stable,
  blocked), cohort, time it entered the state, result of each gate check, blocked reason. It holds the holding-period
  clock and the audit trail (append-only history). It starts as a table plus a JSON feed and stays ours; the
  holding-period timer is a CI job that reads it and moves the tag when the period is over and the gate has passed.
- **Trust boundary.** Packagers and contributors authenticate with **SSH keys** (git, build submission,
  infrastructure access; FreeIPA stores the public keys). **GPG keys belong only to the pipeline:** the package
  signing key and the repository-metadata key live with the signing service on the publishing host (later an
  offline primary with a signing subkey or an HSM). No person's key signs packages, and signing happens after the
  gate on the server. Koji's own authentication (Kerberos) stays behind the submission step; open point: how the
  forge hook passes the verified SSH identity to Koji.
- **Retention.** Keep everything currently in either branch, everything any `snappy` snapshot refers to (never pruned), plus
  the last 5 versions of each package (rollback and the migration test); prune Koji build roots, logs and untagged builds on a schedule. Withdrawing a package is a
  manual, risky action: untag, republish, delete the bucket object, purge the cache.
- **Framing.** SmechOS Rolling is a downstream rebuild track of Fedora Rawhide, not an independent distribution
  and not a from-scratch OS; provenance and our patch stack are tracked per package. User-facing text says so.

### Updates to spk itself

New versions of spk are submitted as independent RPM submissions, like any other package. They land in
`rolling-testing` first and follow the holding period of their tier (critical, since spk installs everything
else). There is no special self-update path.

## 6. Compatibility contract

- Same compiler and glibc versions as Fedora's matching snapshot, same hardening flags
  (keep `redhat-rpm-config` unchanged), same library sonames, same filesystem layout
  (`/usr/lib64`, `/lib64/ld-linux-*`), same package and capability names.
- Fedora's functional patches are kept, including for glibc, GCC, Qt and systemd. The kernel is our own
  (next subsection).
- **Compatibility with Fedora is a goal, not a side effect.** It is wanted for two concrete reasons (next
  subsection): Fedora-targeted applications and their ABI run unchanged, and a Fedora Rawhide system can upgrade to
  SmechOS with DNF. Everything in this section follows from those two.
- Vendor software that targets Fedora directly (Google Chrome, VS Code, Docker CE, Zoom, Slack and similar) is
  the first thing the Fedora goal is for, and the promotion gate installs and starts it. Software built for RHEL
  also runs, because RHEL-built binaries generally run on a newer glibc, which SmechOS has by following Fedora; that
  is a consequence, kept working on purpose. The reverse (SmechOS-built software on RHEL) is not supported.

### Why bug-for-bug compatibility, and what it demands (Smech, 2026-12-18)

Two goals: (1) applications built for Fedora, and the ABI they rely on, run unchanged; (2) **someone running Fedora
Rawhide can upgrade to SmechOS with DNF** (the migration uses DNF on the Fedora side; SmechOS itself ships none).
That adds requirements beyond identical ABI:

- **Version ordering.** For the same Fedora build, our package must compare newer than Fedora's, or DNF calls the
  switch a downgrade. `1.smech1` sorts after `1.fc46` (the letters `smech` come after `fc`), so a rebuild of the same
  Fedora release is an upgrade. A later SmechOS-only rebuild needs a higher release (for example `1.smech1.1`).
  Epochs and package names stay exactly Fedora's.
- **Same names and capabilities.** Package names, subpackage names, sonames and provides stay Fedora's, so nothing
  that depends on them breaks. Where SmechOS drops a Fedora package (the branding packages and the removed
  subpackages: `fedora-logos`, `fedora-repos`, `f45-backgrounds`, `desktop-backgrounds`, `plasma-lookandfeel-fedora`,
  `sddm-breeze`, `sddm-wayland-plasma`, `breeze-icon-theme-fedora`, `plymouth-theme-charge`, `libreport-fedora`,
  `NetworkManager-config-connectivity-fedora`, `kde-settings-sddm` and `kde-settings-plasmalogin` and so on), an
  upgrading system still has the old Fedora version installed, and it requires the old, now replaced package. Each of
  them needs an `Obsoletes:` in a SmechOS package (the natural home is `smechos-release`), or DNF stops with a
  dependency problem. This is new work for the recipes.
- **The release package replaces Fedora's.** `smechos-release` must obsolete `fedora-release*` and `fedora-repos`
  while providing the `fedora-release` capabilities, and carry (or pull in) the repository definition and public key
  so DNF can use `rpm.smechlabs.org`. Whether a package may obsolete a name it also provides must be tested.
- **The migration path.** On a Rawhide system: install `smechos-release`, disable the Fedora repositories, then
  `dnf distro-sync` against the SmechOS repository. SmechOS-newer builds win by the ordering rule; Fedora builds
  that are newer than ours must not be pulled back in, which is why the Fedora repositories are switched off.
  `dnf` itself stays installed on a migrated system (SmechOS has no newer one); it is unsupported there.
- **A migration test in the gate.** A Fedora Rawhide container image is migrated to SmechOS in CI and must end
  with a consistent package set (no leftover Fedora branding packages, `rpm -Va` sane, the system boots).

### Kernel policy

SmechOS packages its own kernel. It is not imported unmodified from Fedora: the `kernel` recipe lives in
`smechos-rpm-recipes`, and Fedora's kernel recipe stays in `smechos-rpm-recipes-upstream-rebuild` as the
reference.

- **Now (early phase): Linux 6.12 LTS**, built from kernel.org's 6.12.y stable tarballs. Point releases
  follow the stable series, with security fixes going through the fast-track in section 5.
- **Later: track the newest kernel series available.** When that switch happens, the policy changes from
  "stay on one LTS series" to "follow the newest stable series". There is no adoption rule for a new series
  (no waiting for point releases): every new kernel packaging, whether a point release or a new series,
  lands in `rolling-testing` first and follows the normal holding period and gate.
- The kernel is in the critical tier for holding periods (up to 14 days).
- Because the kernel is the one component that does not follow Rawhide, the statement that both branches are
  bleeding-edge applies to everything except the kernel until the switch to the newest series.

Consequences to work out before the first kernel build:
- **Headers.** `kernel-headers` is built from kernel sources and glibc, systemd and others are built against
  it. Fedora's headers come from a newer kernel than 6.12. Userspace built against newer headers can call
  syscalls that 6.12 lacks and must fall back; glibc and systemd usually do (we hit this class of problem
  running systemd 263 on a 4.19 kernel). Decide whether `kernel-headers` stays at Fedora's version, or
  matches our kernel.
- **Configuration.** Start from Fedora's kernel config so that SELinux, cgroups, BPF, Secure Boot lockdown,
  filesystems and drivers match what Fedora software expects; every deviation is recorded in the recipe.
- **Out-of-tree modules** (NVIDIA and similar, akmods) are built and tested against our kernel by the gate.
- **Newer hardware** may need a newer kernel than 6.12; that is the cost of the LTS phase.
- **Secure Boot:** kernel signing depends on the shim decision in section 9.

## 7. Package manager and software center

- **Decision (Smech): SmechOS ships no DNF.** It ships the RPM components, and `spk` is the package manager.
  Every SmechOS system pulls from `rpm.smechlabs.org`.
- `spk` is built on the RPM libraries, not on libdnf5: `librpm` for transactions (scriptlets, triggers,
  signatures, file handling), `libsolv` for dependency solving (it reads RPM repository metadata natively),
  `librepo` or equivalent for downloading, `createrepo_c` on the repository side. We do not write our own
  transaction engine. The RPM database stays in Fedora's location and format, so `rpm -qa` and vendor tools
  keep working.
- Software center: a native KDE Discover backend, `SpkBackend` (Smech, 2026-12-19: start with spk 2.7.1). Discover 6.8
  already ships `AlpineApkBackend` (about 2,800 lines, built on the QtApk library), and spk is descended from apk, so
  `SpkBackend` follows its structure (backend, resource, transaction, updater, sources, KAuth helper). Where the Alpine
  backend links QtApk, ours runs `spk`: queries (search, info, list, updates) go through `spk --json`, and
  installs/removals run as a privileged KAuth helper that streams `spk` progress as JSON lines. The backend is a
  patch set on `plasma-discover` (in `smechos-rpm-recipes`), because Discover's plugin API is private. AppStream:
  the compose step (RepoHost) generates the catalog from the RPMs' metainfo files and the repository publishes it, so
  Discover can show applications (Firefox needs its metainfo in the catalog). A D-Bus service (`spkd`) is optional
  later. The earlier idea of using `dnf5daemon` is dropped, since it is part of DNF.
  **Acceptance test for spk 2.7.1 (Smech, 2026-12-19):** on a SmechOS Rolling system, Plasma Discover recognizes spk,
  chooses it as a backend, and installs Firefox. spk 2.7.1 is not released until that works. Done so far: distro-sync,
  downgrade and name-version specs (branch `spk-2.7.1`, 25 unit and 50 end-to-end tests pass). Next: the `--json`
  interface, then the backend, then the AppStream catalog, then a VM test (Discover's own appium tests can drive it).
- Things DNF gives for free that `spk` must now provide, in this order of importance:
  1. Install, remove, upgrade, search, info, repository selection (no channels: standard `.repo` files), signature verification
     (including importing vendor keys), and a transaction log.
  2. Offline updates (a `system-update.target` flow) and rollback. Prefer filesystem snapshots for rollback.
  3. Reading third-party `.repo` files (vendor repo files like Chrome's or Docker's), or documenting how.
  4. An optional `dnf`-compatible command subset, so instructions that say `dnf install` still work.
  Compatibility risk: vendor RPMs and their documentation assume DNF or yum exist. Test each in the gate.
- Builders are separate: the Koji builder hosts use `mock`, which relies on DNF, so DNF exists on build
  machines but not in the product image.
- Hosting: every system pulls from one origin, so a single small server is a bandwidth and availability
  risk. Plan for object storage or a CDN in front of `rpm.smechlabs.org` and room for mirrors later.
- Neither is started until the repository exists to test against (see section 8).

## 8. Phases

**Installer (Smech, 2026-12-19; work starts 2026-12-20):** fork **Anaconda** with SmechOS branding (SmechOS color
gradients, SmechOS-specific steps) and write **`smechstrap`**, a bootstrap utility that bootstraps a large set of
packages listed on its command line into a target root; it is what Anaconda's netinst uses. Anaconda installs through DNF,
which SmechOS does not ship, so the fork needs a payload built on `smechstrap` (and so on spk). Open: how this relates
to the planned Bash TUI installer `smech-tuistall`.

**ISO builds (Smech, 2026-12-19):** two kinds of ISO, **live KDE** and **netinst**. **`rolling` gets automatic weekly ISO
builds** (one per week, built from `rolling`, by a bot). **Snappy gets an ISO build for every new snapshot**, built once
the snapshot is frozen (so it contains the snapshot's identity packages and nothing else); like the snapshot it is never
rebuilt or replaced. Open: where the ISOs are published (`rpm.smechlabs.org` or a separate `iso.` host, R2 mirror),
**The ISO step is automatic, done by another planned bot (Smech, 2026-12-19): the ISO bot**, separate from the snapshot bot and the revert bot (three bots now). It runs the weekly rolling builds, builds the ISOs after each snapshot freeze, and applies the retention rule below (including the deletions). **ISO retention (Smech, 2026-12-19): ISOs are short-lived installable environments and are not kept for long; they are replaced and deleted (for now)**. **Rule (Smech, 2026-12-19): the latest N ISOs are kept; an ISO that falls out of the latest N is deleted 2 days later** (a grace period for downloads in progress); **N = 1 slot per channel, and a slot is a pair of 2 files (live KDE + netinst)** (Smech, 2026-12-19, corrected from 3 across all): `rolling` keeps its newest pair, Snappy keeps its newest pair, so at most 4 files are kept (plus pairs inside their 2-day grace). It applies to both the weekly rolling ISOs and the Snappy ISOs, so the "never rebuilt" idea for a Snappy ISO does not mean it is kept (**Snappy ISOs are NOT kept like the snapshots themselves** (Smech, 2026-12-19): the snapshot stays forever, so a system can always be bootstrapped from an older snapshot with `smechstrap`, without an ISO), signing and checksums, whether the netinst
of a snapshot installs from that snapshot only, `rolling-testing` ISOs (none decided), and the build tool (a Pungi/lorax-style compose on our
RepoHost, with the Anaconda fork and `smechstrap`). Needs the installer work above first.

| Phase | Deliverable |
| --- | --- |
| P0 | This design, agreed decisions, naming (`smechos-release`), domain registered (`smechlabs.org`). |
| P1 | Prototype repo on a test host: `createrepo_c`, signing key, two channels, promotion script. Seed it with the existing COPR `smech/hybris` packages. |
| P2 | Dist-git import robot. Measure the build closure of KDE plus base (count, time, size). Classify Fedora's KDE patches. |
| P3 | Stage 0 to Stage 1 base rebuild: toolchain, rpm, systemd, glibc, then libraries. |
| P4 | Full closure rebuild, branding scan and ABI gate working, Stage 2 self-hosting proof. |
| P5 | Channels live, daily snapshots, promotion gate automated, real-software tests. |
| P6 | `spk` on RPM, Discover backend, installer and live image from the new repo. |
| P6b | Docs rewrite in `smechos-docs` (see section 11), done alongside P6 and finished before the first public image. |
| P7 | After RC5 ships: deprecate `pkg-worker`, move users to `rpm.smechlabs.org`. RC4 stays security-fixes-only. |

## 9. Open questions

1. Build system: decided, our own Koji cluster with MIT Kerberos. Open: where the hub lives, how many
   builders and where (local for now), backup and key management for the KDC and signing keys.
2. Secure Boot: Fedora's `shim` is signed by Microsoft; a rebuilt shim is not. Ship Fedora's signed shim,
   apply for our own signing later, or skip Secure Boot at first?
3. Kernel: decided, our own kernel package, 6.12 LTS now and the newest series later (section 6). Open: which
   Fedora patches to carry (Secure Boot lockdown, hardware enablement) and the headers question. There is
   no rule for adopting a new series: every new kernel packaging lands in `rolling-testing` first.
4. `releasever` seen by vendor repos. Since we follow Rawhide, the natural value is `rawhide`, which is what
   Fedora Rawhide systems themselves use (verify in Fedora's release package). Many vendor repo files
   (Docker, Chrome-adjacent tools) have no `rawhide` path, so Rawhide users override the variable per repo.
   Staying the same as Fedora Rawhide here is the bug-for-bug answer; the alternative is to document the
   override for users. Decide and write it down.
5. Multilib (i686) for Steam/Wine: yes or no.
6. Trademark: read Fedora's trademark rules for derivatives before the first public build, and decide the
   name of the release package and how we describe the relationship ("based on Fedora").
7. Storage and bandwidth budget for snapshots; where object storage would live.
8. How RC5 and this line relate: is the first rolling image RC5, or does RC5 ship on the old pipeline first?
9. Which compatibility tests are mandatory for promotion and which are advisory.

## 11. Documentation rewrite (github.com/Smech-Labs/smechos-docs)

State today: 10 short Markdown pages written for RC4, no license file, no published site (no GitHub Pages).

First step: keep the RC4 text. Tag the current state (for example `rc4`) so it stays readable while RC4
is supported, then rewrite on a branch.

| Page | Fate |
| --- | --- |
| `README.md` | Rewrite: SmechOS is a Fedora Rawhide fork with two channels, not an independent from-scratch distro. |
| `releases.md` | Rewrite for the release branches (`rolling-testing`, `rolling`), holding periods (1 to 7 days, up to 14 for critical packages), the promotion gate, snapshots, and how new spk versions are submitted (independent RPM, `rolling-testing` first). |
| `installation.md` | Mostly reusable (verify, UEFI, live session, Calamares); update names, checksums and key. |
| `desktop.md` | Update: vanilla Plasma defaults, Discover backend, graphics; keep the SmechOS policy choices. |
| `networking.md` | Keep the iwd policy if it stays; document what differs from Fedora's NetworkManager defaults. |
| `packages.md` | Rewrite: RPM repository, `spk` on RPM, channel selection, trust and signing. |
| `package-format.md` | Replace: `.spkg` becomes RPM; document our packaging conventions (`%dist`, branding rules). |
| `architecture.md` | Replace: boot sequence is Fedora's; document what we change and the compatibility contract. |
| `building.md` | Replace: how packages are imported from dist-git, rebuilt, gated and promoted. |
| `troubleshooting.md` | Mostly reusable; add Rawhide/rolling failure modes and the rollback procedure. |
| `CONTRIBUTING.md` | Update: how to propose a package, a delta from Fedora, or a gate test. |

Also: add a license for the docs (none today; a documentation license such as CC-BY-SA is the usual
choice, to be decided), and consider publishing a site, since `DOCUMENTATION_URL` points at the repository
for now.

## 12. Credits and attribution

Principle: credit generously, credit accurately, and never imply endorsement.

- **KDE (upstream).** Plasma, Frameworks and Gear are the work of the KDE community. Every KDE package keeps
  its upstream copyright and license files. "KDE" and "Plasma" are used as KDE names, per KDE's own rules.
- **Fedora KDE SIG and Fedora packagers.** Our KDE specs derive from Fedora's. Keep the original spec
  headers (Fedora specs carry an MIT notice) and keep the existing `%changelog` history with its authors.
  Never rewrite or delete someone else's entries when rebasing a spec. Patches keep their original author
  and description headers.
- **Our changes are credited to us, by name.** Each derived spec gets its own `%changelog` entries signed
  `Smech <smech@smech.xyz>` that say what was changed and why, for example "Removed Fedora branding and
  non-upstream themes, replaced with SmechOS defaults". Commits carry the usual trailers.
- **Per-package provenance file** (section 4) records the Fedora commit the spec derives from, so credit is
  traceable and machine-readable.
- **A credits page in `smechos-docs`** (`CREDITS.md`): KDE, the Fedora KDE SIG and Fedora, the other upstream
  projects, and the changes SmechOS makes, in plain words. Worded so it cannot be read as an endorsement:
  "SmechOS is not affiliated with or endorsed by Fedora, the Fedora KDE SIG or KDE e.V."
- **Contributing back.** Fixes that are not branding (build fixes, bugs found while testing) go to the
  Fedora KDE SIG and to KDE upstream, in the contributor's name, not only into our overlay.

## 13. What happens to SSINCL

SSINCL (the independent, from-source base) is closed as a standalone project and will not resume. The repos
are archived with a plain notice explaining why, kept public so Software Heritage can keep them, and useful
ideas (staged bootstrap, provenance records, the checking rules, ELF and wider file inventory) are reused in
SmechOS where they fit. Only public repositories can be preserved by Software Heritage; the five private
SSINCL tool repos stay private unless Smech decides to publish them after a secrets scan.

## 10. Risks

- Rawhide breaks often. The two channels and a real gate are the whole point; a weak gate means a weak distro.
- Build capacity: Azure builders cost money and time. Measure before promising a cadence.
- Merge burden: every extra patch we carry has to be rebased forever. Keep the delta small.
- Trademark and legal: replace names and logos correctly; keep license and attribution headers intact.
- Scope creep: the `spk` rewrite and the Discover plugin are separate projects. Do not start them before
  the repository and the gate exist.
