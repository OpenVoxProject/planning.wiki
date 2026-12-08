# OpenVox 10 Release Planning

> ## ⚠️ Tentative — nothing on this page is decided
>
> This page is a **landing zone for future planning**, not a commitment. OpenVox 9 shipped on 2026-10-02 (see [[OpenVox 9 Release Planning]] for the archive and release-note links); the OpenVox 10 cycle has not opened, has **no Release Manager, no agreed timeline, and no confirmed scope** (a May 2027 target has been proposed, see below). Everything below is a candidate list carried forward from OpenVox 9 planning or collected from community requests. Every item — including the "scheduled" deprecation removals — should be **re-confirmed by community discussion when the 10 cycle actually opens**. Decisions recorded on the [[OpenVox 9 Release Planning]] page reflect the 9 cycle only.
>
> Want something considered for OpenVox 10? File an issue in the relevant repo, add the `openvox-10` label (it exists in the main OpenVoxProject repos), and add a link here.

## Release focus (expected, not decided)

OpenVox 9 was deliberately a platform-support catch-up release. The working assumption is that **new features return in 10.x**, alongside the deprecation removals that were deferred out of 9 after their warnings shipped.

**Proposed timing (not agreed): May 2027.** Raised at the Vox Pupuli sync on 2026-12-08. The [OpenSSL roadmap](https://openssl-library.org/roadmap/) lists OpenSSL 4.2 as the next LTS, planned for April 2027 and supported until April 2032. The roadmap gives no day and says dates may change. Shipping the 10.x agent on 4.2 ([puppet-runtime#375](https://github.com/OpenVoxProject/puppet-runtime/issues/375)) would put the release at about May 2027. That leaves roughly a month after 4.2 ships, so the runtime work would need to start against OpenSSL 4.0/4.1. The release date also bears on the OpenVox 8 end-of-life date, which hasn't been announced yet.

## Components in scope

OpenVox 10 planning covers the whole OpenVox family, **including OpenFact and OpenBolt**:

| Component | Versioning | What it means for 10 |
| --- | --- | --- |
| openvox (agent), openvox-server, openvoxdb | OpenVox major version | Ship as 10.x. |
| **OpenBolt** | **Matches OpenVox.** OpenBolt went from 5.6.0 straight to [9.0.0](https://github.com/OpenVoxProject/openbolt/releases/tag/9.0.0) (2026-11-11), built on OpenVox 9; there are no OpenBolt 6–8 releases. Current: [9.1.0](https://github.com/OpenVoxProject/openbolt/releases/tag/9.1.0). | OpenBolt 10 is built on OpenVox 10 (the gem currently depends on `openvox ~> 9.0`). See [OpenBolt](#openbolt) below. |
| **OpenFact** | **Its own schedule.** 5.x pairs with OpenVox 8 and 6.x with OpenVox 9 (current: 6.2.3). OpenFact is not renumbered to match. | Minor and patch releases continue independently. **If OpenVox 10 needs breaking OpenFact changes, they ship in a new OpenFact major (7.0.0) released in sync with OpenVox 10.** The deferred openfact removals below are breaking, so landing any of them implies that synced major. |

---

## Deprecation removals deferred from OpenVox 9

These were reviewed in the OpenVox 9 community discussion (2026-04-14) and resolved as **"Deferred to OpenVox 10"** — real user impact was judged to need more runway. The linked PRs exist (all currently drafts) but were written against the 9-era codebase and will likely need rework. Deferral was a 9-cycle decision, not a promise: each item needs a fresh go/no-go when 10 planning opens.

### openvox

| Deprecation | Details | PR | Notes |
| --- | --- | --- | --- |
| [`puppet doc` command](https://github.com/OpenVoxProject/openvox/issues/330) | Remove `Puppet::Application::Doc` and related man/reference docs. Migration: use strings-based tooling. | [#371](https://github.com/OpenVoxProject/openvox/pull/371) (draft) | **May be un-deprecated instead**: Charlie notes some things are not yet documented by the strings tooling; more research needed — see [openvox-docs#31](https://github.com/OpenVoxProject/openvox-docs/issues/31). openvox switched from `puppet-strings` to `openvox-strings` ([#434](https://github.com/OpenVoxProject/openvox/pull/434)) during the 9 cycle. |
| [Partial CLI argument matching](https://github.com/OpenVoxProject/openvox/issues/334) | `trollop` silently accepts partial/hyphen-underscore-variant argument names; remove fallback and require exact names. | [#380](https://github.com/OpenVoxProject/openvox/pull/380) (draft) | **Caution:** jay7x and binford2k both warn blast radius could be large — users have many scripts with non-exact argument names. Removal was explicitly targeted for Puppet 9 in the upstream deprecation commit. |
| [Legacy `hiera*` functions](https://github.com/OpenVoxProject/openvox/issues/331) | `hiera`, `hiera_array`, `hiera_hash`, `hiera_include` still issue deprecation warnings at runtime (not hard-failing); remove the files entirely. Migration: use `lookup()`. | [#383](https://github.com/OpenVoxProject/openvox/pull/383) (draft) | Functions still warn rather than hard-fail — removal is a breaking change for users still relying on them. |
| [PSON fallback paths](https://github.com/OpenVoxProject/openvox/issues/333) | Remove PSON serialization fallback from catalog indirector and the `allow_pson_serialization` setting. | [#388](https://github.com/OpenVoxProject/openvox/pull/388) (draft) | **High compatibility risk** if older agents still rely on PSON. Gate on confirming the supported agent matrix no longer includes PSON-only agents. |
| [Legacy `Puppet::Network` HTTP APIs](https://github.com/OpenVoxProject/openvox/issues/341) | Remove `Puppet::Network::HttpPool`, `Puppet::Network::HTTP::Connection`, and `format_to_mime`; use `Puppet.runtime[:http]` / `Puppet::HTTP::Client`. | [#390](https://github.com/OpenVoxProject/openvox/pull/390) (draft) | Deprecation commit indicates there may still be some usage. High plugin ecosystem risk. |
| [`empty()` Numeric compatibility](https://github.com/OpenVoxProject/openvox/issues/346) | `empty(<Numeric>)` currently warns and returns `false`; remove Numeric dispatch and let it fail with a type error. Migration: use explicit checks. | [#392](https://github.com/OpenVoxProject/openvox/pull/392) (draft) | |
| [`Puppet::Util` environment wrapper helpers](https://github.com/OpenVoxProject/openvox/issues/342) | Remove `get_env`, `get_environment`, `clear_environment`, `set_env`, `merge_environment`; use `ENV` directly or `withenv` for scoped overrides. | [#395](https://github.com/OpenVoxProject/openvox/pull/395) (draft) | Runtime deprecation warnings shipped in OpenVox 9 ([#417](https://github.com/OpenVoxProject/openvox/pull/417), merged 2026-07-04), so the ecosystem gets a full major-release cycle of notice. |

### Other openvox candidates (not reviewed in the 9 cycle)

These were found in the 9-cycle deprecation inventory but never made it into the 2026-04-14 community review, so they have no 9-cycle resolution at all.

| Deprecation | Details | Issue / PR | Notes |
| --- | --- | --- | --- |
| [`[master]` settings section compatibility](https://github.com/OpenVoxProject/openvox/issues/827) | `[master]` is still accepted and treated as `[server]` (`ALLOWED_SECTION_NAMES` and the section aliasing in `lib/puppet/settings.rb`; `config set/delete --section master` special cases in `lib/puppet/face/config.rb`). Migration: rename `[master]` to `[server]` in `puppet.conf`. | Warn first, then remove: [#827](https://github.com/OpenVoxProject/openvox/issues/827) | **Users get no warning today**: a `[master]` section in `puppet.conf` is read silently (the existing deprecation warning only fires when code calls `settings.use(:master)`). #827 proposes a 9.x warning, then removal in 10. Upstream deprecation dates from PUP-10669 (2020); only the docs/help wording was handled in 9 ([#348](https://github.com/OpenVoxProject/openvox/pull/348)). The `:master` run mode is a separate decision. |
| [`sha1()` function](https://github.com/OpenVoxProject/openvox/issues/828) | Remove `lib/puppet/parser/functions/sha1.rb`. Migration: `sha256()` from stdlib. | [#828](https://github.com/OpenVoxProject/openvox/issues/828); warn first via [#382](https://github.com/OpenVoxProject/openvox/pull/382) (draft) | **Does not warn today**, on `main` or `8.x`. Needs the #382 deprecation warning to ship in a 9.x release before removal can be considered; otherwise removal in 10 would come with no notice. |
| [`include_legacy_facts` setting](https://github.com/OpenVoxProject/openvox/issues/836) | Remove the setting and its branch in `lib/puppet/indirector/facts/facter.rb`. Migration: use structured facts (`$facts['os']['family']`) in manifests and Hiera. | [#836](https://github.com/OpenVoxProject/openvox/issues/836) | Pairs with the OpenFact legacy-facts removal ([openfact#276](https://github.com/OpenVoxProject/openfact/issues/276)). Needs a 9.x warning when the setting is `true` first. Hiera paths using legacy facts would break silently. New proposal for 10, not from the 9-cycle inventory. |

### openfact

Any of these removals is a breaking change, so landing one means an OpenFact 7.0.0 released alongside OpenVox 10 (see [Components in scope](#components-in-scope)).

| Deprecation | Details | PR | Notes |
| --- | --- | --- | --- |
| [`Facter::Core::Execution.exec`](https://github.com/OpenVoxProject/openfact/issues/88) | Remove deprecated `exec` method; callers should use `execute` directly (migration: `exec(cmd)` -> `execute(cmd, on_fail: nil)`). | [#113](https://github.com/OpenVoxProject/openfact/pull/113) (draft) | Runtime warnings shipped in OpenVox 9 ([#121](https://github.com/OpenVoxProject/openfact/pull/121), merged 2026-07-13). |
| [`Facter::Util::Resolution` `exec`/`which` exposure](https://github.com/OpenVoxProject/openfact/issues/89) | Remove deprecated compatibility re-exposure of `which` and `exec` on `Facter::Util::Resolution`; use `Facter::Core::Execution` directly. | [#113](https://github.com/OpenVoxProject/openfact/pull/113) (draft) | Coordinate with #88 (same PR). Warnings shipped in OpenVox 9 ([#121](https://github.com/OpenVoxProject/openfact/pull/121)). |
| [Legacy timeout aliases in `execute`](https://github.com/OpenVoxProject/openfact/issues/272) | Remove `time_limit` and `limit` as aliases for `timeout`. | (removal PR not yet written) | Phase 2 of [#90](https://github.com/OpenVoxProject/openfact/issues/90); phase 1 (warn) shipped in openfact 6.0.0 ([#114](https://github.com/OpenVoxProject/openfact/pull/114), merged 2026-07-13). Open question in #272: once removed, the aliases would be silently ignored (no timeout at all) unless they raise an error instead. |
| [`Resolvable#limit` compatibility bridge](https://github.com/OpenVoxProject/openfact/issues/273) | Remove or privatize `limit` as a historical alias for `timeout` on `LegacyFacter::Core::Resolvable`. | (removal PR not yet written) | Phase 2 of [#91](https://github.com/OpenVoxProject/openfact/issues/91); phase 1 (warn) shipped in openfact 6.0.0 ([#115](https://github.com/OpenVoxProject/openfact/pull/115), merged 2026-07-31). Nothing in openfact's `lib/` calls it, so #273 proposes plain removal. Can share a PR with #272. |
| [Legacy facts](https://github.com/OpenVoxProject/openfact/issues/276) | Remove the 99 legacy fact classes (`TYPE = :legacy`), the `legacy` fact group, `--show-legacy`, and the legacy special cases in the fact loader. | (removal PR not yet written) | New proposal for 10, not from the 9-cycle inventory. Pairs with openvox [#836](https://github.com/OpenVoxProject/openvox/issues/836). Open question: warn in 6.x when a legacy fact is queried by name. |

## OpenBolt

OpenBolt now shares the OpenVox major version, so its next major is OpenBolt 10, built on OpenVox 10. No OpenBolt deprecation removals have been inventoried yet. Known carry-over items:

| Item | Notes |
| --- | --- |
| Gem refresh deferred from 9 | Deferred from the OpenVox 9 dependency work: `rubyzip` 3.x (needs a `winrm-fs` update or replacement), `ruby_smb` 3.x, `faraday-follow_redirects` 0.5 (needs a `puppet_forge` update), `connection_pool` 3.x (behavior change). As of 9.1.0 the gemspec still pins `ruby_smb ~> 1.0` and `winrm-fs ~> 1.3`. See the dependency inventory on [[OpenVox 9 Release Planning]]. |
| [openbolt#30](https://github.com/OpenVoxProject/openbolt/issues/30) | Deal with the `json` gem's deprecation of silently accepting duplicate keys when parsing. |
| OpenVox 10 language changes | OpenBolt compiles plans and `apply` blocks with the bundled OpenVox, so OpenVox 10 removals (for example the `hiera*` functions or `empty()` on Numeric, if accepted) reach OpenBolt users too and belong in OpenBolt 10's upgrade notes. |

## Blocked — do not remove without new prerequisites

| Item | Why it's blocked |
| --- | --- |
| [`Puppet::SSL::Certificate` class](https://github.com/OpenVoxProject/openvox/issues/344) | Removed in the 9 cycle ([#394](https://github.com/OpenVoxProject/openvox/pull/394)) and **reverted within days** ([#531](https://github.com/OpenVoxProject/openvox/pull/531)): openvox-server uses this code path to populate `$trusted` without the Ruby `OpenSSL` library, and `require 'openssl'` does not work under FIPS. Removal stays blocked until the server has a FIPS-safe alternative (or a post-rewrite server no longer needs it). Related lesson: agent-side CI does not exercise the server's FIPS profile. |

## Parked Clojure-code deprecations (post-rewrite backlog)

These openvox-server and openvoxdb deprecation cleanups were **rejected for OpenVox 9** (community discussion, 2026-04-14): no one on the team has deep Clojure expertise, and the project is discussing moving these components to Ruby. They are parked behind that conversation — if a rewrite happens, most of this dies with the Clojure implementation; if not, they need a fresh go/no-go for 10.

### openvox-server

| Deprecation | Details | Notes |
| --- | --- | --- |
| [`master.allow-header-cert-info`](https://github.com/OpenVoxProject/openvox-server/issues/207) | Remove deprecated `master.allow-header-cert-info` key; only `authorization.allow-header-cert-info` honored. Already warns at startup. Migration: config key rename. | |
| [`jruby-puppet.master-*` config aliases](https://github.com/OpenVoxProject/openvox-server/issues/211) | Remove `master-conf-dir`, `master-code-dir`, `master-var-dir`, `master-run-dir`, `master-log-dir` from schema; only `server-*` equivalents accepted. | silug notes this deprecation has no user-visible runtime warning — only code comments. |
| [`puppet-admin` `client-whitelist`](https://github.com/OpenVoxProject/openvox-server/issues/208) | Remove deprecated inline whitelist authorization from `puppet-admin`; require `conf.d/auth.conf`. Already warns at startup. | |
| [CA `certificate-status` `client-whitelist`](https://github.com/OpenVoxProject/openvox-server/issues/209) | Remove deprecated whitelist access-control from CA certificate-status section; require `conf.d/auth.conf`. Already warns at startup. | |
| [Client-whitelist wrapper middleware](https://github.com/OpenVoxProject/openvox-server/issues/213) | Remove `wrap-with-trapperkeeper-or-client-whitelist-authorization` shim in ringutils. | Closely coupled to #208 and #209. |
| [CA directory inside `ssldir`](https://github.com/OpenVoxProject/openvox-server/issues/210) | Remove compatibility handling for old `<ssldir>/ca` CA directory location; require migrated `/etc/puppetlabs/puppetserver/ca` layout. Already warns at startup. | High risk for environments that haven't run CA migration. |
| [Legacy routes service](https://github.com/OpenVoxProject/openvox-server/issues/212) | Remove legacy 3.x compatibility routing service and route rewrites. | "Soft" deprecation — inferred from code comments, no explicit runtime warning. High risk for older agent traffic. |
| [JDK 8/9/10 support state](https://github.com/OpenVoxProject/openvox-server/issues/214) | Stale `:deprecated` classification with runtime warning; support is already effectively removed (a startup check refuses unsupported JDKs). | Mostly code/message cleanup. |

### openvoxdb

| Deprecation | Details | Notes |
| --- | --- | --- |
| [Obsolete config key redirections](https://github.com/OpenVoxProject/openvoxdb/issues/203) | Stop silent redirection of obsolete keys (`facts-blacklist` -> `facts-blocklist`, etc.); reject with clear startup error. | |
| [Retired config options still accepted](https://github.com/OpenVoxProject/openvoxdb/issues/204) | `warn-retirements` logs warnings for retired `[database]` keys, `[repl]` block, etc. but still accepts them. Move to consistent hard rejection. | |
| [Old command versions](https://github.com/OpenVoxProject/openvoxdb/issues/209) | Deprecated command payload versions still accepted by runtime processor (with warning) even though HTTP API rejects them. Retire from command processor. | silug notes: "might make sense to let this die with the Clojure implementation." |
| [`jdbc/call-with-array-converted-query-rows`](https://github.com/OpenVoxProject/openvoxdb/issues/210) | Remove deprecated JDBC helper; use `call-with-query-rows` with explicit conversions. | |
| [Benchmark CLI `--rand-perc` / `--threads`](https://github.com/OpenVoxProject/openvoxdb/issues/211) | Remove deprecated `--rand-perc` flag and `--threads` alias for `--senders`. | `--threads` deprecated in v8.2.0, `--rand-perc` in v8.5.0. |
| [HTTP `X-Deprecation` endpoint wrapper](https://github.com/OpenVoxProject/openvoxdb/issues/213) | `deprecated-app` helper injects `X-Deprecation` headers but has no active in-repo call sites. Possibly dead code since 2015. | Puppet termini still consume `x-deprecation` headers — coordinate if removing. |
| [JDK 8/9/10 support state](https://github.com/OpenVoxProject/openvoxdb/issues/212) | Stale `:deprecated` classification; support already effectively dropped. Mirrors openvox-server #214. | |

## Feature candidates

OpenVox 9 deliberately deferred features; this is where they start queueing. **None of these are accepted — they are requests to evaluate.**

| Request | Summary |
| --- | --- |
| [openvox#554](https://github.com/OpenVoxProject/openvox/issues/554) — Avoid bundling CA certificates | RHEL users must override the CA certificates bundled with the agent on every upgrade to make TLS work (e.g. when installing Foreman). Investigate pointing the agent at the system-wide CA store instead; the bundling appears related to shipping OpenSSL for FIPS reasons. |
| [openvox-server#806](https://github.com/OpenVoxProject/openvox-server/issues/806) — openvox-ca as a first-class CA | Make [openvox-ca](https://github.com/voxpupuli/openvox-ca) (Go, drop-in compatible with the built-in Clojure CA) a supported alternative: server config without the built-in CA, packages, acceptance tests, docs. Open: does it move into the OpenVoxProject org, and could it become the default? |
| [openvox#835](https://github.com/OpenVoxProject/openvox/issues/835) — Define certname syntax | The allowed characters in a certname have never been defined; the agent only rejects non-printable/non-ASCII characters and upper case, and the server CA enforces a different, stricter rule that still allows underscores. Proposal: DNS host name rules, enforced on the agent and in every CA. Open questions: underscores, single-label names, migration of existing certificates. `backwards-incompatible`; needs a 9.x warning first. |
| [planning#86](https://github.com/OpenVoxProject/planning/issues/86) — Post-quantum cryptography | Parent issue. Hybrid X25519MLKEM768 key exchange, ML-DSA agent keys ([openvox#837](https://github.com/OpenVoxProject/openvox/issues/837)), server TLS and built-in CA ([openvox-server#808](https://github.com/OpenVoxProject/openvox-server/issues/808)), CA key rotation command ([openvoxserver-ca#75](https://github.com/OpenVoxProject/openvoxserver-ca/issues/75)); data encrypted at rest with hiera-eyaml is separate ([voxpupuli/hiera-eyaml#450](https://github.com/voxpupuli/hiera-eyaml/issues/450)); openvox-ca already tracks its side in [voxpupuli/openvox-ca#694](https://github.com/voxpupuli/openvox-ca/issues/694). **Consequence:** OpenVox 8 agents (OpenSSL 3.0, Ruby 3.2) can't verify ML-DSA, so an ML-DSA CA cuts them off. The server side may need BouncyCastle JSSE (non-FIPS) or JDK 28. |
| [openvox-server#807](https://github.com/OpenVoxProject/openvox-server/issues/807) — Reduce or remove Jackson | Cheshire pulls in Jackson. Switching to jsonista was suggested, but jsonista also depends on Jackson (`jackson-core`/`jackson-databind`). Options: drop unused Jackson modules (CBOR, Smile, Afterburner), or move to a Jackson-free library such as `data.json` or charred. Applies to openvoxdb too. May be parked behind the server-language decision. |
| [puppet-runtime#371](https://github.com/OpenVoxProject/puppet-runtime/issues/371) — One portable Linux runtime per architecture | Build the agent runtime once for `linux-amd64` and `linux-aarch64` using the [rv-ruby](https://github.com/spinel-coop/rv-ruby) approach, instead of once per distro version. Open: glibc baseline, FIPS, system-library integration, whether packages stay per distro. |
| [planning#87](https://github.com/OpenVoxProject/planning/issues/87) — Metrics and tracing overhaul | Replace Dropwizard Metrics 3.2.6 (2017) in openvox-server, openvoxdb and the trapperkeeper metrics libraries; consider OpenTelemetry metrics (Prometheus `/metrics/v3`), tracing and log correlation. An OTel metrics prototype exists on contributor fork branches (`feature/otel`) but is not upstream yet. Design notes: [[Metrics and tracing overhaul]]. The draft Dropwizard bump PRs change user-visible metric names, and `/metrics/v1`, `/metrics/v2` (Jolokia) and Graphite need a keep-or-remove decision, so this fits a major release. |
| [openvox-server#823](https://github.com/OpenVoxProject/openvox-server/issues/823) — Deprecate and remove naive autosigning | Make `autosign = true` (sign every CSR) impossible, so production setups must use glob- or policy-based autosigning. Possibly bundle the [autosign](https://github.com/voxpupuli/autosign) gem for policy-based signing. Needs a deprecation warning in 9.x before removal in 10. |
| [puppet-runtime#375](https://github.com/OpenVoxProject/puppet-runtime/issues/375) — Agent runtime on OpenSSL 4.2 LTS | Move the agent runtime from OpenSSL 3.5 (LTS until 2030-04-08) to 4.2 (LTS, planned April 2027, until April 2032). Open questions: Ruby `openssl` gem support, the validated FIPS provider, other bundled components, older platform toolchains. Drives the proposed May 2027 date above. Agent only: the server and DB use the JVM's TLS. |
| [planning#88](https://github.com/OpenVoxProject/planning/issues/88) — Containers and Kubernetes as release artifacts | The openvox-server and openvoxdb images (ghcr.io and Docker Hub) would be built, tagged, tested and announced with each release, instead of on their own schedule. Also decide how Kubernetes deployment is supported: [openvox-helm-chart](https://github.com/OpenVoxProject/openvox-helm-chart), the community [openvox-operator](https://slauger.github.io/openvox-operator/) (a personal repository today, so adopting it needs a conversation with its maintainer), or both. |
| [planning#89](https://github.com/OpenVoxProject/planning/issues/89) — Future of internationalization | Translations are dormant: `disable_i18n` defaults to true, the gettext dependencies still ship, and the server and DB carry only an Esperanto test catalog. Decide whether to revive, keep dormant, or remove. Removal would be backwards-incompatible for modules that call the translation functions. |

## Bigger conversations (no decisions made)

- **Server implementation language.** The recurring discussion about moving openvox-server/openvoxdb components from Clojure toward Ruby. The Clojure-code deprecation cleanups **rejected for 9** (see "Parked Clojure-code deprecations" above) are parked behind this conversation. Three issues now frame it, and together they would allow a deployment with no JVM:
  - [planning#85](https://github.com/OpenVoxProject/planning/issues/85): evaluate a Ruby-native server based on [simp-webrick](https://github.com/trevor-vaughan/simp-webrick), with `Ractor` for parallel compiles and `Ruby::Box` (experimental in Ruby 4.0) for environment isolation.
  - [openvox-server#806](https://github.com/OpenVoxProject/openvox-server/issues/806): openvox-ca as the CA.
  - [openvoxdb#692](https://github.com/OpenVoxProject/openvoxdb/issues/692): a Clojure-free OpenVoxDB.
- **r10k maintenance debt.** r10k is unmaintained and pins `jwt` and `fast_gettext` (and friends) in puppet-runtime. A decision is needed: adopt, replace, or vendor around it.
- **Build simplification.** Ongoing interest in simplifying the build and packaging pipeline (vanagon, ezbake, puppet-runtime). Not tracked as one issue; specific proposals get their own issues (for example [puppet-runtime#371](https://github.com/OpenVoxProject/puppet-runtime/issues/371) above, and the older [planning#25](https://github.com/OpenVoxProject/planning/issues/25) on removing ezbake).
- **Debian repository codenames.** Switch the apt repositories from version numbers to codenames (for example `trixie` instead of `debian13`, `noble` instead of `ubuntu24.04`). Likely to happen in openvox-release-infra as routine work, so not tracked as an issue unless it needs a user-facing migration.
- **PostgreSQL support floor.** OpenVoxDB still accepts PostgreSQL 14 (`oldest-supported-db [14 0]`), which reached end of life in November 2026. PostgreSQL 15 ends in November 2027, during the 10.x series. Raising the minimum (to 16, for example) is a breaking change, so it belongs in 10. PostgreSQL 19 support isn't a 10-only item: it's wanted for the next OpenVoxDB release ([openvoxdb#701](https://github.com/OpenVoxProject/openvoxdb/issues/701)).
- **Ruby support floor.** OpenVox 9 keeps the gem floor at Ruby 3.2 for 8.x-agent pluginsync compatibility. When 8.x agents leave support, 10 can raise the floor.
