The Cloud 2.0 Alpha marks the initial preview of the upcoming Cloud 2. The Alpha will be highly unstable, and should only be used for testing the system.

New alpha releases will be pushed frequently to get new features out quickly.

In theory the alpha will be open, but will be limited in resources, and we would like a notice before hand, so we are sure everyone who help us test it are aligned, please poke `jonas` on Slack before starting using the alpha release.

## Cloud GIT info

A significant change of Cloud 2 is our own hosted git server. It will be completely free to use.

Until the toolbox is ready, there are a couple of manual steps to get up and running with this, these will be outlined here.

## Releases

### 2.0-alpha.1 *(Coming soon)*

The first alpha will a quick look into what we are planning. It will only be possible to access the system through our public API.

Replica management will be close to feature complete, with features like:
- Code deploy
- Scaling
- Resize
- Configuration management

Database and redis will in the beginning only support create, and only be with MariaDB support.

For code deploy, we will at first only support deploying through our Git server. Information about how this works will be added later