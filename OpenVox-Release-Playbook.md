**check the [Vanagon](https://github.com/OpenVoxProject/planning/wiki/OpenVox-Release-Playbook#how-does-vanagon-work) section first if you aren't familiar with our build environment**

### OpenVox Agent

The flowchart looks like this. Some parts of it are already automated. Read the full section first before starting a release.

```mermaid
flowchart LR
    A(openfact) -->|Promote openfact gem| B(puppet-runtime)
    B -->|Update SBOM data| G(openvox-sbom-data)
    A(openfact) -->|Promote openfact gem| C(openvox)
    B --> C
    C --> |Promote openvox gem| D(puppet-runtime)
    C -->|Update SBOM data| G(openvox-sbom-data)
    D -->|Update SBOM data| G(openvox-sbom-data)
    C --> |Run acceptance tests| E(acceptance-pipelines)
    E --> |Release packages to mirror| F(openvox-release-infra)
```

Latest major release is always built from the code in the main branch. For older releases, matching branches exist (e.g. `8.x` and `7.x`).
No matter which version you want to release, always execute the GitHub workflows from the main branch. If required, they have an input parameter for the source code branch.

0. Check if OpenFact [needs a new release](https://github.com/OpenVoxProject/openfact#making-a-release)

1. Ensure dependency bumps are merged into [puppet-runtime](https://github.com/openvoxproject/puppet-runtime), including running [Update Components](https://github.com/OpenVoxProject/puppet-runtime/actions/workflows/components_update.yml) to bump all the Ruby gems, and manually updating the [other components](https://github.com/OpenVoxProject/puppet-runtime/tree/main/configs/components) such a Ruby, Curl, and OpenSSL to new versions if needed.

2. Run [prepare](https://github.com/OpenVoxProject/puppet-runtime/actions/workflows/prepare_release.yml) -> merge the PR -> [release](https://github.com/OpenVoxProject/puppet-runtime/actions/workflows/release.yml). This will automatically build the three vanagon projects and promote them into the openvox and openbolt repos.

3. Check the openvox repo for the promote PR and merge it.

4. If there is a new version of [OpenFact](https://github.com/OpenVoxProject/openfact/releases) since the last release, use the same promote action to promote that version to the target branch as well.

5. (Optional) Run the [Build openvox-agent](https://github.com/OpenVoxProject/openvox/actions/workflows/build.yml) action, giving it the branch name (`main` for OpenVox 9 or `8.x` for OpenVox 8). This will build unsigned test versions of the packages and uploads them to [the artifacts S3 bucket](https://s3.osuosl.org/openvox-artifacts/index.html#openvox-agent/). You can find the version of the build by inspecting the "Upload output to S3" step in the build action for any of the platforms.

6. (Optional) Ask the community to beta test these packages and highlight any issues so they can be fixed before release. If there are fixes needed, repeat the steps above as appropriate.

7. Run the [Beaker Acceptance Pipeline for OpenVox](https://github.com/OpenVoxProject/acceptance-pipelines/actions/workflows/openvox_acceptance_pipeline.yml) with `Pre-release build` checked and the new version you are releasing + the latest release of the other components you aren't releasing. Ensure everything is green.

8. Run the [Prepare release](https://github.com/OpenVoxProject/openvox/actions/workflows/prepare_release.yml) action, inspect the CHANGELOG in the result PR, and merge the PR.

9. Run the [Release](https://github.com/OpenVoxProject/openvox/actions/workflows/release.yml) action. Previously, this would fail on the step where it tries to bump the version, because we don't do that for this repo. But the release would be cut anyway. I think this is now fixed since the last release where this failed, though. Note: you do not need to run the "Gem Release" action. This will run automatically when the release action tags the repo. The release workflow also automatically builds all packages and uploads them to S3.

10. The build creates a PR in [openvox-sbom-tools](https://github.com/OpenVoxProject/openvox-sbom-tools/pulls). Review and merge it.

11. Edit the release notes and add a short summary of the changes, and include a list of open and fixed CVEs. You can use the `vox:sbom:cves` and `vox:sbom:cves_fixed` rake tasks from [openvox-sbom-tools](https://github.com/OpenVoxProject/openvox-sbom-tools#openvox-sbom-tools) to get the information. If you're unsure how to find this information, ask for help in the [#sig-security](https://voxpupuli.org/connect/) or [#sig-release](https://voxpupuli.org/connect/) channel. (this needs to be automated)

12. Follow the [Sign and Release](#sign-and-release) process below.

13. Make an announcement in the [#announce](https://voxpupuli.org/connect/) channel about the release, including the list of CVEs fixed and a link to the release notes in the GitHub repo.

14. Copy the anouncement into a blog post at [voxpupuli.github.io](https://github.com/voxpupuli/voxpupuli.github.io/tree/master/_posts). (needs to be automated based on github releases)

15. Bump the version in [OpenVoxDB 9.x](https://github.com/openvoxproject/openvoxdb/blob/main/resources/ext/ezbake.conf#L4-L35) or [8.x](https://github.com/openvoxproject/openvoxdb/blob/8.x/resources/ext/ezbake.conf#L4-L37) & [openvox-server 9.x](https://github.com/openvoxproject/openvox-server/blob/main/resources/ext/ezbake.conf#L10-L40) or [8.x](https://github.com/openvoxproject/openvox-server/blob/8.x/resources/ext/ezbake.conf#L10-L40) (these steps need to be automated)

16. Promote the openvox release to [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/rubygem-openvox.rb) (this is used as a component for openbolt-runtime-main) (this step needs to be automated)

### OpenVox Server

1. Ensure all dependency bumps are merged in.
    * If any of the openvoxproject clojure sub-components need updating, you'll need to do the whole process of building those in the [right order](https://github.com/OpenVoxProject/openvox-server/blob/396eac0b41f2b887ec136325aaaa7459f450ca59/tasks/build.rake#L30-L48) to avoid leiningen being cranky about differing dependency versions. Note that there is currently a circular dependency between clj-http-client and trapperkeeper-webserver-jetty10 around dependencies that are only for tests, but lein will still be unhappy and you may need to merge the bump of one of them with tests being red.
    * For OpenVox Server 8, note that we must remain on Bouncy Castle 1.x (all of the various jars for org.bouncycastle).

2. (Optional) Run the [Build openvox-server](https://github.com/OpenVoxProject/openvox-server/actions/workflows/build.yml) and [Build openvox-server - FIPS platforms](https://github.com/OpenVoxProject/openvox-server/actions/workflows/build_fips.yml) actions, giving it the branch name (`main` for OpenVox 9 or `8.x` for OpenVox 8). This will build unsigned test versions of the packages and uploads them to [the artifacts S3 bucket](https://s3.osuosl.org/openvox-artifacts/index.html#openvox-server/). You can find the version of the build by inspecting the "Upload output to S3" step in the build action for any of the platforms.

6. (Optional) Ask the community to beta test these packages and highlight any issues so they can be fixed before release. If there are fixes needed, repeat the steps above as appropriate.

7. Run the [Beaker Acceptance Pipeline for OpenVox](https://github.com/OpenVoxProject/acceptance-pipelines/actions/workflows/openvox_acceptance_pipeline.yml) with `Pre-release build` checked and the new version you are releasing + the latest release of the other components you aren't releasing. Ensure everything is green.

8. Manually run `bundle exec rake changelog` and merge in the updates. We'll change this in the future to be part of automation. Do *not* change any version strings. The `lein release` process later will bump them accordingly, and the changelog action will automatically strip the `-SNAPSHOT` off of the current unreleased version string.

9. Run [Release and publish package to clojars](https://github.com/OpenVoxProject/openvox-server/actions/workflows/release.yaml) -> [Build openvox-server](https://github.com/OpenVoxProject/openvox-server/actions/workflows/build.yml) and [Build openvox-server - FIPS platforms](https://github.com/OpenVoxProject/openvox-server/actions/workflows/build_fips.yml).

10. Edit the release notes and add a short summary of the changes, and include a list of CVEs fixed. You will likely need to look at the changes in puppet-runtime and look at the changelog of each component to find if they include CVEs in order to generate this list. If you're unsure how to find this information, ask for help in the #sig-security channel.

11. Follow the [Sign and Release](#sign-and-release) process below.

12. Make an announcement in the #announce channel about the release, including the list of CVEs fixed and a link to the release notes in the GitHub repo.

### OpenVoxDB

1. Ensure all dependency bumps are merged in.
    * If any of the openvoxproject clojure sub-components need updating, you'll need to do the whole process of building those in the [right order](https://github.com/OpenVoxProject/openvoxdb/blob/da8b14f22374d623caa90aa6286bbe47e12d5340/rakelib/build.rake#L49-L60) to avoid leiningen being cranky about differing dependency versions.
    * For OpenVoxDB 8, note that we must remain on Bouncy Castle 1.x (all of the various jars for org.bouncycastle).

2. (Optional) Run the [Build openvoxdb](https://github.com/OpenVoxProject/openvoxdb/actions/workflows/build.yml) and [Build openvoxdb - FIPS platforms](https://github.com/OpenVoxProject/openvoxdb/actions/workflows/build_fips.yml) actions, giving it the branch name (`main` for OpenVox 9 or `8.x` for OpenVox 8). This will build unsigned test versions of the packages and uploads them to [the artifacts S3 bucket](https://s3.osuosl.org/openvox-artifacts/index.html#openvoxdb/). You can find the version of the build by inspecting the "Upload output to S3" step in the build action for any of the platforms.

6. (Optional) Ask the community to beta test these packages and highlight any issues so they can be fixed before release. If there are fixes needed, repeat the steps above as appropriate.

7. Run the [Beaker Acceptance Pipeline for OpenVox](https://github.com/OpenVoxProject/acceptance-pipelines/actions/workflows/openvox_acceptance_pipeline.yml) with `Pre-release build` checked and the new version you are releasing + the latest release of the other components you aren't releasing. Ensure everything is green.

8. Manually run `bundle exec rake changelog` and merge in the updates. We'll change this in the future to be part of automation. Do *not* change any version strings. The `lein release` process later will bump them accordingly, and the changelog action will automatically strip the `-SNAPSHOT` off of the current unreleased version string.

9. Run [Release and publish package to clojars](https://github.com/OpenVoxProject/openvoxdb/actions/workflows/release.yml) -> [Build openvoxdb](https://github.com/OpenVoxProject/openvoxdb/actions/workflows/build.yml) and [Build openvoxdb - FIPS platforms](https://github.com/OpenVoxProject/openvoxdb/actions/workflows/build_fips.yml).

10. Edit the release notes and add a short summary of the changes, and include a list of CVEs fixed. You will likely need to look at the changes in puppet-runtime and look at the changelog of each component to find if they include CVEs in order to generate this list. If you're unsure how to find this information, ask for help in the #sig-security channel.

11. Follow the [Sign and Release](#sign-and-release) process below.

12. Make an announcement in the #announce channel about the release, including the list of CVEs fixed and a link to the release notes in the GitHub repo.

### OpenBolt

1. Ensure dependency bumps are merged into [puppet-runtime](https://github.com/openvoxproject/puppet-runtime), including running [Update Components](https://github.com/OpenVoxProject/puppet-runtime/actions/workflows/components_update.yml) to bump all the Ruby gems, and manually updating the [other components](https://github.com/OpenVoxProject/puppet-runtime/tree/main/configs/components) such a Ruby, Curl, and OpenSSL to new versions if needed.

2. Run [prepare](https://github.com/OpenVoxProject/puppet-runtime/actions/workflows/prepare_release.yml) -> [release](https://github.com/OpenVoxProject/puppet-runtime/actions/workflows/release.yml) -> [build](https://github.com/OpenVoxProject/puppet-runtime/actions/workflows/build.yml). Build `openbolt-runtime`

3. Use the [promote action](https://github.com/OpenVoxProject/openbolt/actions/workflows/promote.yml) to promote the version of puppet-runtime you just built into OpenBolt.

4. (Optional) Run the [Build openbolt](https://github.com/OpenVoxProject/openbolt/actions/workflows/build.yml) action, giving it the branch name (`main`). This will build unsigned test versions of the packages and uploads them to [the artifacts S3 bucket](https://s3.osuosl.org/openvox-artifacts/index.html#openbolt/). You can find the version of the build by inspecting the "Upload output to S3" step in the build action for any of the platforms.

5. (Optional) Ask the community to beta test these packages and highlight any issues so they can be fixed before release. If there are fixes needed, repeat the steps above as appropriate.

6. Run the [Prepare release](https://github.com/OpenVoxProject/openbolt/actions/workflows/prepare_release.yml) action, inspect the CHANGELOG in the result PR, and merge the PR.

9. Run the [Release](https://github.com/OpenVoxProject/openbolt/actions/workflows/release.yml) action. Note: you do not need to run the "Gem Release" action. This will run automatically when the release action tags the repo.

10. Edit the release notes and add a short summary of the changes, and include a list of CVEs fixed. You will likely need to look at the changes in puppet-runtime and look at the changelog of each component to find if they include CVEs in order to generate this list. If you're unsure how to find this information, ask for help in the #sig-security channel.

11. Run the [Build openbolt](https://github.com/OpenVoxProject/openbolt/actions/workflows/build.yml) action. This builds all of the unsigned packages and uploads them to [the artifacts S3 bucket](https://s3.osuosl.org/openvox-artifacts/index.html#openbolt/).

12. Follow the [Sign and Release](#sign-and-release) process below.

13. Make an announcement in the #announce channel about the release, including the list of CVEs fixed and a link to the release notes in the GitHub repo.

### Sign and Release

Note: This repo has limited permissions on who can run things for security purposes. If you are not on the release team, ask a team member in #sig-release to do this process.

1. Run the [Reset Test Repos](https://github.com/OpenVoxProject/openvox-release-infra/actions/workflows/reset-test.yml) action to make the [test repos](https://s3.osuosl.org/openvox-artifacts/index.html#repo_test/) match the current state of production repos.

2. Run the [Release](https://github.com/OpenVoxProject/openvox-release-infra/actions/workflows/release.yml) action, leaving `Deploy to production` _**unchecked**_. This process will sign the packages and deploy them to the test repo, then verify that package managers can see the new packages.

**A note on versions**: Sometimes we publish alpha/beta/rc packages. The git tags are always in the schema of `X.Z.Y-(alpha|beta|rc\d)`. The package names are `X.Z.Y~(alpha|beta|rc\d)`. (so dash vs tilde). The input for the release workflow expects a package name, so use the version number with `~`. You can also check https://s3.osuosl.org/openvox-artifacts/index.html#openvox-agent/ to figure out the correct names.

3. (Optional) The above process is fairly self-checking, but it is a good idea to do a manual check on a few platforms that the packages install cleanly. The `openvox*-release` release packages in the test repos (e.g. [openvox8-release-ubuntu24.04.deb](https://s3.osuosl.org/openvox-artifacts/repo_test/apt/openvox8-release-ubuntu24.04.deb)) are created to point to this test repo rather than the production repo to facilitate manual testing.

4. Run the [Release](https://github.com/OpenVoxProject/openvox-release-infra/actions/workflows/release.yml) action, this time checking `Deploy to production`. This process will sign the packages and deploy them to the production repo, then verify that package managers can see the new packages.

5. If there is a bug in the released version, release a new version. But if there is a problem with the deployment to the repos themselves and the repos are broken, follow the instructions in the [README](https://github.com/OpenVoxProject/openvox-release-infra/blob/main/README.md) to perform a [rollback](https://github.com/OpenVoxProject/openvox-release-infra/actions/workflows/rollback.yml), or in the very worst cases if packages and big parts of the repo are gone, a [restore](https://github.com/OpenVoxProject/openvox-release-infra/actions/workflows/restore.yml).

6. Either wait for the voxpupuli.org mirrors to sync (they do every hour), or trigger a sync. If you have SSH access to the mirror, you can run the `~/reposync` script to do this on demand. Be aware there is no locking mechanism, so if the cron jobs kick in at the same time, you might see errors, but it seems to be harmless when it happens.

7. If `openvox-agent` or `openbolt` was released, update the version numbers and checksums in [OpenVoxProject/homebrew-openvox](https://github.com/OpenVoxProject/homebrew-openvox/tree/main/Casks)

### How does Vanagon work

[Vanagon](https://github.com/OpenVoxProject/vanagon) is a build tool, originally written by Puppet/Perforce. It's designed to provide a unified DSL for compiling projects for various platforms. It provides various output formats. We always build a project in the target environment. That means if we want to build for Debian 13 amd64, we do this in a suitable Container or VM. We currently utilize GitHub x86 & ARM runners. On the Linux runners we spawn containers. For Windows/MacOS builds, we use their GitHub runner counterparts. We have a few Vanagon projects.

Each project consists of one to multiple components. For example one component of agent-runtime-main is [OpenSSL 3.5](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/components/openssl-3.5.rb). The project defines all components and their built order. A project can have different built formats.

| Project | Purpose | Output format | GitHub Repository |
| ------- | ------- | ------------- | ----------------- |
| [agent-runtime-main](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/projects/agent-runtime-main.rb) | expensive compiles for OpenVox Agent main Branch (currently 9.x) | .tar.gz | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/) |
| [agent-runtime-8.x](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/projects/agent-runtime-8.x.rb) | expensive compiles for OpenVox Agent 8.x Branch | .tar.gz | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/) |
| [openbolt-runtime](https://github.com/OpenVoxProject/puppet-runtime/blob/main/configs/projects/openbolt-runtime.rb) | expensive compiles for OpenBolt main Branch (currently 9.x) | .tar.gz | [puppet-runtime](https://github.com/OpenVoxProject/puppet-runtime/) |
| [openvox-agent](https://github.com/OpenVoxProject/openvox/blob/main/packaging/configs/projects/openvox-agent.rb) | Build packages | rpm/deb/msi/dmg | [openvox](https://github.com/OpenVoxProject/openvox/) |
| [openbolt](https://github.com/OpenVoxProject/openbolt/blob/main/packaging/configs/projects/openbolt.rb) | Build packages | rpm/deb/msi/dmg | [openbolt](https://github.com/OpenVoxProject/openbolt/) |

Vanagon also has [a good readme](https://github.com/OpenVoxProject/vanagon#the-vanagon-project) and [follow-up docs](https://github.com/OpenVoxProject/vanagon/tree/main/docs).

#### Why does the puppet-runtime repo exist?

It compiles all the expensive components, like curl, OpenSSL, Ruby (and some related gems). Some components are used by multiple projects, so it made sense to not maintain them in the openbolt and openvox repos twice, but centralize it in a third repository. Also those dependencies aren't released as often as we release openvox, so we can build the projects in puppet-runtime less often and save CI resources.

#### What about openvox-server & openvoxdb

They use ezbake, a different build tool. But we want to move them to vanagon as well:
* https://github.com/OpenVoxProject/openvox-server/pull/643