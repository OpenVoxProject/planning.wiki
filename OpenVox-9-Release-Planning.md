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

> **Constraint:** openvox-server cannot be built without the agent — the server package has a metadata dependency on the agent, and the server loads the openvox gem at runtime.

---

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

#### Commands & CLI

- [ ] **[`puppet doc` command](https://github.com/OpenVoxProject/openvox/issues/330)** — Explicitly deprecated; remove `Puppet::Application::Doc` and related man/reference docs. Migration: use `puppet-strings`.
- [ ] **[Partial CLI argument matching](https://github.com/OpenVoxProject/openvox/issues/334)** — `trollop` silently accepts partial/hyphen-underscore-variant argument names; remove fallback and require exact argument names.
- [ ] **[`configprint` setting](https://github.com/OpenVoxProject/openvox/issues/337)** — Completely deprecated; remove `--configprint` in favor of `puppet config`.

#### Hiera & Data Binding

- [ ] **[Legacy parser `hiera*` functions](https://github.com/OpenVoxProject/openvox/issues/331)** — `hiera`, `hiera_array`, `hiera_hash`, `hiera_include` are already hard-failing stubs with stale "removed in 6.0.0" text; remove the files entirely. Migration: use `lookup()`.
- [ ] **[`Puppet::Indirector::Hiera` terminus](https://github.com/OpenVoxProject/openvox/issues/332)** — Deprecated in favor of `Puppet::DataBinding.indirection.terminus(:hiera)`; remove class.
- [ ] **[Data-binding settings](https://github.com/OpenVoxProject/openvox/issues/338)** — Remove `data_binding_terminus` and `environment_data_provider` settings; Hiera 5 is the supported path.

#### Serialization

- [ ] **[PSON fallback paths](https://github.com/OpenVoxProject/openvox/issues/333)** — Remove PSON serialization fallback from catalog indirector and the `allow_pson_serialization` setting. Gate on confirming the supported agent matrix no longer includes PSON-only agents. **High compatibility risk.**

#### File Resource

- [ ] **[`file { content => <checksum> }` filebucket retrieval](https://github.com/OpenVoxProject/openvox/issues/335)** — Implicit filebucket retrieval via checksum literals in `content`; remove the special-case branch. Migration: use static catalogs or explicit `source`.
- [ ] **[`source_permissions` parameter](https://github.com/OpenVoxProject/openvox/issues/340)** — Deprecated in favor of explicit `owner`, `group`, and `mode`; remove parameter from the `file` type.

#### Settings

- [ ] **[`pluginsync` setting](https://github.com/OpenVoxProject/openvox/issues/339)** — Deprecated; remove setting and document the final default behavior for plugin distribution.
- [ ] **[Fine-grained `filetimeout` control](https://github.com/OpenVoxProject/openvox/issues/345)** — Only coarse on/off semantics will be supported; remove fine-grained numeric values. Final supported value set to be decided (`0`/`15` or `0`/`unlimited`).

#### Network & HTTP

- [ ] **[Legacy `Puppet::Network` HTTP APIs](https://github.com/OpenVoxProject/openvox/issues/341)** — Remove `Puppet::Network::HttpPool`, `Puppet::Network::HTTP::Connection`, and `format_to_mime` in favor of `Puppet.runtime[:http]` / `Puppet::HTTP::Client`. **High plugin ecosystem risk.**

#### Functions & PAL

- [ ] **[`regsubst()` encoding argument](https://github.com/OpenVoxProject/openvox/issues/336)** — Fifth encoding argument has been ignored since Ruby 1.9; remove from dispatch signature.
- [ ] **[`empty()` Numeric compatibility](https://github.com/OpenVoxProject/openvox/issues/346)** — `empty(<Numeric>)` currently warns and returns `false`; remove Numeric dispatch and let it fail with a type error. Migration: use explicit checks (`value =~ Numeric`, etc.).
- [ ] **[PAL script evaluation APIs](https://github.com/OpenVoxProject/openvox/issues/343)** — Remove `evaluate_script_string` and `evaluate_script_manifest`; use `with_script_compiler` + `evaluate_string`/`evaluate_file`.

#### SSL & Utilities

- [ ] **[`Puppet::SSL::Certificate` class](https://github.com/OpenVoxProject/openvox/issues/344)** — Deprecated in favor of `Puppet::SSL::SSLProvider`; remove compatibility class. **Medium-high plugin risk.**
- [ ] **[`Puppet::Util` environment wrapper helpers](https://github.com/OpenVoxProject/openvox/issues/342)** — Remove `get_env`, `get_environment`, `clear_environment`, `set_env`, `merge_environment`; use `ENV` directly or `withenv` for scoped overrides.

---

## Open Questions

- **Agent release timing:** Ship agent as soon as it is ready, or hold as a release candidate until server/db are also ready?
- **Timelines:** TBD by the Release Manager

---

## Release Notes Candidates

- Report processors (and any code using `net/http` to POST data) must explicitly set a `Content-Type` header. Previously, `net/http` defaulted to `application/x-www-form-urlencoded`; it no longer does.
