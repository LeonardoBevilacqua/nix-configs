# Bluesun

Desktop used for development and entertainment.

## Notes

### Firewall

NixOS allow to temporary open port without modifying the configuration by using the `nixos-firewall-tool`.

- We can open a port with the command:
```bash
sudo nixos-firewall-tool open tcp 3000 # or
sudo nixos-firewall-tool open udp 3000
```
- We can see the rules added with the command:
```bash
sudo nixos-firewall-tool show
```
- We can reset the changed and revert the firewall to the state defined in the configuration with the command:
```bash
sudo nixos-firewall-tool reset
```

## TODO

- [ ] Refactor sway specialisation:
    - [x] Move to own file;
    - [x] Fix bleeding packages (heroic).
- [x] Add plymouth.
- [x] Fix `leodev` user losing password.
- [x] Fix warnings:
    - `evaluation warning: leodev profile: The option 'qt.platformTheme' has been renamed to 'qt.platformTheme.name'.`
    - `evaluation warning: leodev profile: The value 'gnome' for option 'qt.platformTheme' is deprecated. Use 'adwaita' instead.`
- [x] Update DNS server.
- [x] Based on (Nixmap - NixOS users)[https://vimjoyer.com/nixmap/#nixos-users], add the `description` for each user to have a better display name.
- [x] `nixos-26.11` is available, update to it.
    - Expected changes:
        - nvidia driver version 620.73.04.
        - cosmic desktop:
        ```bash
        cosmic-applets-1.2.0 -> cosmic-applets-1.11.0
        cosmic-applibrary-1.2.0 -> cosmic-app-library-1.11.0
        cosmic-bg-1.2.0 -> cosmic-bg-1.11.0
        cosmic-comp-1.2.0 -> cosmic-comp-1.11.0
        cosmic-edit-1.2.0 -> cosmic-edit-1.11.0
        cosmic-files-1.2.0 -> cosmic-files-1.11.0
        cosmic-greeter-1.2.0 -> cosmic-greeter-1.11.0
        cosmic-icons-1.2.0 -> cosmic-icons-1.11.0
        cosmic-idle-1.2.0 -> cosmic-idle-1.11.0
        cosmic-initial-setup-1.2.0 -> cosmic-initial-setup-1.11.0
        cosmic-launcher-1.2.0 -> cosmic-launcher-1.11.0
        cosmic-notifications-1.2.0 -> cosmic-notifications-1.11.0
        cosmic-osd-1.2.0 -> cosmic-osd-1.11.0
        cosmic-panel-1.2.0 -> cosmic-panel-1.11.0
        cosmic-player-1.2.0 -> cosmic-player-1.11.0
        cosmic-randr-1.2.0 -> cosmic-randr-1.11.0
        cosmic-reader-0-unstable-2026-06-06 -> cosmic-reader-0-unstable-2026-10-20
        cosmic-screenshot-1.2.0 -> cosmic-screenshot-1.11.0
        cosmic-session-1.2.0 -> cosmic-session-1.11.0
        cosmic-settings-1.2.0 -> cosmic-settings-1.11.0
        cosmic-settings-daemon-1.2.0 -> cosmic-settings-daemon-1.11.0
        cosmic-wallpapers-1.2.0 -> cosmic-wallpapers-1.11.0
        cosmic-workspaces-epoch-1.2.0 -> cosmic-workspaces-epoch-1.11.0
        xdg-desktop-portal-cosmic-1.2.0 -> xdg-desktop-portal-cosmic-1.11.0

        # new
        cosmic-monitor-1.11.0
        cosmic-osk-1.11.0
        cosmic-sound-theme-1.11.0
        cosmic-viewer-1.11.0
        ```
- [ ] Fix warnings and home manager version.

## History

- 2026-08-24:
    - the nvidia legacy driver 580.142 and Linux kernel 7.2.7 had the conflict, `error: implicit declaration of function 'strncpy'`, see [build failure: linuxkernel.packages.linux_7_2.nvidia_x11](https://github.com/nixos/nixpkgs/issues/554125). To resolve this i had to manually set the `hardware.nvidia.package` using the `config.boot.kernelpackages.nvidiapackages.mkdriver`:
    ```nix
    hardware.nvidia.package = config.boot.kernelpackages.nvidiapackages.mkdriver {
        version = "595.91.07";
        sha256_64bit = "sha256-yipijdjlb6grze4eec+3vn11nzbxsa9a+yabiwleyxm=";
        sha256_aarch64 = "sha256-fqkn7onfxttexyu2mqxorrk362epxq3bz88hhkyqzwq=";
        opensha256 = "sha256-ob8epd+qn/wywxspifpxeoazljqb6i1syrov3a8l71k=";
        settingssha256 = "sha256-qzt8cw1luuzgp9duje3hn/0ngiayqhurj+bqpsxlj5w=";
        persistencedsha256 = "sha256-3jqbanmkwxvcxv9q8ahkas6vzm/jjlsuilc2t7et0u0=";
    };
    ```
    - this was fixed with [\[backport release-26.05\] linuxpackages.nvidiapackages.legacy_580: 580.173.02 -> 580.178.04](https://github.com/nixos/nixpkgs/pull/563993) but I'll keep the current `mkdriver` version for now since has no conflict with the system and is newer than the current one from nixos-26.05, `595.91.03 > 595.71.05`.
- 2026-10-06:
    - the `specialisation.sway.config` was migrated from the `default.nix` to `sway-configuration.nix`. This change requires the creating of new flakes part module and pass the module in the `specialArgs` from `configuration.nix`:
    ```nix
        specialArgs = {
            inherit inputs;
            swayDesktopModule = config.flake.modules.nixos.sway-desktop;
        };
    ```
- 2026-11-29:
    - Removed the custom package for `hardware.nvidia`
- 2026-12-05:
    - Replacing `podman` with `docker` due to issues with compatibility. If I decided to used as rootless:
    ```nix
    virtualisation.docker = {
      enable = false; # Do NOT enable the system-wide rootful daemon
      rootless = {
        enable = true;
        setSocketVariable = true; # Automatically sets DOCKER_HOST for your user session
      };
    };
    ```
    ```bash
    systemctl --user start docker
    sudo loginctl enable-linger leodev
    ```

