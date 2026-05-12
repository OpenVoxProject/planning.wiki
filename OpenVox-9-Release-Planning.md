# OpenVox 9 Release Planning

**Release Manager:** [Steven Pritchard](https://github.com/silug)

## Release Focus

OpenVox 9 is a **platform support catch-up release**, not a feature release. New features belong in 10.x. The Release Manager is responsible for:
- Timelines
- Which Ruby, library, and JRuby versions to support and bundle
- Which deprecations land and which expired deprecations are finally removed

---

## Key Decisions

### Ruby version: 4.0
Consensus reached to ship **Ruby 4.0 in the AIO packages**. Rationale:
- Keeps parity with Puppet 9 (Perforce is also going to Ruby 4)
- Extra time before EOL vs. Ruby 3.4 (though EOL dates not yet published for either)
- Ruby 4.0 was more of a milestone/vanity bump than a heavily breaking release

Ruby 3.2 goes EOL at the end of March 2026, making an upgrade path urgent regardless.

### Release staging: allowed
Agent (+ openfact) can be released first, then server/openvoxdb — with at most weeks between them. The new 9 agent should be tested against the latest 8 server during the interim. Decision on whether to ship agent immediately when ready or hold it as a release candidate until server/db are done is **still open** (no need to decide yet).

> **Constraint:** openvox-server cannot be built without the agent — the server package has a metadata dependency on the agent, and the server loads the openvox gem at runtime. But for test builds, we can change the metadata on a dev openvox 8 package if needed.

## Versioned Dependency Inventory

The table below inventories versioned dependencies currently pinned in packaging-related files for `openvox-agent` (from `openvox/packaging`), `openvox-server`, and `openvoxdb`.

| Product | Dependency | Current Version / Constraint | Source | New Major Version (v9) | Notes |
| --- | --- | --- | --- | --- | --- |
| openvox-agent  | openssl gem constraint | `~> 3` | `openvox/Gemfile` | `3.5` | 3.5 is the latest LTS |
| openvox-agent  | Ruby runtime (via `puppet-runtime`) | `puppet-runtime 2026.02.16.1` (includes `ruby-3.2.10`) | `openvox/packaging/configs/components/puppet-runtime.json`, `puppet-runtime/configs/projects/agent-runtime-main.rb`, `puppet-runtime/component_info.json` | `Ruby 4.0.1` | |
| openvox-agent | `readline` | `8.1.2` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/readline.rb) | `8.3` | Probably an easy upgrade, but need to test it |
| openvox-agent | `jwt` gem | `2.10.2` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-jwt.rb) | `3.1.2`? | Pinned because of r10k. Need to decide how to deal with r10k being unmaintained. |
| openvox-agent | `fast_gettext` gem | `2.4.0` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-fast_gettext.rb) | `4.1.1` | Pinned because of r10k. Need to decide how to deal with r10k being unmaintained. |
| openvox-server | org.bouncycastle/bcpkix, bcprov, bcutil, bctls | `1.83` | openvox-server/project.clj (some of these are transient deps) | `2.73.10` | This is the relatively new LTS version, and includes a new bcutil library. Will require code changes, consider as "nice to have" since 1.x is still maintained. |
| openvox-server | org.bouncycastle/bc-fips | `1.0.2.6` | `openvox-server/project.clj` | `2.1.2` | Consider this "nice to have", since 1.x is still maintained and 2.x requires code changes |
| openvox-server | org.bouncycastle/bcpkix-fips | `1.0.8` | `openvox-server/project.clj` | `2.1.10` | Consider this "nice to have", since 1.x is still maintained and 2.x requires code changes |
| openvox-server | org.bouncycastle/bctls-fips | `1.0.19` | `openvox-server/project.clj` | `2.1.22` | Consider this "nice to have", since 1.x is still maintained and 2.x requires code changes |
| openvox-server | JRuby runtime (via `jruby-utils` -> `jruby-deps`) | `jruby-utils 5.3.6` (resolves `jruby-deps 9.4.12.1-1` / JRuby 9.4.x)                    | `openvox-server/project.clj` | `JRuby 10.0.4.0` (requires updated `jruby-deps` / `jruby-utils`) | |
| openvox-server | cheshire | `5.13.0` | [openvox-server/project.clj](https://github.com/OpenVoxProject/openvox-server/blob/4a7cf4f98356ca8c76f54bc78d54f242466b9dfe/project.clj#L56) and other sub-component project.clj | `6.1.0` | Likely to be easy, needs testing |
| openvox-server | logback | `1.3.16` | openvox-server/project.clj and other sub-component project.clj | `1.5.32` | [Held back because of Jetty 10](https://github.com/OpenVoxProject/trapperkeeper/commit/a235780ec4bad1fcf5946912d81684ec49802b6a), needs updating after we move to Jetty 12 and will require adding the logback.access 2.x component |
| openvox-server | logstash-logback-encoder | `7.4` | openvox-server/project.clj and other sub-component project.clj | `9.0` | Likely needs the core logback components updated |
| openvox-server | ring-core and ring-websocket-protocols | `1.14.2` | openvox-server/project.clj and other sub-component project.clj | `1.15.3` | Need to fix the issue noted in [this PR](https://github.com/OpenVoxProject/openvox-server/pull/184) |
| openvox-server | io.dropwizard.metrics:metrics-core | `3.2.6` | openvox-server/project.clj and other sub-component project.clj | `4.2.38` | |
| openvox-server | org.clojure:tools.namespace | `0.3.1` | openvox-server/project.clj and other sub-component project.clj | `1.5.1` | Likely an easy upgrade |
| openvoxdb | JRuby runtime for integration (via checked out `openvox-server`) | `puppetserver-ref-default: main` (currently resolves `jruby-utils 5.3.6` / JRuby 9.4.x) | `openvoxdb/ext/bin/config-puppetserver-test-ref`, `openvoxdb/ext/test-conf/puppetserver-ref-default`                                                      | `JRuby 10.0.4.0` (via updated `openvox-server` `jruby-deps` / `jruby-utils`) | |
| openvoxdb | org.bouncycastle/bc-fips | `1.0.2.6` | `openvoxdb/project.clj` | `2.1.2` | Consider this "nice to have", since 1.x is still maintained and 2.x requires code changes |
| openvoxdb | org.bouncycastle/bcpkix-fips | `1.0.8` | `openvoxdb/project.clj` | `2.1.10` | Consider this "nice to have", since 1.x is still maintained and 2.x requires code changes |
| openvoxdb | org.bouncycastle/bctls-fips | `1.0.19` | `openvoxdb/project.clj` | `2.1.22`| Consider this "nice to have", since 1.x is still maintained and 2.x requires code changes |
| openvoxdb | beaker stack constraints | `beaker ~> 6.0`, `beaker-hostgenerator ~> 2.4`, `beaker-puppet ~> 4.0` | `openvoxdb/Gemfile`                                                                                                                                       | `beaker 7.4.1`, `beaker-hostgenerator 3.4.0`, `beaker-puppet 4.4.0` | |
| openvoxdb | integration default PostgreSQL major | `11` | `openvoxdb/ext/test-conf/pgver-default` | `18` (current major) | Already test 16/17, just need to add 18 |
| openvoxdb | com.zaxxer:hikaricp | `5.1.0` | openvoxdb/project.clj | `7.0.2` | |
| openvoxdb | org.bouncycastle/bcpkix, bcprov, bcutil, bctls | `1.83` | openvoxdb/project.clj (some of these are transient deps) | `2.73.10` | This is the relatively new LTS version, and includes a new bcutil library. Will require code changes, consider as "nice to have" since 1.x is still maintained. |
| openvoxdb | cheshire | `5.13.0` | openvoxdb/project.clj and other sub-component project.clj | `6.1.0` | Likely to be easy, needs testing |
| openvoxdb| logstash-logback-encoder | `7.4` | openvoxdb/project.clj and other sub-component project.clj | `9.0` | Likely needs the core logback components updated |
| openbolt | `rubyzip` gem | `2.4.1` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-rubyzip.rb) | `3.2.2` | Requires updated the `winrm-fs` gem or replacing it |
| openbolt | `ruby_smb` gem | `1.1.0` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-ruby_smb.rb) | `3.3.16` | |
| openbolt | `faraday-follow_redirects` gem | `0.3.0` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-faraday-follow_redirects.rb) | `0.5.0` | Requires `puppet_forge` gem dep update |
| openbolt | `fast_gettext` gem | `2.4.0` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-fast_gettext.rb) | `4.1.1` | Pinned because of r10k. Need to decide how to deal with r10k being unmaintained. |
| openbolt | `connection_pool` gem | `2.4.1` | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-connection_pool.rb) | `3.0.2` | Behavior change requires testing |

## Work Items

### Ruby 4.0 compatibility

- [ ] Raise the minimum Ruby version for openvox to 3.3 ([openvox#442](https://github.com/OpenVoxProject/openvox/pull/442))
- [X] Merge [openvox#311](https://github.com/OpenVoxProject/openvox/pull/311) — required for tests to pass under Ruby 4
- [ ] Audit and resolve new warning messages introduced by Ruby 4
- [ ] Assess impact of `net/http` no longer supplying a default `Content-Type` header ([ruby/net-http#205](https://github.com/ruby/net-http/issues/205)) — affects report processors and anything using `net/http` to POST to external APIs without explicitly setting a Content-Type. A monkey-patch restoring the old behavior is a fallback option (precedent: `File.exists?`).
- [ ] Update `openfact` gemspec — currently claims Ruby 2.5 compatibility, needs to reflect actual minimum ([openfact#44](https://github.com/OpenVoxProject/openfact/pull/44#issuecomment-3106466986))

### JRuby 10 (for openvox-server / openvoxdb)

- [JRuby 10.0.3.0](https://www.jruby.org/2026/02/02/jruby-10-0-3-0.html) targets Ruby 3.4 compatibility
- JRuby 10.1.0.0 is expected to support Ruby 4.0

This is the largest risk area for the release.

- [ ] Identify someone with deep openvox-server/openvoxdb expertise to lead the JRuby 10 upgrade
- [ ] Work through known intractable issues encountered when trying to update to the latest JRuby 9.4 — those will likely resurface

### Deprecations

The following tables inventory individual deprecation removals being considered for OpenVox 9. The Resolution column will be filled in based on community discussion (2026-04-14) except where noted.

### openvox

| Deprecation | Details | Resolution | PR | Notes |
| --- | --- | --- | --- | --- |
| [`puppet doc` command](https://github.com/OpenVoxProject/openvox/issues/330) | Remove `Puppet::Application::Doc` and related man/reference docs. Migration: use `puppet-strings`. | Deferred to OpenVox 10 | [#371](https://github.com/OpenVoxProject/openvox/pull/371) | Charlie suggests that there are things that are not yet documented by `puppet-strings` and that we might want to un-deprecate this command. More research needed; see [openvox-docs#31](https://github.com/OpenVoxProject/openvox-docs/issues/31). |
| [`puppet master` terminology](https://github.com/OpenVoxProject/openvox/issues/347) | Replace remaining `puppet master` references in CLI help, face descriptions, indirector text, reference docs, API endpoint docs, man pages, and localization template. Runtime compatibility code (`:master` run mode, settings aliases, route compatibility) and acceptance test role identifiers are excluded. | Accepted | [#348](https://github.com/OpenVoxProject/openvox/pull/348) | Low functional risk (docs/strings only). Scoped from upstream puppetlabs/puppet#9572. |
| [Partial CLI argument matching](https://github.com/OpenVoxProject/openvox/issues/334) | `trollop` silently accepts partial/hyphen-underscore-variant argument names; remove fallback and require exact names. | Deferred to OpenVox 10 | [#380](https://github.com/OpenVoxProject/openvox/pull/380) | **Caution:** jay7x and binford2k both warn blast radius could be large — users have many scripts with non-exact argument names. Removal was explicitly targeted for Puppet 9 in the deprecation commit. |
| [`configprint` setting](https://github.com/OpenVoxProject/openvox/issues/337) | Remove `--configprint` in favor of `puppet config`. | Accepted | [#374](https://github.com/OpenVoxProject/openvox/pull/374) | |
| [Legacy `hiera*` functions](https://github.com/OpenVoxProject/openvox/issues/331) | `hiera`, `hiera_array`, `hiera_hash`, `hiera_include` still issue deprecation warnings at runtime (not hard-failing); remove the files entirely. Migration: use `lookup()`. | Deferred to OpenVox 10 | [#383](https://github.com/OpenVoxProject/openvox/pull/383) | Functions still warn rather than hard-fail on OpenVox 8 — removal would be a breaking change for users still relying on them. |
| [`Puppet::Indirector::Hiera` terminus](https://github.com/OpenVoxProject/openvox/issues/332) | Remove class; use `Puppet::DataBinding.indirection.terminus(:hiera)`. | Accepted | [#384](https://github.com/OpenVoxProject/openvox/pull/384) | Hiera 3 artifact; functionally superseded since Hiera 5 was introduced. Tightly coupled to the data-binding settings deprecation below. |
| [Data-binding settings](https://github.com/OpenVoxProject/openvox/issues/338) | Remove `data_binding_terminus` and `environment_data_provider` settings; Hiera 5 is the supported path. | Accepted | [#385](https://github.com/OpenVoxProject/openvox/pull/385) | |
| [PSON fallback paths](https://github.com/OpenVoxProject/openvox/issues/333) | Remove PSON serialization fallback from catalog indirector and the `allow_pson_serialization` setting. | Deferred to OpenVox 10 | [#388](https://github.com/OpenVoxProject/openvox/pull/388) | **High compatibility risk** if older agents still rely on PSON. Should be gated on confirming the supported agent matrix no longer includes PSON-only agents. |
| [`file { content => <checksum> }` filebucket retrieval](https://github.com/OpenVoxProject/openvox/issues/335) | Remove implicit filebucket retrieval via checksum literals in `content`. Migration: use static catalogs or explicit `source`. | Accepted | [#170](https://github.com/OpenVoxProject/openvox/pull/170) | jay7x strongly supports removal: "highly confusing feature." The magic string matching makes it impossible to set file content that looks like a checksum. There's a possibility that this might be intermingled with other functionality and not trivial to remove. |
| [`source_permissions` parameter](https://github.com/OpenVoxProject/openvox/issues/340) | Deprecated in favor of explicit `owner`, `group`, and `mode`; remove from `file` type. | Un-deprecate | [#418](https://github.com/OpenVoxProject/openvox/pull/418) | Remove the deprecation warning; feature is still in use. Windows fix is also needed but does not need to land first. |
| [`pluginsync` setting](https://github.com/OpenVoxProject/openvox/issues/339) | Remove setting and document final default behavior for plugin distribution. | Accepted | [#389](https://github.com/OpenVoxProject/openvox/pull/389) | Setting appears to be dead code — not used anywhere anymore. Removal should be straightforward. |
| [Fine-grained `filetimeout` control](https://github.com/OpenVoxProject/openvox/issues/345) | Remove fine-grained numeric values; only coarse on/off semantics supported. | Un-deprecate | [#419](https://github.com/OpenVoxProject/openvox/pull/419) | Was deprecated in favor of JRuby timers, but will be useful again as OpenVox moves away from the JVM. |
| [Legacy `Puppet::Network` HTTP APIs](https://github.com/OpenVoxProject/openvox/issues/341) | Remove `Puppet::Network::HttpPool`, `Puppet::Network::HTTP::Connection`, and `format_to_mime`; use `Puppet.runtime[:http]` / `Puppet::HTTP::Client`. | Deferred to OpenVox 10 | [#390](https://github.com/OpenVoxProject/openvox/pull/390) | Deprecation commit indicates there may still be some usage. High plugin ecosystem risk. |
| [`regsubst()` encoding argument](https://github.com/OpenVoxProject/openvox/issues/336) | Fifth encoding argument has been ignored since Ruby 1.9; remove from dispatch signature. | Accepted | [#391](https://github.com/OpenVoxProject/openvox/pull/391) | Functionally useless since 2007. |
| [`empty()` Numeric compatibility](https://github.com/OpenVoxProject/openvox/issues/346) | `empty(<Numeric>)` currently warns and returns `false`; remove Numeric dispatch and let it fail with a type error. Migration: use explicit checks. | Deferred to OpenVox 10 | [#392](https://github.com/OpenVoxProject/openvox/pull/392) | |
| [PAL script evaluation APIs](https://github.com/OpenVoxProject/openvox/issues/343) | Remove `evaluate_script_string` and `evaluate_script_manifest`; use `with_script_compiler` + `evaluate_string`/`evaluate_file`. | Accepted | [#393](https://github.com/OpenVoxProject/openvox/pull/393) | Both methods are trivial one-liner wrappers around `with_script_compiler`; migration path is mechanical. Deprecated since PAL's introduction. |
| [`Puppet::SSL::Certificate` class](https://github.com/OpenVoxProject/openvox/issues/344) | Remove compatibility class; use `Puppet::SSL::SSLProvider`. | Accepted | [#394](https://github.com/OpenVoxProject/openvox/pull/394) | |
| [`Puppet::Util` environment wrapper helpers](https://github.com/OpenVoxProject/openvox/issues/342) | Remove `get_env`, `get_environment`, `clear_environment`, `set_env`, `merge_environment`; use `ENV` directly or `withenv` for scoped overrides. | Deferred to OpenVox 10 | [#417](https://github.com/OpenVoxProject/openvox/pull/417) (warn); [#395](https://github.com/OpenVoxProject/openvox/pull/395) (removal, OpenVox 10) | |

### openfact

| Deprecation | Details | Resolution | PR | Notes |
| --- | --- | --- | --- | --- |
| [`ldapname` fact option and accessor](https://github.com/OpenVoxProject/openfact/issues/87) | Remove `attr_accessor :ldapname` from `Facter::Util::Fact`, the `:ldapname` option extraction, and collection-level forwarding. Already warns at runtime. Migration: use fact name and modern custom fact metadata. | Accepted | [#111](https://github.com/OpenVoxProject/openfact/pull/111) | |
| [`Facter::Core::Execution.exec`](https://github.com/OpenVoxProject/openfact/issues/88) | Remove deprecated `exec` method; callers should use `execute` directly (migration: `exec(cmd)` -> `execute(cmd, on_fail: nil)`). | Deferred to OpenVox 10 | [#121](https://github.com/OpenVoxProject/openfact/pull/121) (warn); [#113](https://github.com/OpenVoxProject/openfact/pull/113) (removal, OpenVox 10) | |
| [`Facter::Util::Resolution` `exec`/`which` exposure](https://github.com/OpenVoxProject/openfact/issues/89) | Remove deprecated compatibility re-exposure of `which` and `exec` on `Facter::Util::Resolution`; use `Facter::Core::Execution` directly. Coordinate with #88. | Deferred to OpenVox 10 | [#121](https://github.com/OpenVoxProject/openfact/pull/121) (warn); [#113](https://github.com/OpenVoxProject/openfact/pull/113) (removal, OpenVox 10) | Coordinate with #88. |
| [Legacy timeout aliases in `execute`](https://github.com/OpenVoxProject/openfact/issues/90) | `time_limit` and `limit` silently accepted as aliases for `timeout`. Proposed two-phase: add deprecation warning in OpenVox 9, remove aliases in a subsequent major. | Accepted (warn in 9, remove in 10) | [#114](https://github.com/OpenVoxProject/openfact/pull/114) | |
| [`Resolvable#limit` compatibility bridge](https://github.com/OpenVoxProject/openfact/issues/91) | `limit` is a historical alias for `timeout` on `LegacyFacter::Core::Resolvable`. Proposed two-phase: document/warn in OpenVox 9, remove or privatize in a subsequent major. | Accepted (warn in 9, remove in 10) | [#115](https://github.com/OpenVoxProject/openfact/pull/115) | |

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
| [JDK 8/9/10 support state](https://github.com/OpenVoxProject/openvox-server/issues/214) | Currently classified as `:deprecated` with runtime warning. Support already effectively removed — only JDK 17 and 21 work. Cleanup of stale deprecation code/messages. | | | nmburgan confirms support is already gone; a startup check refuses to run on unsupported JDKs. Mostly code cleanup. |
| JDK 25 support | JRuby 10 only supports Java 21 and 25; need to add and test JDK 25 support. | | | |
| Drop JDK 17 | JRuby 10 only supports Java 21 and 25; will need to drop JDK 17 support. | | | |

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
| JDK 25 support | openvox-server will require it; add support for openvoxdb as well. | | | |
| Drop JDK 17 | openvox-server will be dropping it; drop for openvoxdb as well. | | | |



---

## Open Questions

- **Agent release timing:** Ship agent as soon as it is ready, or hold as a release candidate until server/db are also ready?
- **Timelines:** TBD by the Release Manager

---

## Release Notes Candidates

- Report processors (and any code using `net/http` to POST data) must explicitly set a `Content-Type` header. Previously, `net/http` defaulted to `application/x-www-form-urlencoded`; it no longer does.
