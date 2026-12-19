# /etc/portage

My Portage configuration, shared by all my Gentoo machines. This directory is the Git
repository; it is cloned straight into `/etc/portage` and owned by root.

It works together with my overlay (`/var/db/repos/local`), which holds
`app-meta/environment`: one metapackage that lists every program I install, with roles as
USE flags.

## Layout

    make.conf/
      00-common.conf                       everything every machine shares
      50-host.conf -> ../host/make.conf    link, the same on every machine
    package.use/
      00-host -> ../host/package.use       link, the same on every machine
      mesa, pipewire, ...                  common
    hosts/
      NAME/make.conf                       MAKEOPTS
      NAME/package.use                     CPU_FLAGS_X86, VIDEO_CARDS, the machine's roles
    host -> hosts/NAME                     not tracked: each machine makes this link once

Not tracked (see `.gitignore`): `gnupg/`, `make.profile`, `savedconfig/`, `host`.

## Working in it

    git config --global --add safe.directory /etc/portage    # once per user: status, diff, log without sudo
    git -C /etc/portage diff
    sudo git -C /etc/portage commit -am "pipewire: v4l"
    sudo --preserve-env=SSH_AUTH_SOCK git -C /etc/portage push
    sudo --preserve-env=SSH_AUTH_SOCK git -C /etc/portage pull

## Setting up a new machine

After a base install (stage3, kernel and bootloader as usual). `NAME` is the new machine's
host name. This procedure has not been run yet; correct it here when it is.

### 1. Get Git

A stage3 has no Git, and it is needed for the clone and for syncing. `cpuid2cpuflags`
is for step 3.

    sudo emerge-webrsync
    sudo emerge -1 dev-vcs/git app-portage/cpuid2cpuflags

### 2. Swap in this repository

Git will not clone into a directory that has files in it, so move the installed one aside.

    sudo mv /etc/portage /etc/portage.stage3
    sudo git clone URL-OF-PORTAGE-REPO /etc/portage
    sudo cp -a /etc/portage.stage3/gnupg /etc/portage.stage3/make.profile /etc/portage/

With an SSH URL, root needs your agent: `sudo --preserve-env=SSH_AUTH_SOCK git clone ...`.

### 3. Create the host files

Do this before running any `emerge`: until these exist, the two tracked links point at
nothing.

    cd /etc/portage
    sudo mkdir hosts/NAME
    echo "MAKEOPTS=\"-j$(nproc) -l$(($(nproc) + 1))\"" | sudo tee hosts/NAME/make.conf
    cpuid2cpuflags                 | sudo tee    hosts/NAME/package.use   # the */* CPU_FLAGS_X86 line
    echo 'app-meta/*::local desktop dev'  | sudo tee -a hosts/NAME/package.use   # this machine's roles
    sudo ln -s hosts/NAME host

Add the graphics line to `hosts/NAME/package.use` by hand now, so the first big `emerge`
does not build drivers for every common GPU and then rebuild:

    */* VIDEO_CARDS: -* ...       # this machine's graphics drivers

Use the desktop role for graphical development editors and virt-manager alongside
the dev and virt roles respectively. The roles a machine can have are the `IUSE` flags of `app-meta/environment` in the overlay.

### 4. Switch the package tree to Git and sync

`repos.conf/gentoo.conf` syncs the Gentoo tree with Git, but `emerge-webrsync` in step 1
left a copy that is not a Git repository. Remove it so the sync can clone.

    sudo rm -rf /var/db/repos/gentoo
    sudo emerge --sync
    sudo eselect profile set default/linux/amd64/23.0/desktop/plasma/systemd

The same sync clones GURU and the Brave overlay, from `repos.conf/eselect-repo.conf`.

### 5. The overlay, then the programs

    sudo install -d -o $USER -g $USER /var/db/repos/local
    git clone URL-OF-OVERLAY /var/db/repos/local

The metapackage lists programs from GURU and the Brave overlay (the `::guru` and
`::another-brave-overlay` lines in `package.unmask/`), so the sync in step 4 must have
cloned both before the `emerge` below.

    sudo emerge --ask app-meta/environment          # no -1: this one belongs in world
    sudo emerge -avuDN @world
    sudo emerge --ask --depclean

`cat /var/lib/portage/world` should then show one line, `app-meta/environment`.

`/var/lib/portage/world_sets` should be empty or absent. The metapackage asks for two
kernels: the current `gentoo-kernel-bin` and a 6.18 fallback.

Then enable this machine's services. `app-meta/presets` installed the list for its roles;
this enables what is listed and disables nothing:

    sudo systemctl preset-all --preset-mode=enable-only
    sudo systemctl --global enable pipewire.socket pipewire-pulse.socket wireplumber.service   # desktop role

### 6. Save the new host

    cd /etc/portage
    sudo git add hosts/NAME
    sudo git commit -m "Add host NAME"
    sudo --preserve-env=SSH_AUTH_SOCK git push

Then, as your own user, the dotfiles: `chezmoi init --apply URL-OF-DOTFILES`.

### What the common files assume

Two things here are common to all machines but fit fw13-gentoo. A machine that differs
needs them moved into `hosts/fw13-gentoo/`.

- `binrepos.conf/gentoo.conf` prefers x86-64-v3 binary packages. A CPU without AVX2
  (roughly before 2013) cannot run them.
- `package.use/boot` assumes systemd-boot and a LUKS root unlocked in the initramfs.

## Bringing a machine up to date

    cd /etc/portage && sudo --preserve-env=SSH_AUTH_SOCK git pull
    git -C /var/db/repos/local pull
    sudo emerge --sync
    sudo emerge -avuDN @world
    sudo emerge --ask --depclean
    chezmoi update
    flatpak update

The world update re-merges `app-meta/environment` whenever its version, the date of
its last change, is newer than the installed one. `qlist -Iv app-meta/environment`
shows which version a machine has.

The update never enables or disables a service. If the preset list gained a unit, this
shows it (units the presets want enabled that are disabled here); enable the ones you
want:

    systemctl list-unit-files --no-legend | awk '$2=="disabled" && $3=="enabled" {print $1}'
    sudo systemctl enable --now UNIT ...

## Changing a machine's roles

Packages follow the role by themselves; services do not. The four cases:

| Case | Packages | Services |
|---|---|---|
| New machine | `emerge app-meta/environment`, world update | `systemctl preset-all --preset-mode=enable-only`, once (step 5) |
| Routine update | world update, depclean | nothing, unless the list above shows a unit |
| Adding a role | world update | enable the role's units |
| Removing a role | world update, depclean | disable the role's units first |

Only `desktop`, `virt`, `laptop` and `framework` have services; the other roles need the
package steps only.

**Adding a role.** Add the flag to the `app-meta/*::local` line in `hosts/NAME/package.use`,
commit, and run the update. The world update installs the role's programs and rebuilds
`app-meta/presets` with the role's services in its list. Then:

    systemctl list-unit-files --no-legend | awk '$2=="disabled" && $3=="enabled" {print $1}'
    sudo systemctl enable --now UNIT ...

For `desktop`, also the sound services for user sessions:

    sudo systemctl --global enable pipewire.socket pipewire-pulse.socket wireplumber.service

Do not run `preset-all` again for this: it would also re-enable any listed service this
machine has turned off on purpose.

**Removing a role.** Disable its services while their unit files are still installed, then
remove the flag:

    grep '^enable' /var/db/repos/local/app-meta/presets/files/ROLE.preset
    sudo systemctl disable --now UNIT ...

Then remove the flag from the host file, commit, and run the update; `--depclean` removes
the role's programs. For `desktop`, the same `--global` line with `disable`. A service
that was not disabled first keeps running until the next boot and leaves its link under
`/etc/systemd/system`; `systemctl disable UNIT` still removes the link afterwards, with a
complaint that the unit does not exist.
