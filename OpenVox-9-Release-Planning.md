# OpenVox 9 Release Planning

**Release Manager:** [Steven Pritchard](https://github.com/silug)

## Release Focus

OpenVox 9 is a **platform support catch-up release**, not a feature release. New features belong in 10.x. The Release Manager is responsible for:
- Timelines
- Which Ruby, library, and JRuby versions to support and bundle
- Which deprecations land and which expired deprecations are finally removed

---

## Current Status (as of 2026-07-16)

> **🎉 9.0.0-beta1 of openvox-agent, openvox-server, and openvoxdb shipped 2026-07-15** — the first pre-release of the complete stack, published as a set to the new `openvox9` repositories. Install the `openvox9-release` package from [apt.voxpupuli.org](https://apt.voxpupuli.org/) / [yum.voxpupuli.org](https://yum.voxpupuli.org/); macOS packages at [downloads.voxpupuli.org/mac/openvox9](https://downloads.voxpupuli.org/mac/openvox9/); and Windows packages at [downloads.voxpupuli.org/windows/openvox9](https://downloads.voxpupuli.org/windows/openvox9/). Pre-release versions use a tilde (`9.0.0~beta1`) so they sort below the final 9.0.0; alpha installs must `dnf downgrade` to the beta.

### openvox (agent)

- `main` is now the OpenVox 9 development line; the `8.x` branch was split off for maintenance ([#425](https://github.com/OpenVoxProject/openvox/pull/425), [#428](https://github.com/OpenVoxProject/openvox/pull/428)). 8.27.0 and 8.28.0 have shipped from `8.x`.
- Pre-releases: [9.0.0-alpha1](https://github.com/OpenVoxProject/openvox/releases/tag/9.0.0-alpha1) (2026-05-21), [9.0.0-alpha2](https://github.com/OpenVoxProject/openvox/releases/tag/9.0.0-alpha2) (2026-06-10), **[9.0.0-beta1](https://github.com/OpenVoxProject/openvox/releases/tag/9.0.0-beta1) (2026-07-15)**.
- **Ruby 4.0** ships in all 9.0 pre-releases via puppet-runtime (first in runtime `2026.05.20.1`; beta1 pins `2026.07.06.1`). The `agent-runtime-8.x` runtime project keeps 8.x on Ruby 3.2.11.
- alpha2 picked up **OpenSSL 3.5.7** (15 CVE fixes) via runtime `2026.06.09.1`.
- Breaking changes already landed on `main`: remove `pe_serverversion` fact ([#397](https://github.com/OpenVoxProject/openvox/pull/397)), decouple `:posix` feature from `:syslog` library check ([#458](https://github.com/OpenVoxProject/openvox/pull/458)), return to preprocessing deferred functions by default ([#462](https://github.com/OpenVoxProject/openvox/pull/462)).
- New platform work in 9: `windows-msys2-x64` build ([#468](https://github.com/OpenVoxProject/openvox/pull/468); Ruby 4.0 builds use MSYS2 UCRT), Fedora 44 platform definitions ([#455](https://github.com/OpenVoxProject/openvox/pull/455)), EL 10 group-member management without libuser ([#476](https://github.com/OpenVoxProject/openvox/pull/476)).
- JRuby 10.0.5.0 and 10.1.0.0 added to the openvox test matrix ([#463](https://github.com/OpenVoxProject/openvox/pull/463)).
- Docs tooling switched from `puppet-strings` to `openvox-strings` ([#434](https://github.com/OpenVoxProject/openvox/pull/434)).
- **Deprecation-removal progress (2026-07-02 – 07-07):** merged — `configprint` ([#374](https://github.com/OpenVoxProject/openvox/pull/374)), `pluginsync` ([#389](https://github.com/OpenVoxProject/openvox/pull/389)), `regsubst` encoding arg ([#391](https://github.com/OpenVoxProject/openvox/pull/391)), PAL script eval APIs ([#393](https://github.com/OpenVoxProject/openvox/pull/393)), env-wrapper warnings ([#417](https://github.com/OpenVoxProject/openvox/pull/417)), `source_permissions` un-deprecation ([#418](https://github.com/OpenVoxProject/openvox/pull/418)), `filetimeout` un-deprecation ([#419](https://github.com/OpenVoxProject/openvox/pull/419), merged 2026-07-07). Still open: [#348](https://github.com/OpenVoxProject/openvox/pull/348), [#384](https://github.com/OpenVoxProject/openvox/pull/384)/[#385](https://github.com/OpenVoxProject/openvox/pull/385), and [#170](https://github.com/OpenVoxProject/openvox/pull/170) (needs rework). All remain targeted for 9.0.0 GA (see Deprecations below).
- **⚠️ Reverted:** the `Puppet::SSL::Certificate` removal ([#394](https://github.com/OpenVoxProject/openvox/pull/394), merged 2026-07-03) **broke openvox-server in FIPS mode** and was reverted by [#531](https://github.com/OpenVoxProject/openvox/pull/531) (2026-07-07). The class is how the server populates `$trusted` without Ruby's OpenSSL library, which cannot be `require`d under FIPS. The removal is blocked until the server has a FIPS-safe alternative.
- **Minimum Ruby version:** [#442](https://github.com/OpenVoxProject/openvox/pull/442) raised the gem floor to 3.3.0 (merged 2026-07-02), then [#519](https://github.com/OpenVoxProject/openvox/pull/519) (merged 2026-07-06) lowered it back to **3.2.0** — OpenVox 8 agents run Ruby 3.2 and execute plugin code synced from OpenVox 9 servers, so openvox code must stay Ruby 3.2-compatible.

### openfact

- **openfact 5.7.0** (released 2026-07-12) is pinned into openvox 9.0.0-beta1.
- Deprecation PRs merged 2026-07-13: `ldapname` removal ([#111](https://github.com/OpenVoxProject/openfact/pull/111)), timeout-alias warnings ([#114](https://github.com/OpenVoxProject/openfact/pull/114)), exec/which warnings ([#121](https://github.com/OpenVoxProject/openfact/pull/121)). [#115](https://github.com/OpenVoxProject/openfact/pull/115) (`Resolvable#limit` warning) is approved and awaiting merge.
- CI now tests JRuby 10.0.5.0 (with Java 21) alongside JRuby 9.4.x (Java 17); JRuby 9.3 testing dropped.
- The gemspec still claims Ruby `>= 2.5`; fixing that is still open — [#69](https://github.com/OpenVoxProject/openfact/pull/69) (drop Ruby 2.5/2.6 from gemspec and CI) and [#44](https://github.com/OpenVoxProject/openfact/pull/44) (thor >= 1.5).

### openvox-server

- **9.0.0-beta1 released 2026-07-15**; `main` has moved on to `9.1.0-SNAPSHOT`. An `8.x` maintenance branch exists (latest release: 8.14.1, 2026-06-24).
- **✅ JRuby 10 landed** ([#468](https://github.com/OpenVoxProject/openvox-server/pull/468)): `jruby-utils 6.0.0` brings JRuby 10.0, compatible with Ruby 3.4 (up from JRuby 9.4 / Ruby 3.1). This was the release's largest open risk — resolved and shipping in beta1.
- **Packages run on Java 25 by default** (Java 21 on EL 8) — up from Java 17. Upgraders must do a full package upgrade so the new Java comes in; under Java 17 the service fails early with a `ClassNotFoundException` for `java.util.SequencedCollection`.
- **Jetty 12 migration is complete** on `main` (and backported to `8.x` in [#320](https://github.com/OpenVoxProject/openvox-server/pull/320)): `trapperkeeper-webserver 12.0.3`, `logback 1.5.37`, `logback-access-jetty12 2.0.12`, `ring-core 1.15.5`.
- Build environment moved to Alma 10 / Java 21 (`99c86727`); CI runs JDK 21 + 25.

### openvoxdb

- **9.0.0-beta1 released 2026-07-15**; `main` has moved on to `9.1.0-SNAPSHOT`. An `8.x` maintenance branch exists (latest release: 8.14.1, 2026-06-24).
- Runs on **Java 25 by default (Java 21 on EL 8)**, matching openvox-server.
- **Tested against PostgreSQL 17 and 18** (up from 14 in OpenVox 8); the integration default (`ext/test-conf/pgver-default`) is still `11`.
- Dependency refresh landed: `HikariCP 7.1.0`, `cheshire 6.2.0`, and the beaker stack is now `beaker ~> 7.6`.

---

## Key Decisions

### Ruby version: 4.0 — ✅ shipped

Consensus reached to ship **Ruby 4.0 in the AIO packages**, and this has now happened: puppet-runtime `main` builds **Ruby 4.0.5** (since runtime `2026.05.20.1`), and both 9.0.0 alphas bundle it. Rationale:
- Keeps parity with Puppet 9 (Perforce is also going to Ruby 4)
- Extra time before EOL vs. Ruby 3.4 (though EOL dates not yet published for either)
- Ruby 4.0 was more of a milestone/vanity bump than a heavily breaking release

Ruby 3.2 went EOL at the end of March 2026; OpenVox 8.x continues to bundle Ruby 3.2.11 via the `agent-runtime-8.x` runtime project.

### Minimum supported Ruby: 3.2

Distinct from the *bundled* Ruby above: the openvox gem's floor was briefly raised to 3.3.0 ([#442](https://github.com/OpenVoxProject/openvox/pull/442), merged 2026-07-02) and is being lowered back to **3.2.0** ([#519](https://github.com/OpenVoxProject/openvox/pull/519)). Rationale: an OpenVox 9 server delivers plugin code to OpenVox 8 agents via pluginsync, and those agents run Ruby 3.2 — dropping 3.2 from the supported/tested matrix risks shipping plugins that break 8.x agents mid-fleet-upgrade. Ruby 3.2 stays in CI for as long as 8.x agents are supported against 9.x servers.

### Release staging: allowed — superseded by events

Agent (+ openfact) could have been released first, then server/openvoxdb, and the alpha phase worked that way (agent-only alpha1/alpha2). In the end **9.0.0-beta1 shipped all three components together (2026-07-15)** as a coordinated set to the new `openvox9` repositories, which moots the "ship agent GA early or hold it" question — the stack is now releasing together. Pre-release versions use tilde versioning (`9.0.0~beta1`) so package managers upgrade cleanly to the final 9.0.0.

> **Constraint:** openvox-server cannot be built without the agent — the server package has a metadata dependency on the agent, and the server loads the openvox gem at runtime. But for test builds, we can change the metadata on a dev openvox 8 package if needed. (openvox-server `main` CI now builds against openvox `main` / 9.0.0-alpha2.)

## Versioned Dependency Inventory

The table below inventories versioned dependencies pinned in packaging-related files for `openvox-agent` (from `openvox/packaging`), `openvox-server`, and `openvoxdb`, with status as of 2026-07-16.

| Product | Dependency | Version at planning time | Source | Target (v9) | Status (2026-07-16) | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| openvox-agent  | openssl gem constraint | `~> 3` | `openvox/Gemfile` | `3.5` | **Done at runtime level** — runtime ships OpenSSL 3.5.7; Gemfile constraint unchanged (`~> 3`, macOS only) | 3.5 is the latest LTS |
| openvox-agent  | Ruby runtime (via `puppet-runtime`) | `puppet-runtime 2026.02.16.1` (`ruby-3.2.10`) | `openvox/packaging/configs/components/puppet-runtime.json`, `puppet-runtime/configs/projects/agent-runtime-main.rb`, `puppet-runtime/component_info.json` | `Ruby 4.0.x` | **Done** — beta1 pins runtime `2026.07.06.1` (Ruby 4.0); `agent-runtime-8.x` keeps 8.x on Ruby 3.2.11 | |
| openvox-agent | `readline` | `8.1.2` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/readline.rb) | `8.3` | Not started (still 8.1.2) | Probably an easy upgrade, but need to test it |
| openvox-agent | `jwt` gem | `2.10.2` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-jwt.rb) | `3.1.2`? | Still 2.x (now 2.10.3) | Pinned because of r10k. Need to decide how to deal with r10k being unmaintained. |
| openvox-agent | `fast_gettext` gem | `2.4.0` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-fast_gettext.rb) | `4.1.1` | Not started (still 2.4.0) | Pinned because of r10k. Need to decide how to deal with r10k being unmaintained. |
| openvox-server | org.bouncycastle/bcpkix, bcprov, bcutil, bctls | `1.83` | openvox-server/project.clj (some of these are transient deps) | `2.73.10` | Still 1.x (now `bcpkix-jdk18on 1.84`) | 2.x is the relatively new LTS version and includes a new bcutil library. Will require code changes; "nice to have" since 1.x is still maintained. |
| openvox-server | org.bouncycastle/bc-fips | `1.0.2.6` | `openvox-server/project.clj` | `2.1.2` | Unchanged | "Nice to have" — 1.x is still maintained and 2.x requires code changes |
| openvox-server | org.bouncycastle/bcpkix-fips | `1.0.8` | `openvox-server/project.clj` | `2.1.10` | Unchanged | "Nice to have" — 1.x is still maintained and 2.x requires code changes |
| openvox-server | org.bouncycastle/bctls-fips | `1.0.19` | `openvox-server/project.clj` | `2.1.22` | Unchanged | "Nice to have" — 1.x is still maintained and 2.x requires code changes |
| openvox-server | JRuby runtime (via `jruby-utils` -> `jruby-deps`) | `jruby-utils 5.3.6` (JRuby 9.4.x) | `openvox-server/project.clj` | JRuby 10.x (requires updated `jruby-deps` / `jruby-utils`) | **✅ Done** — `jruby-utils 6.0.0` / JRuby 10.0 ([#468](https://github.com/OpenVoxProject/openvox-server/pull/468)), shipped in 9.0.0-beta1 | Was the largest risk area — resolved |
| openvox-server | cheshire | `5.13.0` | [openvox-server/project.clj](https://github.com/OpenVoxProject/openvox-server/blob/main/project.clj) and other sub-component project.clj | `6.x` | **Done** — 6.2.0 on `main` | |
| openvox-server | logback | `1.3.16` | openvox-server/project.clj and other sub-component project.clj | `1.5.x` | **Done** — 1.5.37, plus `logback-access-jetty12 2.0.12` (Jetty 12 migration complete, also backported to 8.x) | |
| openvox-server | logstash-logback-encoder | `7.4` | openvox-server/project.clj and other sub-component project.clj | `9.0` | Partial — upgraded to 9.0 then **downgraded to 8.1** (`ecd5d7b2`) | |
| openvox-server | ring-core and ring-websocket-protocols | `1.14.2` | openvox-server/project.clj and other sub-component project.clj | `1.15.x` | **Done** — `ring-core 1.15.5` (issue from [PR #184](https://github.com/OpenVoxProject/openvox-server/pull/184) resolved by Jetty 12) | |
| openvox-server | io.dropwizard.metrics:metrics-core | `3.2.6` | openvox-server/project.clj and other sub-component project.clj | `4.2.38` | Unchanged (3.2.6) | |
| openvox-server | org.clojure:tools.namespace | `0.3.1` | openvox-server/project.clj and other sub-component project.clj | `1.5.1` | **Done** — 1.5.1 | |
| openvoxdb | JRuby runtime for integration (via checked out `openvox-server`) | `puppetserver-ref-default: main` (JRuby 9.4.x) | `openvoxdb/ext/bin/config-puppetserver-test-ref`, `openvoxdb/ext/test-conf/puppetserver-ref-default` | JRuby 10.x (via updated `openvox-server` `jruby-deps` / `jruby-utils`) | **✅ Done** — follows openvox-server (JRuby 10.0 in 9.0.0-beta1) | |
| openvoxdb | org.bouncycastle/bc-fips | `1.0.2.6` | `openvoxdb/project.clj` | `2.1.2` | Unchanged | "Nice to have" — 1.x is still maintained and 2.x requires code changes |
| openvoxdb | org.bouncycastle/bcpkix-fips | `1.0.8` | `openvoxdb/project.clj` | `2.1.10` | Unchanged | "Nice to have" — 1.x is still maintained and 2.x requires code changes |
| openvoxdb | org.bouncycastle/bctls-fips | `1.0.19` | `openvoxdb/project.clj` | `2.1.22`| Unchanged | "Nice to have" — 1.x is still maintained and 2.x requires code changes |
| openvoxdb | beaker stack constraints | `beaker ~> 6.0`, `beaker-hostgenerator ~> 2.4`, `beaker-puppet ~> 4.0` | `openvoxdb/Gemfile` | `beaker 7.x`, `beaker-hostgenerator 3.x`, `beaker-puppet 4.4+` | Mostly done — `beaker ~> 7.6` landed; `beaker-puppet` still `~> 4.0` | |
| openvoxdb | integration default PostgreSQL major | `11` | `openvoxdb/ext/test-conf/pgver-default` | `18` (current major) | Partial — beta1 is tested against PG 17 and 18 (up from 14); `pgver-default` still `11` | |
| openvoxdb | com.zaxxer:hikaricp | `5.1.0` | openvoxdb/project.clj | `7.x` | **Done** — 7.1.0 | |
| openvoxdb | org.bouncycastle/bcpkix, bcprov, bcutil, bctls | `1.83` | openvoxdb/project.clj (some of these are transient deps) | `2.73.10` | Still 1.x (now `bcpkix-jdk18on 1.84`) | 2.x LTS requires code changes; "nice to have" since 1.x is still maintained. |
| openvoxdb | cheshire | `5.13.0` | openvoxdb/project.clj and other sub-component project.clj | `6.x` | **Done** — 6.2.0 | |
| openvoxdb| logstash-logback-encoder | `7.4` | openvoxdb/project.clj and other sub-component project.clj | `9.0` | Partial — upgraded to 9.0 then **downgraded to 8.1** (`736d1a450`) | |
| openbolt | `rubyzip` gem | `2.4.1` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-rubyzip.rb) | `3.2.2` | Not started (still 2.4.1) | Requires updating the `winrm-fs` gem or replacing it |
| openbolt | `ruby_smb` gem | `1.1.0` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-ruby_smb.rb) | `3.3.16` | Not started (still 1.1.0) | |
| openbolt | `faraday-follow_redirects` gem | `0.3.0` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-faraday-follow_redirects.rb) | `0.5.0` | Not started (still 0.3.0) | Requires `puppet_forge` gem dep update |
| openbolt | `fast_gettext` gem | `2.4.0` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-fast_gettext.rb) | `4.1.1` | Not started (still 2.4.0) | Pinned because of r10k. Need to decide how to deal with r10k being unmaintained. |
| openbolt | `connection_pool` gem | `2.4.1` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-connection_pool.rb) | `3.0.2` | Not started (still 2.4.1) | Behavior change requires testing |

## Work Items

### Ruby 4.0 compatibility

Ruby 4.0.5 is bundled in the 9.0.0 alphas. Remaining items:

- [X] Set the minimum Ruby version for openvox — raised to 3.3.0 by [openvox#442](https://github.com/OpenVoxProject/openvox/pull/442) (merged 2026-07-02), then **decision revised**: [openvox#519](https://github.com/OpenVoxProject/openvox/pull/519) lowers the floor to **3.2.0** so plugin code synced to OpenVox 8 agents (Ruby 3.2) keeps working. Keep Ruby 3.2 in the CI matrix while 8.x agents are supported.
- [X] Merge [openvox#311](https://github.com/OpenVoxProject/openvox/pull/311) — required for tests to pass under Ruby 4 (merged 2026-04-07)
- [ ] Audit and resolve new warning messages introduced by Ruby 4
- [ ] Assess impact of `net/http` no longer supplying a default `Content-Type` header ([ruby/net-http#205](https://github.com/ruby/net-http/issues/205)) — affects report processors and anything using `net/http` to POST to external APIs without explicitly setting a Content-Type. A monkey-patch restoring the old behavior is a fallback option (precedent: `File.exists?`).
- [ ] Update `openfact` gemspec — currently claims Ruby 2.5 compatibility, needs to reflect actual minimum. [openfact#69](https://github.com/OpenVoxProject/openfact/pull/69) drops Ruby 2.5/2.6 from the gemspec and CI (they have not actually worked since CI moved to Ruby 2.7+); related: [openfact#44](https://github.com/OpenVoxProject/openfact/pull/44#issuecomment-3106466986) (thor >= 1.5, has merge conflicts). Both still open.

### JRuby 10 (for openvox-server / openvoxdb) — ✅ COMPLETE

Formerly the largest risk area for the release; **resolved and shipping in 9.0.0-beta1**.

- [X] JRuby 10.0.5.0 and 10.1.0.0 added to the openvox test matrix ([openvox#463](https://github.com/OpenVoxProject/openvox/pull/463)), with RSpec fixes for both
- [X] openfact CI tests JRuby 10.0.5.0 (with Java 21)
- [X] `jruby-utils 6.0.0` (JRuby 10.0) adopted in openvox-server ([openvox-server#468](https://github.com/OpenVoxProject/openvox-server/pull/468)) — JRuby 10.0 is compatible with Ruby 3.4, up from JRuby 9.4 / Ruby 3.1
- [X] JDK side: packages run Java 25 by default (Java 21 on EL 8), up from Java 17; JRuby 10 supports only Java 21 and 25

Remaining follow-up: none blocking 9.0. JRuby 10.1 (expected to support Ruby 4.0 semantics) is a candidate for a later 9.x or 10.x update.

### Deprecations

The following tables inventory individual deprecation removals being considered for OpenVox 9. Resolutions were decided in community discussion (2026-04-14) except where noted.

> **Status as of 2026-07-16:** openvox merged — #374, #389, #391, #393, #417, #418, #419. **#394 (`Puppet::SSL::Certificate`) merged and was then reverted in [#531](https://github.com/OpenVoxProject/openvox/pull/531): it broke openvox-server in FIPS mode.** openfact merged 2026-07-13 — #111, #114, #121; #115 is approved and awaiting merge. Still open: openvox #348, #384, #385, and #170 (needs rework or a superseding PR) — **9.0.0-beta1 shipped without these four**; they remain targeted to land before 9.0.0 GA.

### openvox

| Deprecation | Details | Resolution | PR | Notes |
| --- | --- | --- | --- | --- |
| [`puppet doc` command](https://github.com/OpenVoxProject/openvox/issues/330) | Remove `Puppet::Application::Doc` and related man/reference docs. Migration: use `puppet-strings`. | Deferred to OpenVox 10 | [#371](https://github.com/OpenVoxProject/openvox/pull/371) | Charlie suggests that there are things that are not yet documented by `puppet-strings` and that we might want to un-deprecate this command. More research needed; see [openvox-docs#31](https://github.com/OpenVoxProject/openvox-docs/issues/31). Note: openvox has since switched from `puppet-strings` to `openvox-strings` ([#434](https://github.com/OpenVoxProject/openvox/pull/434)). |
| [`puppet master` terminology](https://github.com/OpenVoxProject/openvox/issues/347) | Replace remaining `puppet master` references in CLI help, face descriptions, indirector text, reference docs, API endpoint docs, man pages, and localization template. Runtime compatibility code (`:master` run mode, settings aliases, route compatibility) and acceptance test role identifiers are excluded. | Accepted | [#348](https://github.com/OpenVoxProject/openvox/pull/348) (open) | Low functional risk (docs/strings only). Scoped from upstream puppetlabs/puppet#9572. |
| [Partial CLI argument matching](https://github.com/OpenVoxProject/openvox/issues/334) | `trollop` silently accepts partial/hyphen-underscore-variant argument names; remove fallback and require exact names. | Deferred to OpenVox 10 | [#380](https://github.com/OpenVoxProject/openvox/pull/380) (draft) | **Caution:** jay7x and binford2k both warn blast radius could be large — users have many scripts with non-exact argument names. Removal was explicitly targeted for Puppet 9 in the deprecation commit. |
| [`configprint` setting](https://github.com/OpenVoxProject/openvox/issues/337) | Remove `--configprint` in favor of `puppet config`. | Accepted | [#374](https://github.com/OpenVoxProject/openvox/pull/374) (**merged 2026-07-02**) | |
| [Legacy `hiera*` functions](https://github.com/OpenVoxProject/openvox/issues/331) | `hiera`, `hiera_array`, `hiera_hash`, `hiera_include` still issue deprecation warnings at runtime (not hard-failing); remove the files entirely. Migration: use `lookup()`. | Deferred to OpenVox 10 | [#383](https://github.com/OpenVoxProject/openvox/pull/383) (draft) | Functions still warn rather than hard-fail on OpenVox 8 — removal would be a breaking change for users still relying on them. |
| [`Puppet::Indirector::Hiera` terminus](https://github.com/OpenVoxProject/openvox/issues/332) | Remove class; use `Puppet::DataBinding.indirection.terminus(:hiera)`. | Accepted | [#384](https://github.com/OpenVoxProject/openvox/pull/384) (open) | Hiera 3 artifact; functionally superseded since Hiera 5 was introduced. Tightly coupled to the data-binding settings deprecation below. |
| [Data-binding settings](https://github.com/OpenVoxProject/openvox/issues/338) | Remove `data_binding_terminus` and `environment_data_provider` settings; Hiera 5 is the supported path. | Accepted | [#385](https://github.com/OpenVoxProject/openvox/pull/385) (open) | |
| [PSON fallback paths](https://github.com/OpenVoxProject/openvox/issues/333) | Remove PSON serialization fallback from catalog indirector and the `allow_pson_serialization` setting. | Deferred to OpenVox 10 | [#388](https://github.com/OpenVoxProject/openvox/pull/388) (draft) | **High compatibility risk** if older agents still rely on PSON. Should be gated on confirming the supported agent matrix no longer includes PSON-only agents. |
| [`file { content => <checksum> }` filebucket retrieval](https://github.com/OpenVoxProject/openvox/issues/335) | Remove implicit filebucket retrieval via checksum literals in `content`. Migration: use static catalogs or explicit `source`. | Accepted | [#170](https://github.com/OpenVoxProject/openvox/pull/170) (open; **needs rework** — CI red with 10 spec failures + a duplicate-`elsif` lint after merging a year of `main` drift; likely to be superseded by a fresh PR) | jay7x strongly supports removal: "highly confusing feature." The magic string matching makes it impossible to set file content that looks like a checksum. There's a possibility that this might be intermingled with other functionality and not trivial to remove. |
| [`source_permissions` parameter](https://github.com/OpenVoxProject/openvox/issues/340) | Deprecated in favor of explicit `owner`, `group`, and `mode`; remove from `file` type. | Un-deprecate | [#418](https://github.com/OpenVoxProject/openvox/pull/418) (**merged 2026-07-04**) | Remove the deprecation warning; feature is still in use. Windows fix is also needed but does not need to land first. |
| [`pluginsync` setting](https://github.com/OpenVoxProject/openvox/issues/339) | Remove setting and document final default behavior for plugin distribution. | Accepted | [#389](https://github.com/OpenVoxProject/openvox/pull/389) (**merged 2026-07-03**) | Setting appears to be dead code — not used anywhere anymore. Removal should be straightforward. |
| [Fine-grained `filetimeout` control](https://github.com/OpenVoxProject/openvox/issues/345) | Remove fine-grained numeric values; only coarse on/off semantics supported. | Un-deprecate | [#419](https://github.com/OpenVoxProject/openvox/pull/419) (**merged 2026-07-07**) | Was deprecated in favor of JRuby timers, but will be useful again as OpenVox moves away from the JVM. |
| [Legacy `Puppet::Network` HTTP APIs](https://github.com/OpenVoxProject/openvox/issues/341) | Remove `Puppet::Network::HttpPool`, `Puppet::Network::HTTP::Connection`, and `format_to_mime`; use `Puppet.runtime[:http]` / `Puppet::HTTP::Client`. | Deferred to OpenVox 10 | [#390](https://github.com/OpenVoxProject/openvox/pull/390) (draft) | Deprecation commit indicates there may still be some usage. High plugin ecosystem risk. |
| [`regsubst()` encoding argument](https://github.com/OpenVoxProject/openvox/issues/336) | Fifth encoding argument has been ignored since Ruby 1.9; remove from dispatch signature. | Accepted | [#391](https://github.com/OpenVoxProject/openvox/pull/391) (**merged 2026-07-03**) | Functionally useless since 2007. |
| [`empty()` Numeric compatibility](https://github.com/OpenVoxProject/openvox/issues/346) | `empty(<Numeric>)` currently warns and returns `false`; remove Numeric dispatch and let it fail with a type error. Migration: use explicit checks. | Deferred to OpenVox 10 | [#392](https://github.com/OpenVoxProject/openvox/pull/392) (draft) | |
| [PAL script evaluation APIs](https://github.com/OpenVoxProject/openvox/issues/343) | Remove `evaluate_script_string` and `evaluate_script_manifest`; use `with_script_compiler` + `evaluate_string`/`evaluate_file`. | Accepted | [#393](https://github.com/OpenVoxProject/openvox/pull/393) (**merged 2026-07-02**) | Both methods are trivial one-liner wrappers around `with_script_compiler`; migration path is mechanical. Deprecated since PAL's introduction. |
| [`Puppet::SSL::Certificate` class](https://github.com/OpenVoxProject/openvox/issues/344) | Remove compatibility class; use `Puppet::SSL::SSLProvider`. | ~~Accepted~~ **Reverted — blocked on FIPS** | [#394](https://github.com/OpenVoxProject/openvox/pull/394) (merged 2026-07-03); reverted by [#531](https://github.com/OpenVoxProject/openvox/pull/531) (2026-07-07) | Removal broke openvox-server in FIPS mode: this code path lets the server populate `$trusted` without the Ruby `OpenSSL` library, and `require 'openssl'` does not work under FIPS. Do not remove until the server has a FIPS-safe alternative (or the post-rewrite server no longer needs it). |
| [`Puppet::Util` environment wrapper helpers](https://github.com/OpenVoxProject/openvox/issues/342) | Remove `get_env`, `get_environment`, `clear_environment`, `set_env`, `merge_environment`; use `ENV` directly or `withenv` for scoped overrides. | Deferred to OpenVox 10 | [#417](https://github.com/OpenVoxProject/openvox/pull/417) (warn, **merged 2026-07-04**); [#395](https://github.com/OpenVoxProject/openvox/pull/395) (removal, OpenVox 10, draft) | |

### openfact

| Deprecation | Details | Resolution | PR | Notes |
| --- | --- | --- | --- | --- |
| [`ldapname` fact option and accessor](https://github.com/OpenVoxProject/openfact/issues/87) | Remove `attr_accessor :ldapname` from `Facter::Util::Fact`, the `:ldapname` option extraction, and collection-level forwarding. Already warns at runtime. Migration: use fact name and modern custom fact metadata. | Accepted | [#111](https://github.com/OpenVoxProject/openfact/pull/111) (**merged 2026-07-13**) | |
| [`Facter::Core::Execution.exec`](https://github.com/OpenVoxProject/openfact/issues/88) | Remove deprecated `exec` method; callers should use `execute` directly (migration: `exec(cmd)` -> `execute(cmd, on_fail: nil)`). | Deferred to OpenVox 10 | [#121](https://github.com/OpenVoxProject/openfact/pull/121) (warn, **merged 2026-07-13**); [#113](https://github.com/OpenVoxProject/openfact/pull/113) (removal, OpenVox 10, draft) | |
| [`Facter::Util::Resolution` `exec`/`which` exposure](https://github.com/OpenVoxProject/openfact/issues/89) | Remove deprecated compatibility re-exposure of `which` and `exec` on `Facter::Util::Resolution`; use `Facter::Core::Execution` directly. Coordinate with #88. | Deferred to OpenVox 10 | [#121](https://github.com/OpenVoxProject/openfact/pull/121) (warn, **merged 2026-07-13**); [#113](https://github.com/OpenVoxProject/openfact/pull/113) (removal, OpenVox 10, draft) | Coordinate with #88. |
| [Legacy timeout aliases in `execute`](https://github.com/OpenVoxProject/openfact/issues/90) | `time_limit` and `limit` silently accepted as aliases for `timeout`. Proposed two-phase: add deprecation warning in OpenVox 9, remove aliases in a subsequent major. | Accepted (warn in 9, remove in 10) | [#114](https://github.com/OpenVoxProject/openfact/pull/114) (**merged 2026-07-13**) | |
| [`Resolvable#limit` compatibility bridge](https://github.com/OpenVoxProject/openfact/issues/91) | `limit` is a historical alias for `timeout` on `LegacyFacter::Core::Resolvable`. Proposed two-phase: document/warn in OpenVox 9, remove or privatize in a subsequent major. | Accepted (warn in 9, remove in 10) | [#115](https://github.com/OpenVoxProject/openfact/pull/115) (open, **approved** — awaiting merge) | |

### openvox-server

Recommendation: reject all Clojure code changes for OpenVox 9. No one on the team has deep Clojure expertise, and we are discussing moving these components to Ruby in a future release. Dependency/platform items are kept open.

| Deprecation | Details | Resolution | PR | Notes |
| --- | --- | --- | --- | --- |
| [`master.allow-header-cert-info`](https://github.com/OpenVoxProject/openvox-server/issues/207) | Remove deprecated `master.allow-header-cert-info` key; only `authorization.allow-header-cert-info` honored. Already warns at startup. Migration: config key rename. | Rejected | | Clojure code change; defer to post-rewrite. |
| [`jruby-puppet.master-*` config aliases](https://github.com/OpenVoxProject/openvox-server/issues/211) | Remove `master-conf-dir`, `master-code-dir`, `master-var-dir`, `master-run-dir`, `master-log-dir` from schema; only `server-*` equivalents accepted. | Rejected | | Clojure code change; defer to post-rewrite. silug notes this deprecation has no user-visible runtime warning — only code comments. |
| [`puppet-admin` `client-whitelist`](https://github.com/OpenVoxProject/openvox-server/issues/208) | Remove deprecated inline whitelist authorization from `puppet-admin`; require `conf.d/auth.conf`. Already warns at startup. | Rejected | | Clojure code change; defer to post-rewrite. |
| [CA `certificate-status` `client-whitelist`](https://github.com/OpenVoxProject/openvox-server/issues/209) | Remove deprecated whitelist access-control from CA certificate-status section; require `conf.d/auth.conf`. Already warns at startup. | Rejected | | Clojure code change; defer to post-rewrite. |
| [Client-whitelist wrapper middleware](https://github.com/OpenVoxProject/openvox-server/issues/213) | Remove `wrap-with-trapperkeeper-or-client-whitelist-authorization` shim in ringutils. Closely coupled to #208 and #209. | Rejected | | Clojure code change; defer to post-rewrite. |
| [CA directory inside `ssldir`](https://github.com/OpenVoxProject/openvox-server/issues/210) | Remove compatibility handling for old `<ssldir>/ca` CA directory location; require migrated `/etc/puppetlabs/puppetserver/ca` layout. Already warns at startup. | Rejected | | Clojure code change; defer to post-rewrite. High risk for environments that haven't run CA migration. |
| [Legacy routes service](https://github.com/OpenVoxProject/openvox-server/issues/212) | Remove legacy 3.x compatibility routing service and route rewrites. | Rejected | | Clojure code change; defer to post-rewrite. "Soft" deprecation — inferred from code comments, no explicit runtime warning. High risk for older agent traffic. |
| [JDK 8/9/10 support state](https://github.com/OpenVoxProject/openvox-server/issues/214) | Currently classified as `:deprecated` with runtime warning. Support already effectively removed — only newer JDKs work. Cleanup of stale deprecation code/messages. | | | nmburgan confirms support is already gone; a startup check refuses to run on unsupported JDKs. Mostly code cleanup. |
| JDK 25 support | JRuby 10 only supports Java 21 and 25; need to add and test JDK 25 support. | **Done on `main`** | | Java 25 in CI and marked supported (`733d76b6`, `9bf43b33`). |
| Drop JDK 17 | JRuby 10 only supports Java 21 and 25; will need to drop JDK 17 support. | **Done on `main`** | | `main` CI matrix is JDK 21 + 25 only; build environment moved to Alma 10 / Java 21 (`99c86727`). |

### openvoxdb

Recommendation: same as openvox-server — reject Clojure code changes for OpenVox 9; defer to post-rewrite.

| Deprecation | Details | Resolution | PR | Notes |
| --- | --- | --- | --- | --- |
| [Obsolete config key redirections](https://github.com/OpenVoxProject/openvoxdb/issues/203) | Stop silent redirection of obsolete keys (`facts-blacklist` -> `facts-blocklist`, etc.); reject with clear startup error. | Rejected | | Clojure code change; defer to post-rewrite. |
| [Retired config options still accepted](https://github.com/OpenVoxProject/openvoxdb/issues/204) | `warn-retirements` logs warnings for retired `[database]` keys, `[repl]` block, etc. but still accepts them. Move to consistent hard rejection. | Rejected | | Clojure code change; defer to post-rewrite. |
| [Old command versions](https://github.com/OpenVoxProject/openvoxdb/issues/209) | Deprecated command payload versions still accepted by runtime processor (with warning) even though HTTP API rejects them. Retire from command processor. | Rejected | | Clojure code change; defer to post-rewrite. silug notes: "might make sense to let this die with the Clojure implementation." |
| [`jdbc/call-with-array-converted-query-rows`](https://github.com/OpenVoxProject/openvoxdb/issues/210) | Remove deprecated JDBC helper; use `call-with-query-rows` with explicit conversions. | Rejected | | Clojure code change; defer to post-rewrite. |
| [Benchmark CLI `--rand-perc` / `--threads`](https://github.com/OpenVoxProject/openvoxdb/issues/211) | Remove deprecated `--rand-perc` flag and `--threads` alias for `--senders`. | Rejected | | Clojure code change; defer to post-rewrite. `--threads` deprecated in v8.2.0, `--rand-perc` in v8.5.0. |
| [HTTP `X-Deprecation` endpoint wrapper](https://github.com/OpenVoxProject/openvoxdb/issues/213) | `deprecated-app` helper injects `X-Deprecation` headers but has no active in-repo call sites. Possibly dead code since 2015. | Rejected | | Clojure code change; defer to post-rewrite. Puppet termini still consume `x-deprecation` headers — coordinate if removing. |
| [JDK 8/9/10 support state](https://github.com/OpenVoxProject/openvoxdb/issues/212) | Currently `:deprecated` with runtime warning. Support already effectively dropped. Mirrors openvox-server #214. | | | Align with openvox-server decision. |
| JDK 25 support | openvox-server will require it; add support for openvoxdb as well. | **Done on `main`** | | CI runs JDK 21 + 25. |
| Drop JDK 17 | openvox-server will be dropping it; drop for openvoxdb as well. | **Done on `main`** | | CI matrix is JDK 21 + 25 only. |



---

## Open Questions

- **GA timing:** beta1 of the full stack is out (2026-07-15). Remaining before GA: land the four open openvox deprecation PRs (#348, #384, #385, #170), gather beta feedback (especially mixed 8/9 fleets and the Java 25/21 upgrade path), and fix the Windows signing pipeline.
- **Deprecation removals before GA:** Still to land: #348, #384, #385, #170 (needs rework), and openfact #115/#69/#44. The `Puppet::SSL::Certificate` removal (#394) was reverted (#531, FIPS breakage) and is off the 9.0 list.
- **FIPS coverage gap:** #394 passed openvox CI but broke openvox-server only in FIPS mode — nothing in the agent-side PR pipeline exercises the server's FIPS profile. Worth considering a cross-repo FIPS smoke test before GA.
- **Timelines:** TBD by the Release Manager

---

## Release Notes Candidates

- **Ruby 4.0** is now the bundled AIO Ruby (Ruby 3.2 remains on the 8.x line). OpenSSL is now **3.5.x LTS**. The openvox gem supports Ruby **>= 3.2** (kept low for OpenVox 8 agent pluginsync compatibility; [#519](https://github.com/OpenVoxProject/openvox/pull/519)).
- **openvox-server runs JRuby 10.0** (Ruby 3.4-compatible, up from JRuby 9.4 / Ruby 3.1; [openvox-server#468](https://github.com/OpenVoxProject/openvox-server/pull/468)).
- **openvox-server and openvoxdb run on Java 25 by default** (Java 21 on EL 8), up from Java 17. Upgraders should do a full package upgrade and verify `update-alternatives --display java` points at 21+; Java 17 fails early with a `SequencedCollection` ClassNotFoundException.
- **openvoxdb is tested against PostgreSQL 17 and 18**, up from 14.
- **New `openvox9` package repositories** — install the `openvox9-release` package from apt/yum.voxpupuli.org. Pre-releases use tilde versioning (`9.0.0~beta1`) so the final 9.0.0 upgrades cleanly; alpha installs must downgrade to the beta.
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
