A solid build pipeline is the strongest enabler to a solid and sustainable project. This page documents current status of that pipeline and of all the components it builds for each platform. See a problem you might be able to fix? Holler in the Slack to see if anyone's working on it and jump right in to help!

## OpenVox Agent

| Platform    | Version     | Arch    | Status | Blocker |
|-------------|:-----------:|---------|:------:|---------|
| Debian      |  10-12      |         |   ✅   |         |
| Ubuntu      | 18.04-24.04 |         |   ✅   |         |
| RHEL        |     7-10    |         |   ✅   |         |
| Fedora      |    36-41    |         |   ✅   |         |
| Fedora      |     42      |         |   ❌   | pxp-agent doesn't compile on f42. I think the fix is to remove `yaml-cpp` |
| SLES        |     15      |         |   ✅   |         |
| MacOS       |      *      |         |   ❌   | not sure how to validate signed installer packages |
| Windows     |      *      |         |   ❌   | does anyone know how to get the right certificate for signing Windows packages? |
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