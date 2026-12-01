# OpenVox 9 Release Planning

**Release Manager:** [Steven Pritchard](https://github.com/silug)

> ## ✅ OpenVox 9 has shipped — this page is an archive
>
> OpenVox 9 went GA on **2026-10-02**: openvox-agent 9.0.0, openvox-server 9.0.1, and openvoxdb 9.0.0. For what actually shipped, see the final release notes:
>
> - **[OpenVox 9 release notes](https://docs.openvoxproject.org/openvox/9.x/release_notes.html#openvox-900)**
> - **[OpenVox Server 9 release notes](https://docs.openvoxproject.org/openvox-server/9.x/release_notes.html#openvox-server-901)**
> - **[OpenVoxDB 9 release notes](https://docs.openvoxproject.org/openvoxdb/9.x/release_notes.html#openvoxdb-900)**
> - [OpenFact 6 release notes](https://docs.openvoxproject.org/openfact/6.x/release_notes.html) and the [release announcement](https://voxpupuli.org/blog/2026/10/02/openvox-9-release/)
>
> **Everything below this note is a historical record of OpenVox 9 planning** and was last updated before GA (2026-09-29). It is not maintained, and its status sections are out of date. Planning for the next release lives on [[OpenVox 10 Release Planning]].

## Release Focus

OpenVox 9 is a **platform support catch-up release**, not a feature release. New features belong in 10.x. The Release Manager is responsible for:
- Timelines
- Which Ruby, library, and JRuby versions to support and bundle
- Which deprecations land and which expired deprecations are finally removed

---

## Current Status (as of 2026-09-29)

> **🎯 Release candidates are out; GA is targeted for as early as Friday 2026-10-02.** openvox-agent is at **[9.0.0-rc3](https://github.com/OpenVoxProject/openvox/releases/tag/9.0.0-rc3)** (2026-09-25); openvox-server and openvoxdb are at **9.0.0-rc1** (2026-09-09). The rc1 set passed the full acceptance pipeline on 2026-09-10 (the first fully green 9.x run). **The rc3 run (2026-09-25) is red** because of an openfact regression. The fix is released but not yet promoted into openvox (see [GA blockers](#ga-blockers-as-of-2026-09-29) below). Install the `openvox9-release` package from [apt.voxpupuli.org](https://apt.voxpupuli.org/) / [yum.voxpupuli.org](https://yum.voxpupuli.org/). macOS packages are at [downloads.voxpupuli.org/mac/openvox9](https://downloads.voxpupuli.org/mac/openvox9/) and Windows packages at [downloads.voxpupuli.org/windows/openvox9](https://downloads.voxpupuli.org/windows/openvox9/). Pre-release versions use a tilde (`9.0.0~rc3`) so they sort below the final 9.0.0.

### GA blockers (as of 2026-09-29)

- **openfact EC2-metadata regression → needs agent rc4 (or GA) with openfact 6.2.1.** [openfact#176](https://github.com/OpenVoxProject/openfact/pull/176) (in 6.1.0, promoted into rc2/rc3) makes facter log `Error: Facter: Request to http://169.254.169.254/latest/meta-data/ failed with HTTP status 404` on hosts where the metadata endpoint answers 404. `facter` then exits 1, and `puppet facts` writes to stderr. That failed all 60 non-green jobs in [acceptance run 36163307554](https://github.com/OpenVoxProject/acceptance-pipelines/actions/runs/36163307554) across the openvox, openvox-agent, openvox-server, and openvoxdb suites. Fixed by [openfact#207](https://github.com/OpenVoxProject/openfact/pull/207) in **openfact 6.2.1** (released 2026-09-29). Promotion PR [openvox#692](https://github.com/OpenVoxProject/openvox/pull/692) is open. Next steps: merge #692, cut the next agent build, and re-run the acceptance pipeline.
- **Server/db release for GA.** openvox-server and openvoxdb `main` have changes since rc1, including JRuby 10.1.2.0 ([openvox-server#655](https://github.com/OpenVoxProject/openvox-server/pull/655)) and the jruby code-cache cleanup ([openvox-server#640](https://github.com/OpenVoxProject/openvox-server/pull/640)). Either ship those in an rc2 before GA, or tag GA from main knowing they were never part of an RC.
- **FIPS builds on Java 21.** The BouncyCastle FIPS libraries are certified only up to Java 21, but the FIPS packages currently follow the Java 25 default. [openvox-server#675](https://github.com/OpenVoxProject/openvox-server/pull/675) and [openvoxdb#554](https://github.com/OpenVoxProject/openvoxdb/pull/554) (lein-ezbake 4.2.0, which picks up the merged [ezbake#161](https://github.com/OpenVoxProject/ezbake/pull/161) launcher) pin the FIPS profile to Java 21. Both are open.
- **macOS agent issues (decide whether to block GA).** On macOS 26+, the forked agent child crashes in `getaddrinfo` ([openvox#686](https://github.com/OpenVoxProject/openvox/pull/686), open). On any version, a pkg upgrade leaves the old `puppet` launchd service running on the old Ruby ([openvox#675](https://github.com/OpenVoxProject/openvox/issues/675), open).

### openvox (agent)

- `main` is now the OpenVox 9 development line; the `8.x` branch was split off for maintenance ([#425](https://github.com/OpenVoxProject/openvox/pull/425), [#428](https://github.com/OpenVoxProject/openvox/pull/428)). 8.27.0 through 8.29.0 (2026-09-04) have shipped from `8.x`.
- Pre-releases: [9.0.0-alpha1](https://github.com/OpenVoxProject/openvox/releases/tag/9.0.0-alpha1) (2026-05-21), [9.0.0-alpha2](https://github.com/OpenVoxProject/openvox/releases/tag/9.0.0-alpha2) (2026-06-10), [9.0.0-beta1](https://github.com/OpenVoxProject/openvox/releases/tag/9.0.0-beta1) (2026-07-15), [9.0.0-beta2](https://github.com/OpenVoxProject/openvox/releases/tag/9.0.0-beta2) (2026-08-06), **[9.0.0-rc1](https://github.com/OpenVoxProject/openvox/releases/tag/9.0.0-rc1) (2026-09-04)**, [9.0.0-rc2](https://github.com/OpenVoxProject/openvox/releases/tag/9.0.0-rc2) and [9.0.0-rc3](https://github.com/OpenVoxProject/openvox/releases/tag/9.0.0-rc3) (both 2026-09-25; rc3 only fixes systemd service-file packaging, [#688](https://github.com/OpenVoxProject/openvox/pull/688)).
- **Ruby 4.0** ships in all 9.0 pre-releases via puppet-runtime (first in runtime `2026.05.20.1`; beta1 pinned `2026.07.06.1`; rc1 pinned `2026.09.02.1`; rc2/rc3 and `main` pin **`2026.09.24.1`**, which ships Ruby 4.0.7). The `agent-runtime-8.x` runtime project keeps 8.x on Ruby 3.2.11.
- alpha2 picked up **OpenSSL 3.5.7** (15 CVE fixes) via runtime `2026.06.09.1`. rc1 picked up **OpenSSL 3.5.8** (10 CVE fixes, including two rated CVSS 9.x) via runtime `2026.09.02.1`.
- beta2 promoted runtime `2026.08.04.1`, which **removed the vendored Java keystores** ([#593](https://github.com/OpenVoxProject/openvox/pull/593)). openvox-server now falls back to the PEM CA bundle for the system trust store ([openvox-server#558](https://github.com/OpenVoxProject/openvox-server/pull/558), server beta5).
- Breaking changes already landed on `main`: remove `pe_serverversion` fact ([#397](https://github.com/OpenVoxProject/openvox/pull/397)), decouple `:posix` feature from `:syslog` library check ([#458](https://github.com/OpenVoxProject/openvox/pull/458)), return to preprocessing deferred functions by default ([#462](https://github.com/OpenVoxProject/openvox/pull/462)), `reports` default changed from `store` to `none` ([#583](https://github.com/OpenVoxProject/openvox/pull/583)), `zone_core` removed from the vendored modules ([#592](https://github.com/OpenVoxProject/openvox/pull/592)), Debian SysVInit fallback removed from the systemd provider ([#562](https://github.com/OpenVoxProject/openvox/pull/562)), and **no default `server=puppet`** ([#536](https://github.com/OpenVoxProject/openvox/pull/536), in beta1). Root runs with no server configured now raise an error ([#623](https://github.com/OpenVoxProject/openvox/pull/623), refined by [#659](https://github.com/OpenVoxProject/openvox/pull/659) and [#661](https://github.com/OpenVoxProject/openvox/pull/661)).
- New platform work in 9: `windows-msys2-x64` build ([#468](https://github.com/OpenVoxProject/openvox/pull/468); Ruby 4.0 builds use MSYS2 UCRT), Fedora 44 platform definitions ([#455](https://github.com/OpenVoxProject/openvox/pull/455)), EL 10 group-member management without libuser ([#476](https://github.com/OpenVoxProject/openvox/pull/476)).
- JRuby 10.0.5.0 and 10.1.0.0 added to the openvox test matrix ([#463](https://github.com/OpenVoxProject/openvox/pull/463)).
- Docs tooling switched from `puppet-strings` to `openvox-strings` ([#434](https://github.com/OpenVoxProject/openvox/pull/434)).
- **✅ Deprecation removals: COMPLETE (2026-08-03).** Every accepted item has merged — `configprint` ([#374](https://github.com/OpenVoxProject/openvox/pull/374)), `pluginsync` ([#389](https://github.com/OpenVoxProject/openvox/pull/389)), `regsubst` encoding arg ([#391](https://github.com/OpenVoxProject/openvox/pull/391)), PAL script eval APIs ([#393](https://github.com/OpenVoxProject/openvox/pull/393)), env-wrapper warnings ([#417](https://github.com/OpenVoxProject/openvox/pull/417)), `source_permissions` un-deprecation ([#418](https://github.com/OpenVoxProject/openvox/pull/418)), `filetimeout` un-deprecation ([#419](https://github.com/OpenVoxProject/openvox/pull/419)), `puppet master` terminology sweep ([#348](https://github.com/OpenVoxProject/openvox/pull/348)), hiera indirector ([#384](https://github.com/OpenVoxProject/openvox/pull/384)), data-binding settings ([#385](https://github.com/OpenVoxProject/openvox/pull/385), 2026-08-03), and filebucket-checksum retrieval ([#170](https://github.com/OpenVoxProject/openvox/pull/170), reworked and merged 2026-08-03). The only exception is the FIPS-blocked #394 revert (below).
- **RC-cycle fixes (rc1–rc3):** forked agent run is killed if it outlives `runtimeout` ([#642](https://github.com/OpenVoxProject/openvox/pull/642), [#643](https://github.com/OpenVoxProject/openvox/pull/643)), certificates are waited for in the forked child instead of the daemon ([#683](https://github.com/OpenVoxProject/openvox/pull/683)), certificate renewal errors are reported ([#610](https://github.com/OpenVoxProject/openvox/pull/610)), excessive `/proc/mounts` reads are fixed ([#620](https://github.com/OpenVoxProject/openvox/pull/620)), multi-platform builds are added ([#607](https://github.com/OpenVoxProject/openvox/pull/607)), and Debian packaging is fixed ([#644](https://github.com/OpenVoxProject/openvox/pull/644), [#645](https://github.com/OpenVoxProject/openvox/pull/645), [#688](https://github.com/OpenVoxProject/openvox/pull/688)). The acceptance suite was updated for the 9.x behavior changes ([#596](https://github.com/OpenVoxProject/openvox/pull/596), [#597](https://github.com/OpenVoxProject/openvox/pull/597), [#598](https://github.com/OpenVoxProject/openvox/pull/598), [#602](https://github.com/OpenVoxProject/openvox/pull/602)).
- **Pre-RC fixes landed (2026-08-02 – 08-04):** catalog-for-this-node validation ([#568](https://github.com/OpenVoxProject/openvox/pull/568)), bashism removal from pre/post-install scripts ([#573](https://github.com/OpenVoxProject/openvox/pull/573)), Deferred-function resolution fix ([#350](https://github.com/OpenVoxProject/openvox/pull/350)), openvoxserver-ca 3.3.0 in the server ([openvox-server#546](https://github.com/OpenVoxProject/openvox-server/pull/546)).
- **⚠️ Reverted:** the `Puppet::SSL::Certificate` removal ([#394](https://github.com/OpenVoxProject/openvox/pull/394), merged 2026-07-03) **broke openvox-server in FIPS mode** and was reverted by [#531](https://github.com/OpenVoxProject/openvox/pull/531) (2026-07-07). The class is how the server populates `$trusted` without Ruby's OpenSSL library, which cannot be `require`d under FIPS. The removal is blocked until the server has a FIPS-safe alternative.
- **Minimum Ruby version:** [#442](https://github.com/OpenVoxProject/openvox/pull/442) raised the gem floor to 3.3.0 (merged 2026-07-02), then [#519](https://github.com/OpenVoxProject/openvox/pull/519) (merged 2026-07-06) lowered it back to **3.2.0** — OpenVox 8 agents run Ruby 3.2 and execute plugin code synced from OpenVox 9 servers, so openvox code must stay Ruby 3.2-compatible.

### openfact

- **Current: openfact 6.2.1 (2026-09-29).** 6.1.0 (2026-09-11) added the OpenFact rebrand and stricter EC2 metadata handling ([#176](https://github.com/OpenVoxProject/openfact/pull/176)). 6.2.0 (2026-09-23) bounds the fqdn lookup in the hostname resolvers ([#177](https://github.com/OpenVoxProject/openfact/pull/177)). 6.2.1 fixes the #176 regression that broke the rc3 acceptance run ([#207](https://github.com/OpenVoxProject/openfact/pull/207)). openvox rc2/rc3 pin 6.2.0; promoting 6.2.1 is [openvox#692](https://github.com/OpenVoxProject/openvox/pull/692) (open). On the 8.x line, 5.7.1 shipped 2026-09-23.
- **openfact 6.0.0 released 2026-07-31** — a major version with the 9-cycle breaking changes: `ldapname` removal ([#111](https://github.com/OpenVoxProject/openfact/pull/111)), timeout-alias warnings ([#114](https://github.com/OpenVoxProject/openfact/pull/114)), exec/which warnings ([#121](https://github.com/OpenVoxProject/openfact/pull/121)), `Resolvable#limit` warning ([#115](https://github.com/OpenVoxProject/openfact/pull/115), merged 2026-07-31), plus `search_path` now including common `$PATH` elements ([#138](https://github.com/OpenVoxProject/openfact/pull/138)).
- **Gemspec floor fixed**: Ruby 2.5/2.6 dropped ([#69](https://github.com/OpenVoxProject/openfact/pull/69), merged 2026-07-15 — `required_ruby_version` is now `>= 3.0`) and thor `>= 1.5` ([#44](https://github.com/OpenVoxProject/openfact/pull/44), merged 2026-07-31). **All openfact deprecation work for 9 is complete.**
- ✅ **openfact 6.0.0 is now pinned into openvox `main`**: promoted in [openvox#575](https://github.com/OpenVoxProject/openvox/pull/575) (2026-07-31) with the Gemfile requiring `~> 6.0` ([openvox#577](https://github.com/OpenVoxProject/openvox/pull/577), 2026-08-01). [openvox#578](https://github.com/OpenVoxProject/openvox/pull/578) (merged 2026-08-05) additionally allows openfact 6.x on the `8.x` branch.
- CI tests JRuby 10.x alongside JRuby 9.4.x; JRuby 9.3 testing dropped.

### openvox-server

- **[9.0.0-rc1](https://github.com/OpenVoxProject/openvox-server/releases/tag/9.0.0-rc1) released 2026-09-09.** Earlier pre-releases: beta1 (07-15), beta2 (07-27), beta3/beta4 (08-06; beta4 republished beta3 after a CI hiccup), and beta5 (08-12). `main` is `9.1.0-SNAPSHOT`. The `8.x` maintenance branch is at 8.16.0 (2026-09-08).
- Changes in the beta3–rc1 window: filebucket reads are **restricted to `pp_cli_auth` certificates** ([#549](https://github.com/OpenVoxProject/openvox-server/pull/549), breaking), gettext was dropped from the JRuby gems ([#98](https://github.com/OpenVoxProject/openvox-server/pull/98)), a PEM CA bundle fallback was added for the system trust store ([#558](https://github.com/OpenVoxProject/openvox-server/pull/558)), the JRuby security flags missing on Java 21+ were added ([#613](https://github.com/OpenVoxProject/openvox-server/pull/613)), and EZbake moved to 4.1.0 ([#628](https://github.com/OpenVoxProject/openvox-server/pull/628)). The packages depend on `openvox-agent >= 9.0.0~rc1` ([#624](https://github.com/OpenVoxProject/openvox-server/pull/624)).
- Changes on `main` after rc1, not yet in any RC: JRuby 10.1.2.0 ([#655](https://github.com/OpenVoxProject/openvox-server/pull/655)), primary can clean the jruby code cache after code deployment ([#640](https://github.com/OpenVoxProject/openvox-server/pull/640)), and release automation through GitHub Actions ([#642](https://github.com/OpenVoxProject/openvox-server/pull/642), [#650](https://github.com/OpenVoxProject/openvox-server/pull/650)).
- **✅ JRuby 10 landed** ([#468](https://github.com/OpenVoxProject/openvox-server/pull/468)) and has already advanced: `jruby-utils 7.0.0` ([#525](https://github.com/OpenVoxProject/openvox-server/pull/525), merged 2026-07-24; `main` is now at 7.0.4) brings **JRuby 10.1.1.0 with Ruby 4.0 semantics** — the server-side Ruby now matches the agent's bundled Ruby 4.0. (beta1 shipped JRuby 10.0 / Ruby 3.4 via `jruby-utils 6.0.0`; beta2 ships JRuby 10.1 / Ruby 4.0.) This was the release's largest open risk — fully resolved.
- **Packages run on Java 25 by default** (Java 21 on EL 8) — up from Java 17. Upgraders must do a full package upgrade so the new Java comes in; under Java 17 the service fails early with a `ClassNotFoundException` for `java.util.SequencedCollection`.
- **Jetty 12 migration is complete** on `main` (and backported to `8.x` in [#320](https://github.com/OpenVoxProject/openvox-server/pull/320)): `main` is now at `trapperkeeper-webserver 12.1.1`, `logback 1.6.4`, `logback-access-jetty12 2.0.15`, and `ring-core 1.15.5`.
- Build environment moved to Alma 10 / Java 21 (`99c86727`); CI runs JDK 21 + 25.

### openvoxdb

- **[9.0.0-rc1](https://github.com/OpenVoxProject/openvoxdb/releases/tag/9.0.0-rc1) released 2026-09-09** (beta1: 2026-07-15); `main` is `9.1.0-SNAPSHOT`. The `8.x` maintenance branch is at 8.16.0 (2026-09-08).
- New in rc1: configuration options to filter facts out in the OpenVoxDB termini ([#502](https://github.com/OpenVoxProject/openvoxdb/pull/502)), the PuppetDB → OpenVoxDB rebrand in docs ([#452](https://github.com/OpenVoxProject/openvoxdb/pull/452)), EZbake 4.1.0 ([#518](https://github.com/OpenVoxProject/openvoxdb/pull/518)), and CI on Ruby 4.0 ([#326](https://github.com/OpenVoxProject/openvoxdb/pull/326)).
- Runs on **Java 25 by default (Java 21 on EL 8)**, matching openvox-server.
- **Tested against PostgreSQL 15, 16, and 18** in CI (`main.yml` runs PG 18, `daily.yml` runs PG 15 and 16; no PG 17 job); the integration default (`ext/test-conf/pgver-default`) is still `11`.
- Dependency refresh landed: `HikariCP 7.1.0`, `cheshire 6.2.0`, `bcpkix-jdk18on 1.86`, `logback 1.6.4`, and the beaker stack is now `beaker ~> 7.6`.

### Documentation

- openvox-docs has **preview 9.x collections** for OpenVox ([openvox-docs#430](https://github.com/OpenVoxProject/openvox-docs/pull/430)) and OpenVox Server ([openvox-docs#457](https://github.com/OpenVoxProject/openvox-docs/pull/457)). Both PRs keep `latest` on 8.x, so `latest` has to be switched to 9.x at GA.

---

## Key Decisions

### Ruby version: 4.0 — ✅ shipped

Consensus reached to ship **Ruby 4.0 in the AIO packages**, and this has now happened: every 9.0.0 pre-release bundles Ruby 4.0 (4.0.5 in the alphas, since runtime `2026.05.20.1`; **4.0.7** in rc2/rc3 via runtime `2026.09.24.1`). Rationale:
- Keeps parity with Puppet 9 (Perforce is also going to Ruby 4)
- Extra time before EOL vs. Ruby 3.4 (though EOL dates not yet published for either)
- Ruby 4.0 was more of a milestone/vanity bump than a heavily breaking release

Ruby 3.2 went EOL at the end of March 2026; OpenVox 8.x continues to bundle Ruby 3.2.11 via the `agent-runtime-8.x` runtime project.

### Minimum supported Ruby: 3.2

Distinct from the *bundled* Ruby above: the openvox gem's floor was briefly raised to 3.3.0 ([#442](https://github.com/OpenVoxProject/openvox/pull/442), merged 2026-07-02) and was lowered back to **3.2.0** ([#519](https://github.com/OpenVoxProject/openvox/pull/519), merged 2026-07-06). Rationale: an OpenVox 9 server delivers plugin code to OpenVox 8 agents via pluginsync, and those agents run Ruby 3.2 — dropping 3.2 from the supported/tested matrix risks shipping plugins that break 8.x agents mid-fleet-upgrade. Ruby 3.2 stays in CI for as long as 8.x agents are supported against 9.x servers.

### Release staging: allowed — superseded by events

Agent (+ openfact) could have been released first, then server/openvoxdb, and the alpha phase worked that way (agent-only alpha1/alpha2). In the end **9.0.0-beta1 shipped all three components together (2026-07-15)** as a coordinated set to the new `openvox9` repositories, which moots the "ship agent GA early or hold it" question — the stack is now releasing together. Pre-release versions use tilde versioning (`9.0.0~beta1`) so package managers upgrade cleanly to the final 9.0.0.

> **Constraint:** openvox-server cannot be built without the agent — the server package has a metadata dependency on the agent, and the server loads the openvox gem at runtime. But for test builds, we can change the metadata on a dev openvox 8 package if needed. (openvox-server 9.0.0-rc1 packages depend on `openvox-agent >= 9.0.0~rc1`.)

## Versioned Dependency Inventory

The table below inventories versioned dependencies pinned in packaging-related files for `openvox-agent` (from `openvox/packaging`), `openvox-server`, and `openvoxdb`, with status as of 2026-09-29.

| Product | Dependency | Version at planning time | Source | Target (v9) | Status (2026-09-29) | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| openvox-agent  | openssl gem constraint | `~> 3` | `openvox/Gemfile` | `3.5` | **Done at runtime level** — runtime ships OpenSSL 3.5.8; Gemfile constraint unchanged (`~> 3`, macOS only) | 3.5 is the latest LTS |
| openvox-agent  | Ruby runtime (via `puppet-runtime`) | `puppet-runtime 2026.02.16.1` (`ruby-3.2.10`) | `openvox/packaging/configs/components/puppet-runtime.json`, `puppet-runtime/configs/projects/agent-runtime-main.rb`, `puppet-runtime/component_info.json` | `Ruby 4.0.x` | **Done** — rc2/rc3 pin runtime `2026.09.24.1` (Ruby 4.0.7); `agent-runtime-8.x` keeps 8.x on Ruby 3.2.11 | |
| openvox-agent | `readline` | `8.1.2` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/readline.rb) | `8.3` | **Not done for 9.0** (still 8.1.2) | Probably an easy upgrade, but need to test it |
| openvox-agent | `jwt` gem | `2.10.2` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-jwt.rb) | `3.1.2`? | Still 2.x (now 2.10.3) | Pinned because of r10k. Need to decide how to deal with r10k being unmaintained. |
| openvox-agent | `fast_gettext` gem | `2.4.0` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-fast_gettext.rb) | `4.1.1` | Not done (still 2.4.0) | Pinned because of r10k. Need to decide how to deal with r10k being unmaintained. |
| openvox-server | org.bouncycastle/bcpkix, bcprov, bcutil, bctls | `1.83` | openvox-server/project.clj (some of these are transient deps) | `2.73.10` | Still 1.x (`bcpkix-jdk18on 1.85` on server `main`; 1.86 in [#637](https://github.com/OpenVoxProject/openvox-server/pull/637), open) | 2.x is the relatively new LTS version and includes a new bcutil library. Will require code changes; "nice to have" since 1.x is still maintained. |
| openvox-server | org.bouncycastle/bc-fips | `1.0.2.6` | `openvox-server/project.clj` | `2.1.2` | Unchanged | "Nice to have" — 1.x is still maintained and 2.x requires code changes |
| openvox-server | org.bouncycastle/bcpkix-fips | `1.0.8` | `openvox-server/project.clj` | `2.1.10` | Unchanged (1.0.13 in [#670](https://github.com/OpenVoxProject/openvox-server/pull/670), open) | "Nice to have" — 1.x is still maintained and 2.x requires code changes |
| openvox-server | org.bouncycastle/bctls-fips | `1.0.19` | `openvox-server/project.clj` | `2.1.22` | Unchanged (1.0.25 in [#671](https://github.com/OpenVoxProject/openvox-server/pull/671), open) | "Nice to have" — 1.x is still maintained and 2.x requires code changes |
| openvox-server | JRuby runtime (via `jruby-utils` -> `jruby-deps`) | `jruby-utils 5.3.6` (JRuby 9.4.x) | `openvox-server/project.clj` | JRuby 10.x (requires updated `jruby-deps` / `jruby-utils`) | **✅ Done** — `jruby-utils 7.0.0` / JRuby 10.1.1.0 with Ruby 4.0 semantics ([#525](https://github.com/OpenVoxProject/openvox-server/pull/525)), in 9.0.0-beta2 through rc1; `main` has `jruby-utils 7.0.4` / JRuby 10.1.2.0 ([#655](https://github.com/OpenVoxProject/openvox-server/pull/655)); beta1 had JRuby 10.0 ([#468](https://github.com/OpenVoxProject/openvox-server/pull/468)) | Was the largest risk area — resolved |
| openvox-server | cheshire | `5.13.0` | [openvox-server/project.clj](https://github.com/OpenVoxProject/openvox-server/blob/main/project.clj) and other sub-component project.clj | `6.x` | **Done** — 6.2.0 on `main` | |
| openvox-server | logback | `1.3.16` | openvox-server/project.clj and other sub-component project.clj | `1.5.x` | **Done** — 1.6.4 on `main` (1.6.3 in rc1), plus `logback-access-jetty12 2.0.15` (Jetty 12 migration complete, also backported to 8.x) | |
| openvox-server | logstash-logback-encoder | `7.4` | openvox-server/project.clj and other sub-component project.clj | `9.0` | Partial — upgraded to 9.0 then **downgraded to 8.1** (`ecd5d7b2`) | 9.0 pulls in Jackson 3.x while Cheshire needs Jackson 2.x. Carrying both inflates the packages and doubles the CVE tracking. |
| openvox-server | ring-core and ring-websocket-protocols | `1.14.2` | openvox-server/project.clj and other sub-component project.clj | `1.15.x` | **Done** — `ring-core 1.15.5` (issue from [PR #184](https://github.com/OpenVoxProject/openvox-server/pull/184) resolved by Jetty 12) | |
| openvox-server | io.dropwizard.metrics:metrics-core | `3.2.6` | openvox-server/project.clj and other sub-component project.clj | `4.2.38` | **Not done for 9.0** (still 3.2.6) | Test PR [#608](https://github.com/OpenVoxProject/openvox-server/pull/608) ("Dropwizard bump - DO NOT MERGE") is open. |
| openvox-server | org.clojure:tools.namespace | `0.3.1` | openvox-server/project.clj and other sub-component project.clj | `1.5.1` | **Done** — 1.5.1 | |
| openvoxdb | JRuby runtime for integration (via checked out `openvox-server`) | `puppetserver-ref-default: main` (JRuby 9.4.x) | `openvoxdb/ext/bin/config-puppetserver-test-ref`, `openvoxdb/ext/test-conf/puppetserver-ref-default` | JRuby 10.x (via updated `openvox-server` `jruby-deps` / `jruby-utils`) | **✅ Done** — follows openvox-server (JRuby 10.1 since server beta2) | |
| openvoxdb | org.bouncycastle/bc-fips | `1.0.2.6` | `openvoxdb/project.clj` | `2.1.2` | Unchanged | "Nice to have" — 1.x is still maintained and 2.x requires code changes |
| openvoxdb | org.bouncycastle/bcpkix-fips | `1.0.8` | `openvoxdb/project.clj` | `2.1.10` | Unchanged (1.0.13 in [#549](https://github.com/OpenVoxProject/openvoxdb/pull/549), open) | "Nice to have" — 1.x is still maintained and 2.x requires code changes |
| openvoxdb | org.bouncycastle/bctls-fips | `1.0.19` | `openvoxdb/project.clj` | `2.1.22`| Unchanged (1.0.25 in [#550](https://github.com/OpenVoxProject/openvoxdb/pull/550), open) | "Nice to have" — 1.x is still maintained and 2.x requires code changes |
| openvoxdb | beaker stack constraints | `beaker ~> 6.0`, `beaker-hostgenerator ~> 2.4`, `beaker-puppet ~> 4.0` | `openvoxdb/Gemfile` | `beaker 7.x`, `beaker-hostgenerator 3.x`, `beaker-puppet 4.4+` | Mostly done — `beaker ~> 7.6` landed; **`beaker-puppet` still `~> 4.0`** | |
| openvoxdb | integration default PostgreSQL major | `11` | `openvoxdb/ext/test-conf/pgver-default` | `18` (current major) | Partial — CI tests PG 15, 16, and 18; **`pgver-default` still `11`** | |
| openvoxdb | com.zaxxer:hikaricp | `5.1.0` | openvoxdb/project.clj | `7.x` | **Done** — 7.1.0 | |
| openvoxdb | org.bouncycastle/bcpkix, bcprov, bcutil, bctls | `1.83` | openvoxdb/project.clj (some of these are transient deps) | `2.73.10` | Still 1.x (now `bcpkix-jdk18on 1.86`) | 2.x LTS requires code changes; "nice to have" since 1.x is still maintained. |
| openvoxdb | cheshire | `5.13.0` | openvoxdb/project.clj and other sub-component project.clj | `6.x` | **Done** — 6.2.0 | |
| openvoxdb| logstash-logback-encoder | `7.4` | openvoxdb/project.clj and other sub-component project.clj | `9.0` | Partial — upgraded to 9.0 then **downgraded to 8.1** (`736d1a450`) | Same Jackson 2.x/3.x reason as openvox-server. |
| openbolt | `rubyzip` gem | `2.4.1` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-rubyzip.rb) | `3.2.2` | **✅ Done** — 3.7.0 in runtime `2026.09.24.1` (`1e91f5b`) | Was blocked on `winrm-fs`, which is now 1.3.7 |
| openbolt | `ruby_smb` gem | `1.1.0` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-ruby_smb.rb) | `3.3.16` | **Not done for 9.0** (still 1.1.0) | |
| openbolt | `faraday-follow_redirects` gem | `0.3.0` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-faraday-follow_redirects.rb) | `0.5.0` | **Not done for 9.0** (still 0.3.0) | Requires `puppet_forge` gem dep update |
| openbolt | `fast_gettext` gem | `2.4.0` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-fast_gettext.rb) | `4.1.1` | Not done (still 2.4.0) | Pinned because of r10k. Need to decide how to deal with r10k being unmaintained. |
| openbolt | `connection_pool` gem | `2.4.1` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-connection_pool.rb) | `3.0.2` | **Not done for 9.0** (still 2.4.1) | Behavior change requires testing |

## Work Items

### Ruby 4.0 compatibility

Ruby 4.0 is bundled in every 9.0.0 pre-release (4.0.7 as of rc2). Remaining items:

- [X] Set the minimum Ruby version for openvox — raised to 3.3.0 by [openvox#442](https://github.com/OpenVoxProject/openvox/pull/442) (merged 2026-07-02), then **decision revised**: [openvox#519](https://github.com/OpenVoxProject/openvox/pull/519) lowers the floor to **3.2.0** so plugin code synced to OpenVox 8 agents (Ruby 3.2) keeps working. Keep Ruby 3.2 in the CI matrix while 8.x agents are supported.
- [X] Merge [openvox#311](https://github.com/OpenVoxProject/openvox/pull/311) — required for tests to pass under Ruby 4 (merged 2026-04-07)
- [ ] Audit and resolve new warning messages introduced by Ruby 4. **No tracking issue or PR found as of 2026-09-29.**
- [ ] Assess impact of `net/http` no longer supplying a default `Content-Type` header ([ruby/net-http#205](https://github.com/ruby/net-http/issues/205)) — affects report processors and anything using `net/http` to POST to external APIs without explicitly setting a Content-Type. A monkey-patch restoring the old behavior is a fallback option (precedent: `File.exists?`). **As of 2026-09-29 there is no decision and no monkey-patch.** The built-in `http` report processor and `Puppet::HTTP` services set `Content-Type` explicitly (and `Puppet::HTTP::Client#post`/`#put` require it), so core is unaffected. Third-party report processors are covered only by the release-notes entry below.
- [X] Update `openfact` gemspec — done: [openfact#69](https://github.com/OpenVoxProject/openfact/pull/69) (merged 2026-07-15) drops Ruby 2.5/2.6; `required_ruby_version` is now `>= 3.0`. [openfact#44](https://github.com/OpenVoxProject/openfact/pull/44) (thor >= 1.5) merged 2026-07-31. Both released in openfact 6.0.0.
- [ ] Promote **openfact 6.2.1** into openvox ([openvox#692](https://github.com/OpenVoxProject/openvox/pull/692), open) — **GA blocker**, see [GA blockers](#ga-blockers-as-of-2026-09-29). 6.1.0 ([#668](https://github.com/OpenVoxProject/openvox/pull/668)) and 6.2.0 ([#677](https://github.com/OpenVoxProject/openvox/pull/677)) are already promoted.
- [X] Promote **openfact 6.0.0** into openvox — done via [openvox#575](https://github.com/OpenVoxProject/openvox/pull/575) (packaging pin) and [openvox#577](https://github.com/OpenVoxProject/openvox/pull/577) (Gemfile `~> 6.0`).

### JRuby 10 (for openvox-server / openvoxdb) — ✅ COMPLETE

Formerly the largest risk area for the release; **resolved and shipping since 9.0.0-beta1**.

- [X] JRuby 10.0.5.0 and 10.1.0.0 added to the openvox test matrix ([openvox#463](https://github.com/OpenVoxProject/openvox/pull/463)), with RSpec fixes for both
- [X] openfact CI tests JRuby 10.0.5.0 (with Java 21)
- [X] `jruby-utils 6.0.0` (JRuby 10.0) adopted in openvox-server ([openvox-server#468](https://github.com/OpenVoxProject/openvox-server/pull/468)) — JRuby 10.0 is compatible with Ruby 3.4, up from JRuby 9.4 / Ruby 3.1
- [X] JDK side: packages run Java 25 by default (Java 21 on EL 8), up from Java 17; JRuby 10 supports only Java 21 and 25

Remaining follow-up: none. **JRuby 10.1.1.0 (Ruby 4.0 semantics) landed via `jruby-utils 7.0.0`** ([openvox-server#525](https://github.com/OpenVoxProject/openvox-server/pull/525), merged 2026-07-24) and ships in server 9.0.0-beta2 — the server-side Ruby level now matches the agent's bundled Ruby 4.0.

### Deprecations

The following tables inventory individual deprecation removals being considered for OpenVox 9. Resolutions were decided in community discussion (2026-04-14) except where noted.

> Items resolved as **"Deferred to OpenVox 10"** have moved to the [[OpenVox 10 Release Planning]] page (tentative — that list will be re-confirmed when the 10 cycle opens).

> **✅ Status as of 2026-09-29 (unchanged since 2026-08-03): the OpenVox 9 deprecation program is complete.** All accepted openvox removals merged — #374, #389, #391, #393, #417, #418, #419, #348, #384, #385 (2026-08-03), and #170 (2026-08-03). **openfact is complete** — #111, #114, #121, #115; all released in openfact 6.0.0. The single exception: **#394 (`Puppet::SSL::Certificate`) merged and was then reverted in [#531](https://github.com/OpenVoxProject/openvox/pull/531)** — it broke openvox-server in FIPS mode and stays blocked (tracked on [[OpenVox 10 Release Planning]]).

### openvox

| Deprecation | Details | Resolution | PR | Notes |
| --- | --- | --- | --- | --- |
| [`puppet master` terminology](https://github.com/OpenVoxProject/openvox/issues/347) | Replace remaining `puppet master` references in CLI help, face descriptions, indirector text, reference docs, API endpoint docs, man pages, and localization template. Runtime compatibility code (`:master` run mode, settings aliases, route compatibility) and acceptance test role identifiers are excluded. | Accepted | [#348](https://github.com/OpenVoxProject/openvox/pull/348) (**merged 2026-07-30**) | Low functional risk (docs/strings only). Scoped from upstream puppetlabs/puppet#9572. |
| [`configprint` setting](https://github.com/OpenVoxProject/openvox/issues/337) | Remove `--configprint` in favor of `puppet config`. | Accepted | [#374](https://github.com/OpenVoxProject/openvox/pull/374) (**merged 2026-07-02**) | |
| [`Puppet::Indirector::Hiera` terminus](https://github.com/OpenVoxProject/openvox/issues/332) | Remove class; use `Puppet::DataBinding.indirection.terminus(:hiera)`. | Accepted | [#384](https://github.com/OpenVoxProject/openvox/pull/384) (**merged 2026-07-31**) | Hiera 3 artifact; functionally superseded since Hiera 5 was introduced. Tightly coupled to the data-binding settings deprecation below. |
| [Data-binding settings](https://github.com/OpenVoxProject/openvox/issues/338) | Remove `data_binding_terminus` and `environment_data_provider` settings; Hiera 5 is the supported path. | Accepted | [#385](https://github.com/OpenVoxProject/openvox/pull/385) (**merged 2026-08-03**) | |
| [`file { content => <checksum> }` filebucket retrieval](https://github.com/OpenVoxProject/openvox/issues/335) | Remove implicit filebucket retrieval via checksum literals in `content`. Migration: use static catalogs or explicit `source`. | Accepted | [#170](https://github.com/OpenVoxProject/openvox/pull/170) (**merged 2026-08-03** after in-place rework by the contributor) | jay7x strongly supports removal: "highly confusing feature." The magic string matching made it impossible to set file content that looks like a checksum. |
| [`source_permissions` parameter](https://github.com/OpenVoxProject/openvox/issues/340) | Deprecated in favor of explicit `owner`, `group`, and `mode`; remove from `file` type. | Un-deprecate | [#418](https://github.com/OpenVoxProject/openvox/pull/418) (**merged 2026-07-04**) | Remove the deprecation warning; feature is still in use. Windows fix is also needed but does not need to land first. |
| [`pluginsync` setting](https://github.com/OpenVoxProject/openvox/issues/339) | Remove setting and document final default behavior for plugin distribution. | Accepted | [#389](https://github.com/OpenVoxProject/openvox/pull/389) (**merged 2026-07-03**) | Setting appears to be dead code — not used anywhere anymore. Removal should be straightforward. |
| [Fine-grained `filetimeout` control](https://github.com/OpenVoxProject/openvox/issues/345) | Remove fine-grained numeric values; only coarse on/off semantics supported. | Un-deprecate | [#419](https://github.com/OpenVoxProject/openvox/pull/419) (**merged 2026-07-07**) | Was deprecated in favor of JRuby timers, but will be useful again as OpenVox moves away from the JVM. |
| [`regsubst()` encoding argument](https://github.com/OpenVoxProject/openvox/issues/336) | Fifth encoding argument has been ignored since Ruby 1.9; remove from dispatch signature. | Accepted | [#391](https://github.com/OpenVoxProject/openvox/pull/391) (**merged 2026-07-03**) | Functionally useless since 2007. |
| [PAL script evaluation APIs](https://github.com/OpenVoxProject/openvox/issues/343) | Remove `evaluate_script_string` and `evaluate_script_manifest`; use `with_script_compiler` + `evaluate_string`/`evaluate_file`. | Accepted | [#393](https://github.com/OpenVoxProject/openvox/pull/393) (**merged 2026-07-02**) | Both methods are trivial one-liner wrappers around `with_script_compiler`; migration path is mechanical. Deprecated since PAL's introduction. |
| [`Puppet::SSL::Certificate` class](https://github.com/OpenVoxProject/openvox/issues/344) | Remove compatibility class; use `Puppet::SSL::SSLProvider`. | ~~Accepted~~ **Reverted — blocked on FIPS** | [#394](https://github.com/OpenVoxProject/openvox/pull/394) (merged 2026-07-03); reverted by [#531](https://github.com/OpenVoxProject/openvox/pull/531) (2026-07-07) | Removal broke openvox-server in FIPS mode: this code path lets the server populate `$trusted` without the Ruby `OpenSSL` library, and `require 'openssl'` does not work under FIPS. Do not remove until the server has a FIPS-safe alternative (or the post-rewrite server no longer needs it). |
| [`Puppet::Util` environment wrapper helpers](https://github.com/OpenVoxProject/openvox/issues/342) | Runtime deprecation warnings added in 9 ([#417](https://github.com/OpenVoxProject/openvox/pull/417), **merged 2026-07-04**); removal deferred. | Warn in 9; removal deferred to OpenVox 10 | [#417](https://github.com/OpenVoxProject/openvox/pull/417) (**merged 2026-07-04**) | Removal ([#395](https://github.com/OpenVoxProject/openvox/pull/395)) tracked on [[OpenVox 10 Release Planning]]. |

### openfact

| Deprecation | Details | Resolution | PR | Notes |
| --- | --- | --- | --- | --- |
| [`ldapname` fact option and accessor](https://github.com/OpenVoxProject/openfact/issues/87) | Remove `attr_accessor :ldapname` from `Facter::Util::Fact`, the `:ldapname` option extraction, and collection-level forwarding. Already warns at runtime. Migration: use fact name and modern custom fact metadata. | Accepted | [#111](https://github.com/OpenVoxProject/openfact/pull/111) (**merged 2026-07-13**) | |
| [`Facter::Core::Execution.exec`](https://github.com/OpenVoxProject/openfact/issues/88) + [`Facter::Util::Resolution` `exec`/`which`](https://github.com/OpenVoxProject/openfact/issues/89) | Runtime deprecation warnings added in 9; removals deferred. | Warn in 9; removal deferred to OpenVox 10 | [#121](https://github.com/OpenVoxProject/openfact/pull/121) (**merged 2026-07-13**) | Removal ([#113](https://github.com/OpenVoxProject/openfact/pull/113)) tracked on [[OpenVox 10 Release Planning]]. |
| [Legacy timeout aliases in `execute`](https://github.com/OpenVoxProject/openfact/issues/90) | `time_limit` and `limit` silently accepted as aliases for `timeout`. Proposed two-phase: add deprecation warning in OpenVox 9, remove aliases in a subsequent major. | Accepted (warn in 9, remove in 10) | [#114](https://github.com/OpenVoxProject/openfact/pull/114) (**merged 2026-07-13**) | |
| [`Resolvable#limit` compatibility bridge](https://github.com/OpenVoxProject/openfact/issues/91) | `limit` is a historical alias for `timeout` on `LegacyFacter::Core::Resolvable`. Proposed two-phase: document/warn in OpenVox 9, remove or privatize in a subsequent major. | Accepted (warn in 9, remove in 10) | [#115](https://github.com/OpenVoxProject/openfact/pull/115) (**merged 2026-07-31**) | |

### openvox-server / openvoxdb

All Clojure-code deprecation cleanups were **rejected for OpenVox 9** (no deep Clojure expertise on the team; a future move of these components toward Ruby is under discussion). Those items now live on the [[OpenVox 10 Release Planning]] page under "Parked Clojure-code deprecations." The platform items were kept in 9 and completed:

| Item | Resolution | Notes |
| --- | --- | --- |
| JDK 25 support (server + db) | **✅ Done** | JRuby 10 supports only Java 21 and 25. Packages run Java 25 by default (Java 21 on EL 8); CI runs JDK 21 + 25. |
| Drop JDK 17 (server + db) | **✅ Done** | CI matrices are JDK 21 + 25 only; build environment moved to Alma 10 / Java 21 (`99c86727`). |



---

## Open Questions

- **✅ 9.0 code scope is complete (2026-08-03)**, and release candidates have shipped: agent rc1 (2026-09-04) through rc3 (2026-09-25), server/db rc1 (2026-09-09).
- **✅ Resolved: pre-RC puppet-runtime refresh.** rc1 took runtime `2026.09.02.1` (OpenSSL 3.5.8 CVE fixes), and rc2/rc3 took `2026.09.24.1` (Ruby 4.0.7, rubyzip 3.7.0). Recommend freezing at `2026.09.24.1` through GA unless a security fix lands.
- **⚠️ Still open: FIPS coverage gap.** #394 passed openvox CI but broke openvox-server only in FIPS mode, because nothing in the agent-side PR pipeline exercises the server's FIPS profile. We recommended at least a manual FIPS-mode server test against the RC build before GA. **No record of that test was found as of 2026-09-29.** The pending Java 21 pin for FIPS builds ([GA blockers](#ga-blockers-as-of-2026-09-29)) makes the test more pressing.
- **Timelines:** GA targeted for **as early as Friday 2026-10-02**, subject to the [GA blockers](#ga-blockers-as-of-2026-09-29) and a green acceptance run on the final package set.
- **GA checklist beyond code:** switch the docs `latest` alias to 9.x, and publish GA release notes that include the breaking changes listed below. The generated GitHub notes for the RCs do not collect them in one place.

---

## Release Notes Candidates

- **Ruby 4.0** is now the bundled AIO Ruby (Ruby 3.2 remains on the 8.x line). OpenSSL is now **3.5.x LTS**. The openvox gem supports Ruby **>= 3.2** (kept low for OpenVox 8 agent pluginsync compatibility; [#519](https://github.com/OpenVoxProject/openvox/pull/519)).
- **openvox-server runs JRuby 10.1 with Ruby 4.0 semantics** (up from JRuby 9.4 / Ruby 3.1; [openvox-server#468](https://github.com/OpenVoxProject/openvox-server/pull/468), [#525](https://github.com/OpenVoxProject/openvox-server/pull/525)) — the server-side Ruby now matches the agent's bundled Ruby 4.0.
- **openfact 6.0.0**: `ldapname` fact option removed; `search_path` now includes common `$PATH` elements ([openfact#138](https://github.com/OpenVoxProject/openfact/pull/138)); deprecation warnings added for `exec`/`which`, timeout aliases, and `Resolvable#limit` ahead of removal in OpenVox 10.
- Remaining `puppet master` terminology replaced with `server` across CLI help, docs, and man pages ([openvox#348](https://github.com/OpenVoxProject/openvox/pull/348)).
- **openvox-server and openvoxdb run on Java 25 by default** (Java 21 on EL 8), up from Java 17. Upgraders should do a full package upgrade and verify `update-alternatives --display java` points at 21+; Java 17 fails early with a `SequencedCollection` ClassNotFoundException.
- **openvoxdb is tested against PostgreSQL 15, 16, and 18.**
- **The `reports` setting now defaults to `none`** (was `store`). The server still accepts report submissions but stores nothing unless `reports` is set explicitly ([openvox#583](https://github.com/OpenVoxProject/openvox/pull/583)).
- **openvox-server only serves filebucket reads to `pp_cli_auth` certificates** ([openvox-server#549](https://github.com/OpenVoxProject/openvox-server/pull/549)). Agents keep `head` and `put` to store backups, but reading bucket content now requires the `pp_cli_auth` extension, so one agent can no longer retrieve content another node backed up. See the central-filebucket documentation ([openvox#585](https://github.com/OpenVoxProject/openvox/pull/585)).
- The AIO runtime no longer ships the vendored Java keystore (`/opt/puppetlabs/puppet/ssl/puppet-cacerts`). openvox-server falls back to the PEM CA bundle for `include_system_store` trust ([openvox#593](https://github.com/OpenVoxProject/openvox/pull/593), [openvox-server#558](https://github.com/OpenVoxProject/openvox-server/pull/558)).
- The `zone_core` module is no longer vendored ([openvox#592](https://github.com/OpenVoxProject/openvox/pull/592)), and the other vendored modules were updated to their latest versions ([openvox#589](https://github.com/OpenVoxProject/openvox/pull/589)).
- The systemd service provider no longer falls back to Debian SysVInit compatibility ([openvox#562](https://github.com/OpenVoxProject/openvox/pull/562)).
- **The `server` setting no longer defaults to `puppet`** ([openvox#536](https://github.com/OpenVoxProject/openvox/pull/536)). Agents must configure `server`, `server_list`, SRV records (`use_srv_records`), or the service-specific `ca_server`/`report_server`. Running as root with none of these raises an error ([#623](https://github.com/OpenVoxProject/openvox/pull/623), [#659](https://github.com/OpenVoxProject/openvox/pull/659), [#661](https://github.com/OpenVoxProject/openvox/pull/661)).
- The daemonized agent kills a forked run that outlives `runtimeout` ([openvox#642](https://github.com/OpenVoxProject/openvox/pull/642), [#643](https://github.com/OpenVoxProject/openvox/pull/643)).
- The gettext gem was dropped from the openvox-server JRuby gem set ([openvox-server#98](https://github.com/OpenVoxProject/openvox-server/pull/98)).
- openvoxdb termini can filter facts out before submission ([openvoxdb#502](https://github.com/OpenVoxProject/openvoxdb/pull/502)).
- OpenSSL 3.5.8 (10 CVE fixes) and Ruby 4.0.7 in the AIO runtime.
- **New `openvox9` package repositories** — install the `openvox9-release` package from apt/yum.voxpupuli.org. Pre-releases use tilde versioning (`9.0.0~beta1`) so the final 9.0.0 upgrades cleanly; alpha installs must downgrade to the beta.
- The `data_binding_terminus` and `environment_data_provider` settings and the Hiera 3 indirector terminus have been removed; Hiera 5 is the supported path ([#384](https://github.com/OpenVoxProject/openvox/pull/384), [#385](https://github.com/OpenVoxProject/openvox/pull/385)).
- `file { content => '<checksum>' }` no longer triggers implicit filebucket retrieval — file content that looks like a checksum is now managed literally ([#170](https://github.com/OpenVoxProject/openvox/pull/170)). Use static catalogs or explicit `source` for bucket-backed content.
- Agents now validate that a received catalog was compiled for this node ([#568](https://github.com/OpenVoxProject/openvox/pull/568)).
- The `--configprint` option has been removed; use `puppet config print` ([#374](https://github.com/OpenVoxProject/openvox/pull/374)).
- The `pluginsync` setting has been removed (dead code; [#389](https://github.com/OpenVoxProject/openvox/pull/389)).
- The ignored fifth "encoding" argument to `regsubst()` has been removed ([#391](https://github.com/OpenVoxProject/openvox/pull/391)).
- The deprecated PAL `evaluate_script_string`/`evaluate_script_manifest` APIs have been removed ([#393](https://github.com/OpenVoxProject/openvox/pull/393)).
- ~~The deprecated `Puppet::SSL::Certificate` compatibility class has been removed~~ **Reverted** ([#531](https://github.com/OpenVoxProject/openvox/pull/531)) — the class stays; openvox-server needs it to populate `$trusted` in FIPS mode.
- `filetimeout` fine-grained values no longer emit a deprecation warning — the setting stays ([#419](https://github.com/OpenVoxProject/openvox/pull/419)).
- `source_permissions` no longer emits a deprecation warning — the feature stays ([#418](https://github.com/OpenVoxProject/openvox/pull/418)).
- The `Puppet::Util` environment wrapper helpers (`get_env`, `set_env`, etc.) now emit runtime deprecation warnings ahead of removal in OpenVox 10 ([#417](https://github.com/OpenVoxProject/openvox/pull/417)).
- Report processors (and any code using `net/http` to POST data) must explicitly set a `Content-Type` header. Previously, `net/http` defaulted to `application/x-www-form-urlencoded`; it no longer does.
- The `pe_serverversion` fact has been removed ([openvox#397](https://github.com/OpenVoxProject/openvox/pull/397)).
- The `:posix` feature is decoupled from the `:syslog` library check ([openvox#458](https://github.com/OpenVoxProject/openvox/pull/458)).
- Deferred functions are preprocessed by default again ([openvox#462](https://github.com/OpenVoxProject/openvox/pull/462)).
- New platform: `windows-msys2-x64` agent build ([openvox#468](https://github.com/OpenVoxProject/openvox/pull/468)); Fedora 44 platform definitions ([openvox#455](https://github.com/OpenVoxProject/openvox/pull/455)).
