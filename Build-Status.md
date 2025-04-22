A solid build pipeline is the strongest enabler to a solid and sustainable project. This page documents current status of that pipeline and of all the components it builds for each platform.

## OpenVox Agent

| Platform  | Version | Arch    | Status | Blocker |
|-----------|:-------:|---------|:------:|---------|
| Debian    |         |         |   ✅   |         |
| Ubuntu    |         |         |   ✅   |         |
| Debian    |         |         |   ✅   |         |
| CentOS    |         |         |   ✅   |         |
| RHEL      |         |         |   ✅   |         |
| Fedora    |    42   |         |   ❌   | pxp-agent doesn't compile on f42. I think the fix is to remove `yaml-cpp` |
| MacOS     |         |         |   ❌   | not sure how to validate signed installer packages |
| Windows   |         |         |   ❌   | does anyone know how to get the right certificate for signing Windows packages? |
| Windows   |         |         |   ❌   | does anyone know how to get the right certificate for signing Windows packages? |
| Amazon 2  |         | aarch64 |   ✅   |         |
| Amazon 2  |         | x86_64  |   ❌   | this should be just a matter of creating a build definition. See [checklist](). |

