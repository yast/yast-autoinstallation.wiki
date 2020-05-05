We have been asked to reduce the AutoYaST profile size. For a regular Tumbleweed system, it is about 2k lines long. The reason is that it includes too much information.

## Proposal

This is a proposal of what should be done with each section:

- **add-on:** only if there are add-ons
- **bootloader:** always
- **deploy_image:** never include (set by user)
- **firewall:** only if there are overridden zones. What about including only those zones?
- **general:** only `general/mode/confirm`. Not sure about the `signature-handling` elements.
- **groups:** non-system groups (on demand?)
- **host:** include the section when no localhost entries are detected (on demand?)
- **kdump:** only if enabled
- **keyboard:** if not default
- **language:** if not default
- **login_settings_:** if any of them is enabled
- **networking:**
  - if the network is configured by NetworkManager, we could save the list of interfaces (unless some udev rule is defined).
  - if there is no network configuration, we could omit the interfaces list
- **nis:** only if `ypbind` is installed.
- **ntp-client:** always
- **partitioning:** always
- **printer:** should we keep AY support? Try to check whether the file changed (there are `.default` files).
- **proxy:** only if enabled
- **report:** never (set by user)
- **security:** keep it by now
- **services-manager:** only changed services
- **software:** keep as it is (check the `instsource` element which is not documented)
- **ssh_import:** never (set by user)
- **timezone:** if not default
- **user_defaults:** always unless we have a way to detect the defaults

## Raw Notes

- **add-on:** List of add-ons and repositories. No initial value.
- **bootloader:** is it possible to find out the &ldquo;default&rdquo; values? Not sure. And as a side note, bear
    in mind that it `Export` will read the current configuration if it is not already there.
- **deploy_image:** we still need to find out whether it is still supported. Set by user.
- **firewall:** it contains a list of zones that includes interfaces, services, protocols, etc. The zones are defined by `firewalld` under `/usr/lib/firewalld/zones`. However, modified zones are stored at `/etc/firewalld/zones`. We could export non-empty zones OR zones that are mentioned at `/etc/firewalld/zones` (it could fail if the internal mechanism to keep that info changes). Moreover, take into account that we have separate *runtime* and *permanent* configurations.
- **general (most of them set by user):**
  - **mode:** general stuff like `confirm` or `second_stage`. It is a mess :-(
  - **proposals:** proposals to show in the confirmation page.
  - **ask-list:** list of questions (`ask` elements).
  - **signature-handling:** signature handling settings.
  - **storage:** storage settings (`btrfs_set_default_subvolume_name` and `start_multipath`). Can be inferred.
    - **cio-ignore:** set by the user.
- **groups and users:** it exports ALL users and groups. Not possible to find out the default. Maybe we could only export non-system users/groups. It is responsible for most of the lines in the profile.
- **host:** it includes `localhost` and it is not possible to find out the defaults (`netcfg` package). It will not get moved to `/usr/etc`. Maybe we could filter out &ldquo;localhost&rdquo; related names.
- **kdump:** if kdump is disabled, we should not export anything. If `/etc/sysconfig/kdump` gets moved in the future to `/usr/etc`, we could save a few lines.
- **keyboard and language:** makes sense if they differ from default value (en<sub>US</sub> and English).
- **login_settings:** password-less and auto-login.
- **networking:** what should we export when it is handled by NetworkManager? Maybe only host/DNS options.
  - **interfaces:** no default configuration
  - **dns:** `resolv_conf_policy`, `hostname` and `dhcp_hostname` are exported.
  - **dhcp_options:** DHCP options (client ID and hostname option)
  - **keep_install_network, setup_before_proposal, etc. (et al.):** should be set by the user
- **nis:** settings in `/etc/sysconfig/network/config`. Do not export unless `ypbind` is installed.
- **ntp-client:** I do not see the need of skipping this one. Maybe if `chrony` is not installed (?).
- **partitioning:** No default values. Export always.
- **printer:** It is a dump of the cups files (`client.conf` and `cupsd.conf`). Does it make sense?
- **proxy:** It should not be exported unless the proxy is enabled.
- **report:** It should not be exported when default values are set.
- **security:** There are many settings that are spread through several places. But some of them live in `/usr/etc`, so we could export only the overridden ones.
- **services-manager:** It exports the target and whole list of services (enabled and disabled). We might consider exporting those services which state has changed from the default.
- **software:** is the `instsource` element deprecated? The rest looks good, as it contains the patterns and additional packages.
- **ssh_import:** `import` and `copy_config` are set to `false` by default. We could 1) do not export anything or 2) export configuration when an ssh key is available.
- **timezone:** We could export it only when it is different from default values.
- **user_defaults:** Defaults are set in stored in `/etc/default/useradd`.