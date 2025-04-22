A solid build pipeline is the strongest enabler to a solid and sustainable project. This page documents current status of that pipeline and of all the components it builds for each platform. See a problem you might be able to fix? Holler in the Slack to see if anyone's working on it and jump right in to help!

## OpenVox Agent

| Platform    | Version     | Arch    | Status | Blocker |
|-------------|:-----------:|---------|:------:|---------|
| Debian      |  10-12      |         |   ✅   |         |
| Ubuntu      | 18.04-24.04 |         |   ✅   |         |
| RHEL        |     7-10    |         |   ✅   |         |
| Fedora      |    36-41    |         |   ✅   |         |
| Fedora      |     42      |         |   ❌   | Validating [ripping out yaml-cpp](https://github.com/OpenVoxProject/puppet-runtime/commit/69541c02e975c4f22bcf75b89ee7990b520366f3) is okay, as this was failing the build, but is not needed. In progress. |
| SLES        |     15      |         |   ✅   |         |
| MacOS       |      *      |         |   ❌   | Nick working on signing and testing the signed package. Also working on validating [these changes](https://github.com/OpenVoxProject/pxp-agent-vanagon/pull/11) work. |
| Windows     |      *      |         |   ❌   | Evaluating providers of an EV signing cert. RC builds work. Also need to [fix a path](https://voxpupuli.slack.com/archives/C088QSEH1RA/p1742706959371729).  |
| Amazon 2    |      *      | aarch64 |   ✅   |         |
| Amazon 2    |      *      | x86_64  |   ❌   | this should be just a matter of creating a build definition. See [checklist](https://github.com/OpenVoxProject/planning/wiki/Adding-support-for-new-platforms). |
| Amazon 2023 |      *      |         |   ✅   |         |


## OpenVox Server

| Platform    | Version     | Arch    | Status | Blocker |
|-------------|:-----------:|---------|:------:|---------|
| Debian      |  10-12      |         |   ✅   |         |
| Ubuntu      | 18.04-24.04 |         |   ✅   |         |
| RHEL        |     7-10    |         |   ✅   |         |
| SLES        |     15      |         |   ✅   |         |
| Amazon 2    |      *      | aarch64 |   ✅   |         |
| Amazon 2    |      *      | x86_64  |   ❌   | this should be just a matter of creating a build definition. See [checklist](https://github.com/OpenVoxProject/planning/wiki/Adding-support-for-new-platforms). |
| Amazon 2023 |      *      |         |   ✅   |         |


## OpenVox DB

| Platform    | Version     | Arch    | Status | Blocker |
|-------------|:-----------:|---------|:------:|---------|
| Debian      |  10-12      |         |   ✅   |         |
| Ubuntu      | 18.04-24.04 |         |   ✅   |         |
| RHEL        |     7-10    |         |   ✅   |         |
| SLES        |     15      |         |   ✅   |         |
| Amazon 2    |      *      | aarch64 |   ✅   |         |
| Amazon 2    |      *      | x86_64  |   ❌   | this should be just a matter of creating a build definition. See [checklist](https://github.com/OpenVoxProject/planning/wiki/Adding-support-for-new-platforms). |
| Amazon 2023 |      *      |         |   ✅   |         |