# OpenVox 10 Release Planning

> ## ⚠️ Tentative — nothing on this page is decided
>
> This page is a **landing zone for future planning**, not a commitment. OpenVox 9 is still in beta; the OpenVox 10 cycle has not opened, has **no Release Manager, no timeline, and no confirmed scope**. Everything below is a candidate list carried forward from OpenVox 9 planning or collected from community requests. Every item — including the "scheduled" deprecation removals — should be **re-confirmed by community discussion when the 10 cycle actually opens**. Decisions recorded on the [[OpenVox 9 Release Planning]] page reflect the 9 cycle only.
>
> Want something considered for OpenVox 10? File an issue in the relevant repo and add a link here.

## Release focus (expected, not decided)

OpenVox 9 was deliberately a platform-support catch-up release. The working assumption is that **new features return in 10.x**, alongside the deprecation removals that were deferred out of 9 after their warnings shipped.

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

### openfact

| Deprecation | Details | PR | Notes |
| --- | --- | --- | --- |
| [`Facter::Core::Execution.exec`](https://github.com/OpenVoxProject/openfact/issues/88) | Remove deprecated `exec` method; callers should use `execute` directly (migration: `exec(cmd)` -> `execute(cmd, on_fail: nil)`). | [#113](https://github.com/OpenVoxProject/openfact/pull/113) (draft) | Runtime warnings shipped in OpenVox 9 ([#121](https://github.com/OpenVoxProject/openfact/pull/121), merged 2026-07-13). |
| [`Facter::Util::Resolution` `exec`/`which` exposure](https://github.com/OpenVoxProject/openfact/issues/89) | Remove deprecated compatibility re-exposure of `which` and `exec` on `Facter::Util::Resolution`; use `Facter::Core::Execution` directly. | [#113](https://github.com/OpenVoxProject/openfact/pull/113) (draft) | Coordinate with #88 (same PR). Warnings shipped in OpenVox 9 ([#121](https://github.com/OpenVoxProject/openfact/pull/121)). |
| [Legacy timeout aliases in `execute`](https://github.com/OpenVoxProject/openfact/issues/90) | Remove `time_limit` and `limit` as silently-accepted aliases for `timeout`. | (removal PR not yet written) | Phase 1 (warn) shipped in OpenVox 9 ([#114](https://github.com/OpenVoxProject/openfact/pull/114), merged 2026-07-13). This is phase 2. |
| [`Resolvable#limit` compatibility bridge](https://github.com/OpenVoxProject/openfact/issues/91) | Remove or privatize `limit` as a historical alias for `timeout` on `LegacyFacter::Core::Resolvable`. | (removal PR not yet written) | Phase 1 (warn) is in OpenVox 9 planning ([#115](https://github.com/OpenVoxProject/openfact/pull/115)). This is phase 2. |

## Blocked — do not remove without new prerequisites

| Item | Why it's blocked |
| --- | --- |
| [`Puppet::SSL::Certificate` class](https://github.com/OpenVoxProject/openvox/issues/344) | Removed in the 9 cycle ([#394](https://github.com/OpenVoxProject/openvox/pull/394)) and **reverted within days** ([#531](https://github.com/OpenVoxProject/openvox/pull/531)): openvox-server uses this code path to populate `$trusted` without the Ruby `OpenSSL` library, and `require 'openssl'` does not work under FIPS. Removal stays blocked until the server has a FIPS-safe alternative (or a post-rewrite server no longer needs it). Related lesson: agent-side CI does not exercise the server's FIPS profile. |

## Feature candidates

OpenVox 9 deliberately deferred features; this is where they start queueing. **None of these are accepted — they are requests to evaluate.**

| Request | Summary |
| --- | --- |
| [openvox#554](https://github.com/OpenVoxProject/openvox/issues/554) — Avoid bundling CA certificates | RHEL users must override the CA certificates bundled with the agent on every upgrade to make TLS work (e.g. when installing Foreman). Investigate pointing the agent at the system-wide CA store instead; the bundling appears related to shipping OpenSSL for FIPS reasons. |

## Bigger conversations (no decisions made)

- **Server implementation language.** The recurring discussion about moving openvox-server/openvoxdb components from Clojure toward Ruby. All the Clojure-code deprecation cleanups **rejected for 9** (see the openvox-server and openvoxdb tables on [[OpenVox 9 Release Planning]]) are parked behind this conversation.
- **JRuby 10.1.** OpenVox 9 ships JRuby 10.0 (Ruby 3.4 semantics); JRuby 10.1 is expected to bring Ruby 4.0 semantics and is a candidate for a later 9.x or 10.x server update.
- **r10k maintenance debt.** r10k is unmaintained and pins `jwt` and `fast_gettext` (and friends) in puppet-runtime. A decision is needed: adopt, replace, or vendor around it.
- **openbolt gem refresh.** Deferred from 9: `rubyzip` 3.x (needs `winrm-fs` update or replacement), `ruby_smb` 3.x, `faraday-follow_redirects` 0.5 (needs `puppet_forge` update), `connection_pool` 3.x (behavior change). See the dependency inventory on [[OpenVox 9 Release Planning]].
- **Ruby support floor.** OpenVox 9 keeps the gem floor at Ruby 3.2 for 8.x-agent pluginsync compatibility. When 8.x agents leave support, 10 can raise the floor.
