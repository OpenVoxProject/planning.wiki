### OpenVox Agent

1. Ensure dependency bumps are merged into [puppet-runtime](https://github.com/openvoxproject/puppet-runtime), including running [Update Components](https://github.com/OpenVoxProject/puppet-runtime/actions/workflows/components_update.yml) to bump all the Ruby gems, and manually updating the [other components](https://github.com/OpenVoxProject/puppet-runtime/tree/main/configs/components) such a Ruby, Curl, and OpenSSL to new versions if needed.

2. Run [prepare](https://github.com/OpenVoxProject/puppet-runtime/actions/workflows/prepare_release.yml) -> [release](https://github.com/OpenVoxProject/puppet-runtime/actions/workflows/release.yml) -> [build](https://github.com/OpenVoxProject/puppet-runtime/actions/workflows/build.yml). Build `agent-runtime-main` (OpenVox 9) and/or `agent-runtime-8.x` (OpenVox 8).

3. Use the [promote action](https://github.com/OpenVoxProject/openvox/actions/workflows/promote.yml) to promote the version of puppet-runtime you just built into openvox. Ensure you select the correct target branch to promote into (`main` for OpenVox 9 and `8.x` for OpenVox 8).

4. If there is a new version of [OpenFact](https://github.com/OpenVoxProject/openfact/releases) since the last release, use the same promote action to promote that version to the target branch as well.

5. (Optional) Run the [Build openvox-agent](https://github.com/OpenVoxProject/openvox/actions/workflows/build.yml) action, giving it the branch name (`main` for OpenVox 9 or `8.x` for OpenVox 8). This will build unsigned test versions of the packages and uploads them to [the artifacts S3 bucket](https://artifacts.overlookinfratech.com/#openvox-agent/). You can find the version of the build by inspecting the "Upload output to S3" step in the build action for any of the platforms.

6. (Optional) Ask the community to beta test these packages and highlight any issues so they can be fixed before release. If there are fixes needed, repeat the steps above as appropriate.

7. Run the [Beaker Acceptance Pipeline for OpenVox](https://github.com/OpenVoxProject/acceptance-pipelines/actions/workflows/openvox_acceptance_pipeline.yml) with `Pre-release build` checked and the new version you are releasing + the latest release of the other components you aren't releasing. Ensure everything is green.

8. Run the [Prepare release](https://github.com/OpenVoxProject/openvox/actions/workflows/prepare_release.yml) action, inspect the CHANGELOG in the result PR, and merge the PR.

9. Run the [Release](https://github.com/OpenVoxProject/openvox/actions/workflows/release.yml) action. Previously, this would fail on the step where it tries to bump the version, because we don't do that for this repo. But the release would be cut anyway. I think this is now fixed since the last release where this failed, though. Note: you do not need to run the "Gem Release" action. This will run automatically when the release action tags the repo.

10. Edit the release notes and add a short summary of the changes, and include a list of CVEs fixed. You will likely need to look at the changes in puppet-runtime and look at the changelog of each component to find if they include CVEs in order to generate this list. If you're unsure how to find this information, ask for help in the #sig-security channel.

11. Run the [Build openvox-agent](https://github.com/OpenVoxProject/openvox/actions/workflows/build.yml) action. This builds all of the unsigned packages and uploads them to [the artifacts S3 bucket](https://artifacts.overlookinfratech.com/#openvox-agent/).

12. Follow the [Sign and Release](#sign-and-release) process below.

13. Make an announcement in the #announce channel about the release, including the list of CVEs fixed and a link to the release notes in the GitHub repo.

### OpenVox Server

1. Ensure all dependency bumps are merged in.
    * If any of the openvoxproject clojure sub-components need updating, you'll need to do the whole process of building those in the [right order](https://github.com/OpenVoxProject/openvox-server/blob/396eac0b41f2b887ec136325aaaa7459f450ca59/tasks/build.rake#L30-L48) to avoid leiningen being cranky about differing dependency versions. Note that there is currently a circular dependency between clj-http-client and trapperkeeper-webserver-jetty10 around dependencies that are only for tests, but lein will still be unhappy and you may need to merge the bump of one of them with tests being red.
    * For OpenVox Server 8, note that we must remain on logback 1.3.x, ring-core 1.14.x, and Bouncy Castle 1.x (all of the various jars for org.bouncycastle).

2. (Optional) Run the [Build openvox-server](https://github.com/OpenVoxProject/openvox-server/actions/workflows/build.yml) and [Build openvox-server - FIPS platforms](https://github.com/OpenVoxProject/openvox-server/actions/workflows/build_fips.yml) actions, giving it the branch name (`main` for OpenVox 9 or `8.x` for OpenVox 8). This will build unsigned test versions of the packages and uploads them to [the artifacts S3 bucket](https://artifacts.overlookinfratech.com/#openvox-server/). You can find the version of the build by inspecting the "Upload output to S3" step in the build action for any of the platforms.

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
    * For OpenVoxDB 8, note that we must remain on ring-core 1.14.x and Bouncy Castle 1.x (all of the various jars for org.bouncycastle).

2. (Optional) Run the [Build openvoxdb](https://github.com/OpenVoxProject/openvoxdb/actions/workflows/build.yml) and [Build openvoxdb - FIPS platforms](https://github.com/OpenVoxProject/openvoxdb/actions/workflows/build_fips.yml) actions, giving it the branch name (`main` for OpenVox 9 or `8.x` for OpenVox 8). This will build unsigned test versions of the packages and uploads them to [the artifacts S3 bucket](https://artifacts.overlookinfratech.com/#openvoxdb/). You can find the version of the build by inspecting the "Upload output to S3" step in the build action for any of the platforms.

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

3. Use the [promote action](https://github.com/OpenVoxProject/openbolt/actions/workflows/build.yml) to promote the version of puppet-runtime you just built into OpenBolt.

4. (Optional) Run the [Build openbolt](https://github.com/OpenVoxProject/openbolt/actions/workflows/build.yml) action, giving it the branch name (`main`). This will build unsigned test versions of the packages and uploads them to [the artifacts S3 bucket](https://artifacts.overlookinfratech.com/#openbolt/). You can find the version of the build by inspecting the "Upload output to S3" step in the build action for any of the platforms.

5. (Optional) Ask the community to beta test these packages and highlight any issues so they can be fixed before release. If there are fixes needed, repeat the steps above as appropriate.

6. Run the [Prepare release](https://github.com/OpenVoxProject/openbolt/actions/workflows/prepare_release.yml) action, inspect the CHANGELOG in the result PR, and merge the PR.

9. Run the [Release](https://github.com/OpenVoxProject/openbolt/actions/workflows/release.yml) action. Note: you do not need to run the "Gem Release" action. This will run automatically when the release action tags the repo.

10. Edit the release notes and add a short summary of the changes, and include a list of CVEs fixed. You will likely need to look at the changes in puppet-runtime and look at the changelog of each component to find if they include CVEs in order to generate this list. If you're unsure how to find this information, ask for help in the #sig-security channel.

11. Run the [Build openbolt](https://github.com/OpenVoxProject/openbolt/actions/workflows/build.yml) action. This builds all of the unsigned packages and uploads them to [the artifacts S3 bucket](https://artifacts.overlookinfratech.com/#openbolt/).

12. Follow the [Sign and Release](#sign-and-release) process below.

13. Make an announcement in the #announce channel about the release, including the list of CVEs fixed and a link to the release notes in the GitHub repo.

### Sign and Release

