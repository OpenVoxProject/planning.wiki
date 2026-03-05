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

- [ ] Merge [openvox#311](https://github.com/OpenVoxProject/openvox/pull/311) — required for tests to pass under Ruby 4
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

The following issues track individual deprecation removals. The Release Manager will decide which of these land in 9 vs. a later release.

### openvox

#### Commands & CLI

- [ ] **[`puppet doc` command](https://github.com/OpenVoxProject/openvox/issues/330)** — Explicitly deprecated; remove `Puppet::Application::Doc` and related man/reference docs. Migration: use `puppet-strings`.
- [ ] **[`puppet master` terminology in user-facing strings](https://github.com/OpenVoxProject/openvox/issues/347)** — Replace remaining `puppet master` references in CLI help text, face descriptions, indirector text, reference docs, API endpoint docs, man pages, and the localization template with `Puppet server` / `Puppet Server`. Runtime compatibility code (`:master` run mode, settings aliases, route compatibility) and acceptance test role identifiers are explicitly excluded.
- [ ] **[Partial CLI argument matching](https://github.com/OpenVoxProject/openvox/issues/334)** — `trollop` silently accepts partial/hyphen-underscore-variant argument names; remove fallback and require exact argument names.
- [ ] **[`configprint` setting](https://github.com/OpenVoxProject/openvox/issues/337)** — Completely deprecated; remove `--configprint` in favor of `puppet config`.

#### Hiera & Data Binding

- [ ] **[Legacy parser `hiera*` functions](https://github.com/OpenVoxProject/openvox/issues/331)** — `hiera`, `hiera_array`, `hiera_hash`, `hiera_include` are already hard-failing stubs with stale "removed in 6.0.0" text; remove the files entirely. Migration: use `lookup()`.
- [ ] **[`Puppet::Indirector::Hiera` terminus](https://github.com/OpenVoxProject/openvox/issues/332)** — Deprecated in favor of `Puppet::DataBinding.indirection.terminus(:hiera)`; remove class.
- [ ] **[Data-binding settings](https://github.com/OpenVoxProject/openvox/issues/338)** — Remove `data_binding_terminus` and `environment_data_provider` settings; Hiera 5 is the supported path.

#### Serialization

- [ ] **[PSON fallback paths](https://github.com/OpenVoxProject/openvox/issues/333)** — Remove PSON serialization fallback from catalog indirector and the `allow_pson_serialization` setting. Gate on confirming the supported agent matrix no longer includes PSON-only agents.

#### File Resource

- [ ] **[`file { content => <checksum> }` filebucket retrieval](https://github.com/OpenVoxProject/openvox/issues/335)** — Implicit filebucket retrieval via checksum literals in `content`; remove the special-case branch. Migration: use static catalogs or explicit `source`.
- [ ] **[`source_permissions` parameter](https://github.com/OpenVoxProject/openvox/issues/340)** — Deprecated in favor of explicit `owner`, `group`, and `mode`; remove parameter from the `file` type.

#### Settings

- [ ] **[`pluginsync` setting](https://github.com/OpenVoxProject/openvox/issues/339)** — Deprecated; remove setting and document the final default behavior for plugin distribution.
- [ ] **[Fine-grained `filetimeout` control](https://github.com/OpenVoxProject/openvox/issues/345)** — Only coarse on/off semantics will be supported; remove fine-grained numeric values. Final supported value set to be decided (`0`/`15` or `0`/`unlimited`).

#### Network & HTTP

- [ ] **[Legacy `Puppet::Network` HTTP APIs](https://github.com/OpenVoxProject/openvox/issues/341)** — Remove `Puppet::Network::HttpPool`, `Puppet::Network::HTTP::Connection`, and `format_to_mime` in favor of `Puppet.runtime[:http]` / `Puppet::HTTP::Client`.

#### Functions & PAL

- [ ] **[`regsubst()` encoding argument](https://github.com/OpenVoxProject/openvox/issues/336)** — Fifth encoding argument has been ignored since Ruby 1.9; remove from dispatch signature.
- [ ] **[`empty()` Numeric compatibility](https://github.com/OpenVoxProject/openvox/issues/346)** — `empty(<Numeric>)` currently warns and returns `false`; remove Numeric dispatch and let it fail with a type error. Migration: use explicit checks (`value =~ Numeric`, etc.).
- [ ] **[PAL script evaluation APIs](https://github.com/OpenVoxProject/openvox/issues/343)** — Remove `evaluate_script_string` and `evaluate_script_manifest`; use `with_script_compiler` + `evaluate_string`/`evaluate_file`.

#### SSL & Utilities

- [ ] **[`Puppet::SSL::Certificate` class](https://github.com/OpenVoxProject/openvox/issues/344)** — Deprecated in favor of `Puppet::SSL::SSLProvider`; remove compatibility class.
- [ ] **[`Puppet::Util` environment wrapper helpers](https://github.com/OpenVoxProject/openvox/issues/342)** — Remove `get_env`, `get_environment`, `clear_environment`, `set_env`, `merge_environment`; use `ENV` directly or `withenv` for scoped overrides.

### openfact

#### Fact API

- [ ] **[`ldapname` fact option and accessor](https://github.com/OpenVoxProject/openfact/issues/87)** — Remove `attr_accessor :ldapname` from `Facter::Util::Fact`, the `:ldapname` option extraction, and the collection-level forwarding to `extract_ldapname_option!`. Already warns at runtime. Migration: use fact name and modern custom fact metadata instead.

#### Command Execution

- [ ] **[`Facter::Core::Execution.exec`](https://github.com/OpenVoxProject/openfact/issues/88)** — Remove deprecated `exec` method; callers should use `execute` directly (migration: `exec(cmd)` → `execute(cmd, on_fail: nil)`).
- [ ] **[`Facter::Util::Resolution` class-level `exec`/`which` exposure](https://github.com/OpenVoxProject/openfact/issues/89)** — Remove deprecated compatibility re-exposure of `which` and `exec` on `Facter::Util::Resolution`; callers should use `Facter::Core::Execution` directly. Coordinate removal with issue #88.

#### Timeouts & Resolution

- [ ] **[Legacy timeout option aliases in `Facter::Core::Execution.execute`](https://github.com/OpenVoxProject/openfact/issues/90)** — `time_limit` and `limit` are silently accepted as aliases for `timeout`. Proposed two-phase removal: add explicit deprecation warning in OpenVox 9, remove aliases in a subsequent major release.
- [ ] **[`Resolvable#limit` compatibility bridge for `timeout`](https://github.com/OpenVoxProject/openfact/issues/91)** — `limit` exists as a historical compatibility alias for the `timeout` attribute on `LegacyFacter::Core::Resolvable`. Proposed two-phase removal: document/warn in OpenVox 9, remove or privatize in a subsequent major.

### openvox-server

#### Configuration

- [ ] **[`master.allow-header-cert-info` setting](https://github.com/OpenVoxProject/openvox-server/issues/207)** — Remove the deprecated `master.allow-header-cert-info` key; only `authorization.allow-header-cert-info` will be honored. Already warns at startup. Migration is a straightforward config key rename.
- [ ] **[`jruby-puppet.master-*` config aliases](https://github.com/OpenVoxProject/openvox-server/issues/211)** — Remove deprecated `master-conf-dir`, `master-code-dir`, `master-var-dir`, `master-run-dir`, and `master-log-dir` from the jruby-puppet schema; only the `server-*` equivalents will be accepted. Migration is a mechanical key rename. **Medium risk for deployments still using legacy `master-*` config keys.**

#### Authorization

- [ ] **[`puppet-admin` `client-whitelist` / `authorization-required` settings](https://github.com/OpenVoxProject/openvox-server/issues/208)** — Remove deprecated inline whitelist authorization from the `puppet-admin` section; authorization must be configured via `conf.d/auth.conf` rules. Already warns at startup.
- [ ] **[`certificate-authority.certificate-status` `client-whitelist` / `authorization-required` settings](https://github.com/OpenVoxProject/openvox-server/issues/209)** — Remove deprecated whitelist access-control settings from the CA certificate-status section; authorization must come from `conf.d/auth.conf` only. Already warns at startup.
- [ ] **[Client-whitelist authorization wrapper middleware](https://github.com/OpenVoxProject/openvox-server/issues/213)** — Remove `wrap-with-trapperkeeper-or-client-whitelist-authorization` compatibility shim in `ringutils`; all endpoints must use the authorization service path. Closely coupled to removal of the whitelist settings in issues #208 and #209. Proposed two-phase: warn in OpenVox 9, remove in next major.

#### Certificate Authority

- [ ] **[CA directory inside `ssldir` layout](https://github.com/OpenVoxProject/openvox-server/issues/210)** — Remove compatibility handling for the old `<ssldir>/ca` CA directory location; the migrated `/etc/puppetlabs/puppetserver/ca` layout will be required. Already warns at startup.

#### Routing

- [ ] **[Legacy routes service (`legacy-routes`)](https://github.com/OpenVoxProject/openvox-server/issues/212)** — Remove the legacy 3.x compatibility routing service and route rewrites. Proposed two-phase: add explicit startup warning in OpenVox 9, remove service in next major. Usage instrumentation recommended before final removal.

#### JVM / Platform

- [ ] **[JDK 8/9/10 support state](https://github.com/OpenVoxProject/openvox-server/issues/214)** — Currently classified as `:deprecated` with a runtime upgrade warning. Support for these versions has been defacto dropped, and only 17 and 21 are supported currently, but may need some additional cleanup in the code to remove old artifacts.
- [ ] **[JDK 25 support]** - JRuby 10 only supports Java 21 and 25, so we will need to add and test support for it.
- [ ] **[Drop JDK 17]** - JRuby 10 only supports Java 21 and 25, so we will have to drop Java 17 support from openvox-server.

### openvoxdb

#### Configuration

- [ ] **[Obsolete config key redirections](https://github.com/OpenVoxProject/openvoxdb/issues/203)** — Remove automatic silent redirection of obsolete config keys (`facts-blacklist` → `facts-blocklist`, `facts-blacklist-type` → `facts-blocklist-type`, `certificate-whitelist` → `certificate-allowlist`); reject obsolete keys with a clear startup error and migration message instead.
- [ ] **[Retired config options and blocks still accepted](https://github.com/OpenVoxProject/openvoxdb/issues/204)** — `warn-retirements` currently logs warnings and ignores retired `[database]` keys (`classname`, `subprotocol`), the `[repl]` block, and others, while hard-failing only on `[global] url-prefix`. Move all retired options/blocks to consistent hard rejection.

#### Command Processing

- [ ] **[Old command versions](https://github.com/OpenVoxProject/openvoxdb/issues/209)** — Deprecated command payload versions are still accepted by the runtime processor (with a warning) even though the HTTP submission API rejects them. Retire deprecated versions from the command processor, aligning processing support with submission policy. Per the versioning policy, deprecated API versions should retire on the next major boundary.

#### Database / JDBC

- [ ] **[`jdbc/call-with-array-converted-query-rows`](https://github.com/OpenVoxProject/openvoxdb/issues/210)** — Remove explicitly deprecated JDBC helper; callers should use `call-with-query-rows` with explicit value conversions. Replacement API already exists.

#### CLI

- [ ] **[Benchmark CLI legacy options (`--rand-perc`, `--threads` alias)](https://github.com/OpenVoxProject/openvoxdb/issues/211)** — Remove deprecated `--rand-perc` flag (already hard-errors with a migration message) and the `--threads` alias for `--senders`.

#### HTTP API

- [ ] **[HTTP `X-Deprecation` endpoint wrapper](https://github.com/OpenVoxProject/openvoxdb/issues/213)** — `deprecated-app` helper in `http.clj` injects `X-Deprecation` response headers but has no active in-repo call sites. Audit dynamic route composition for any live use; if truly unused, remove dead scaffolding. Note: Puppet termini still consume `x-deprecation` headers, so coordinate any header policy change with terminus behavior.

#### JVM / Platform

- [ ] **[JDK 8/9/10 support state](https://github.com/OpenVoxProject/openvoxdb/issues/212)** — Currently classified as `:deprecated` with a runtime upgrade warning. Support for these versions has been defacto dropped, and only 17 and 21 are supported currently, but may need some additional cleanup in the code to remove old artifacts. Mirrors the equivalent openvox-server decision (#214); align both.
- [ ] **[JDK 25 support]** - openvox-server will require it, so we should add support for openvoxdb as well.
- [ ] **[Drop JDK 17]** - openvox-server will be dropping it, so probably makes sense to drop it for openvoxdb as well.



---

## Open Questions

- **Agent release timing:** Ship agent as soon as it is ready, or hold as a release candidate until server/db are also ready?
- **Timelines:** TBD by the Release Manager

---

## Release Notes Candidates

- Report processors (and any code using `net/http` to POST data) must explicitly set a `Content-Type` header. Previously, `net/http` defaulted to `application/x-www-form-urlencoded`; it no longer does.
