# Changelog

## 0.1.0 (2026-12-25)


### Features

* cap community.general below 12.0.0, which requires ansible-core 2.17 while this collection supports 2.16 ([220ce8e](https://github.com/ohioit/ohioit.roles/commit/220ce8e7f7aeb00d713ec89c0281f08a7f63fde9))
* declare `requires_ansible: '>=2.16.0'`, so ansible-galaxy refuses an install that could not work ([220ce8e](https://github.com/ohioit/ohioit.roles/commit/220ce8e7f7aeb00d713ec89c0281f08a7f63fde9))
* declare the shipped dependencies (fedora.linux_system_roles 2.5.0, ansible.posix &gt;=2.2.2,&lt;3.0.0), so installing ohioit.roles brings everything its roles call ([220ce8e](https://github.com/ohioit/ohioit.roles/commit/220ce8e7f7aeb00d713ec89c0281f08a7f63fde9))
* **firewall:** declare supported platforms (RHEL 8, 9, 10), author, licence and tags ([220ce8e](https://github.com/ohioit/ohioit.roles/commit/220ce8e7f7aeb00d713ec89c0281f08a7f63fde9))
* **firewall:** document the role's variables in its README, generated from meta/argument_specs.yml ([220ce8e](https://github.com/ohioit/ohioit.roles/commit/220ce8e7f7aeb00d713ec89c0281f08a7f63fde9))
