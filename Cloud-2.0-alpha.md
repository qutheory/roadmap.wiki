The Cloud 2.0 Alpha marks the initial preview of the upcoming Cloud 2. The Alpha will be highly unstable, and should only be used for testing the system.

New alpha releases will be pushed frequently to get new features out quickly.

In theory the alpha will be open, but will be limited in resources, and we would like a notice before hand, so we are sure everyone who help us test it are aligned, please poke `jonas` on Slack before starting using the alpha release.

**Important information:** during the alpha, all databases (including free) will get it's own server. This will change when we hit beta, by then free and hobby will be on shared servers.

## Cloud GIT info

A significant change of Cloud 2 is our own hosted git server. It will be completely free to use.

Until the toolbox is ready, there are a couple of manual steps to get up and running with this, these will be outlined here.

## Releases

### 2.0-alpha.1 *(April 15, 2018)*

The first alpha will a quick look into what we are planning. It will only be possible to access the system through our public API.

The following features will be available:

- [x] Replica
  - [x] Code deploy
  - [x] Scale
  - [x] Resize
  - [x] Configuration management
  - [x] Hooks intercepted into the container
- [x] Database
  - [x] MariaDB
    - [x] Create server
- [x] Cache
  - [x] Redis
    - [x] Create server

**NB:** For code deploy, we will at first only support deploying through our Git server. Information about how this works will be added later

### 2.0-alpha.2 *(Planned)*

Alpha.2 is not fully planned yet, but features will include

- [x] Replica
  - [x] Support for custom Dockerfile
- [x] Organization support for our Git server
- [x] Database
  - [x] IP Whitelist
  - [x] PostgreSQL
    - [x] Create server
  - [x] MySQL
    - [x] Create server
- [x] Redis
  - [x] IP Whitelist