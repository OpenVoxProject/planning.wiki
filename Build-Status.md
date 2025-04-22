A solid build pipeline is the strongest enabler to a solid and sustainable project. This page documents current status of that pipeline and of all the components it builds for each platform.


| Component | Platform         | Status | Blocker |
|-----------|------------------|:------:|---------|
| Agent     | Debian           |   ✅   |         |
| Agent     | Ubuntu           |   ✅   |         |
| Agent     | Debian           |   ✅   |         |
| Agent     | CentOS           |   ✅   |         |
| Agent     | RHEL             |   ✅   |         |
| Agent     | Fedora           |   ❌   | pxp-agent doesn't compile on f42. I think the fix is to remove `yaml-cpp` |
| Agent     | MacOS            |   ❌   | not sure how to validate signed installer packages |
| Agent     | Windows          |   ❌   | does anyone know how to get the right certificate for signing Windows packages? |
| Agent     | Windows          |   ❌   | does anyone know how to get the right certificate for signing Windows packages? |
| Agent     | amazon-2-aarch64 |   ✅   |         |
| Agent     | amazon-2-x86_64  |   ❌   | this should be just a matter of creating a build definition. See [checklist](). |

