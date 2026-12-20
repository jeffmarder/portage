# One environment on several Gentoo machines, with plain Portage, Git and chezmoi

See `README.md` for setting up a new machine.

There is no helper program. Every step is a file you edit or a stock command.

## 1. The idea

Four things decide what a machine is, and each gets one home in Git:

| What | Where it lives | How it travels |
|---|---|---|
| How things are built: USE flags, keywords, masks, make.conf | `/etc/portage`, which is itself a Git repository | `git pull` |
| Which programs are installed | one metapackage in the overlay; its USE flags are roles | `git pull`, then `emerge` |
| My own system settings under /etc | small packages in the overlay that install the files | the same |
| Files in my home directory | a chezmoi repository, `~/.local/share/chezmoi` | `chezmoi update` |

What differs between machines is kept small and explicit: two files per machine under
`/etc/portage/hosts/NAME/`, one of which says which roles the machine turns on.

You keep working the way you always have. Try a program with `emerge -1`, edit a file in
/etc/portage or in your home, and decide afterwards what to keep. Keeping something is a
line in a file and a commit.

Not covered, on purpose: files that other packages own, and state such as firewall rules,
saved networks, printers and backup profiles. Those are set on each machine with their
own tools. Enabled services are in between: the list travels as a systemd preset
(section 4), and each machine applies it once.

## 2. /etc/portage as a Git repository

`/etc/portage` is the repository, owned by root. There is one copy, so there is nothing to
sync by hand, and `git status` there shows what you changed since the last commit.

    /etc/portage/
      .gitignore  README.md  environment-package-pattern.md
      make.conf/
        00-common.conf                         tracked: everything every machine shares
        50-host.conf -> ../host/make.conf      tracked link
      package.use/
        cups, pipewire, ...                    tracked, common
        00-host -> ../host/package.use         tracked link
      package.accept_keywords/  package.mask/  package.unmask/
      env/  package.env  repos.conf/  binrepos.conf/
      hosts/
        fw13-gentoo/   make.conf  package.use  tracked: every machine's files are here
        NAME/          make.conf  package.use
      host -> hosts/fw13-gentoo                NOT tracked: the one per-machine link

How the per-machine part works:

- `make.conf` may be a directory; Portage reads its files in name order (make.conf(5)).
  So the host file is read after the common one.
- `host` is a link each machine makes once, to its own directory under `hosts/`. The two
  links that go through it are the same on every machine, so they are tracked.
- A link's target is read from the directory the link is in. `package.use/00-host` points
  to `../host/package.use`, which is `/etc/portage/host/package.use`, whatever directory
  you were in when you made it.
- Portage follows links, skips `.git` and names starting with a dot, and ignores top-level
  names it does not know (`hosts`, `host`, the two documents).

**What goes in the host files.** As little as possible:

| File | Holds |
|---|---|
| `hosts/NAME/make.conf` | `MAKEOPTS`; anything else in make.conf that depends on the hardware |
| `hosts/NAME/package.use` | `CPU_FLAGS_X86`, `VIDEO_CARDS`, and the machine's roles (section 3) |

Everything else is common. A file in `package.use/` is named for its package, or for its
purpose when one purpose needs several packages (`boot`, `vaapi`). A keyword, USE line,
mask or patch for a package that is not installed does nothing, so settings for laptop-only
packages can sit in the common files on a desktop.

Overlays travel this way too. `repos.conf/` is tracked, so GURU and the Brave overlay are
defined on every machine, and `emerge --sync` clones any that are missing. The matching
mask and unmask files (everything in the overlay masked, chosen packages unmasked) are
tracked beside them.

**What is not tracked** (the `.gitignore`):

    # Portage's keyring for binary packages: private keys, made on each machine.
    /gnupg/
    # Set with eselect profile on each machine.
    /make.profile
    # Written by packages when they are installed.
    /savedconfig/
    # The one per-machine link.
    /host
    # Installed by app-portage/eix.
    /postsync.d/50-eix-postsync
    # Pending config updates and editor leftovers.
    ._cfg*
    *~
    *.swp

`gnupg/` is the only one that matters for safety. Always look at `git status` before the
first commit on a machine.

**Working with a root-owned repository:**

    git config --global --add safe.directory /etc/portage    # once per user
    cd /etc/portage && git diff                              # what did I change?
    sudo git commit -am "pipewire: v4l"
    sudo --preserve-env=SSH_AUTH_SOCK git push               # root uses your SSH agent
    sudo --preserve-env=SSH_AUTH_SOCK git pull

Git refuses to work in a repository another user owns. The `safe.directory` line tells it,
for your user, that this one is trusted, so `status`, `diff` and `log` work without sudo.
Anything that writes still needs sudo.

Portage appends autounmask suggestions to the last file in each directory,
subject to config protection. Keep `zz-autounmask` last in both `package.use/`
and `package.accept_keywords/`. Review pending config updates and move permanent
rules into named files before committing.

GURU packages carry only testing keywords, so `package.accept_keywords/guru` accepts
the whole overlay (`*/*::guru ~amd64`). `package.unmask/guru` alone decides which GURU
packages can be installed.

Keep patches for local software in the overlay package. Use Portage's `patches/`
for local changes to packages maintained elsewhere.

## 3. Programs: one metapackage, roles as USE flags

The overlay (`/var/db/repos/local`, its own Git repository, owned by you) holds one
package that installs nothing and depends on everything you want:

    # app-meta/environment/environment-20261219.ebuild
    EAPI=8

    DESCRIPTION="My environment: the programs each of my machines gets, by role"
    HOMEPAGE="https://wiki.gentoo.org/wiki/Custom_repository"
    S="${WORKDIR}"

    LICENSE="metapackage"
    SLOT="0"
    KEYWORDS="~amd64"
    IUSE="desktop productivity media dev virt laptop framework gaming"

    RDEPEND="
        app-admin/sudo
        app-editors/neovim
        desktop? (
            kde-plasma/plasma-meta
            www-client/firefox-bin
        )
        dev? (
            app-containers/podman
        )
    "

The roles as they stand:

| Role | What it brings |
|---|---|
| (none) | system tools, shell, neovim, git, chezmoi, networking, Btrfs, the kernel |
| `desktop` | Btrfs Assistant, Rewind, Plasma, KDE apps, browsers, fonts, printing, VPN clients, Flatpak |
| `productivity` | LibreOffice, Obsidian, Calibre, Libation |
| `media` | GIMP, Inkscape, Kdenlive |
| `dev` | podman, distrobox, Helix, VSCodium and Zed with desktop, direnv, just, language tools, gh, lazygit |
| `virt` | libvirt and virtiofsd, plus virt-manager with desktop |
| `laptop` | power-profiles-daemon, fprintd, sof-firmware |
| `framework` | framework_tool, fw-fanctrl, framework-charge-limit |
| `gaming` | game-device-udev-rules |

- Lines outside a block are for every machine. A `flag? ( ... )` block is a role.
- A machine says which roles it has in its host file:

      # /etc/portage/hosts/NAME/package.use
      app-meta/*::local desktop productivity dev

  `app-meta/*::local` covers the metapackage and the settings packages of section 4. Flags a
  package does not have are ignored.
- The world file (`/var/lib/portage/world`) holds one line, `app-meta/environment`. That
  is the list of explicitly selected packages. An extra entry there keeps a program
  installed even if you remove it from the metapackage. The profile's system set
  also contributes to the dependency graph.
- Something for one machine only is a role that only that machine turns on.
- The overlay needs `app-meta` in `profiles/categories`, and Portage needs to accept its
  `~amd64` packages: one line, `*/*::local ~amd64`, in `package.accept_keywords/`.

The metapackage lists the kernel twice: `>=sys-kernel/gentoo-kernel-bin-6.19` for the
current one and `=sys-kernel/gentoo-kernel-bin-6.18*` for a fallback. Each version of
that package has its own slot, so both stay installed, and `--depclean` keeps the newest
match of each line. The lower bound sits just above the fallback series, so one kernel
can never satisfy both lines: without it, a machine that does not accept the `~amd64`
kernel gets 6.18 for both and no warning. Change the two lines together when switching
the fallback series. No package set is selected; `/var/lib/portage/world_sets` stays
empty.

**The version is the date of the last change.** After editing the list, rename the file
to today's date:

    git mv app-meta/environment/environment-*.ebuild app-meta/environment/environment-$(date +%Y%m%d).ebuild

The new version makes the world update re-merge the metapackage on every machine, so
its installed dependency record (what `equery depends` and `qdepends` read) always
matches the list, and `qlist -Iv app-meta/environment` shows which list a machine has.
A second change on the same day is a revision: `-r1`.

A forgotten bump is not a broken update. Portage reads an installed package's
dependencies from the overlay's ebuild, not from its record of the install
(`--dynamic-deps`, on by default; see emerge(1)). Checked with pretend runs on Portage
3.0.83: a line added at the same version is offered by `emerge -uDN @world`, and a line
removed is offered by `emerge --depclean`. Only the installed record stays old until the
next bump.

The same rule holds for every package in the overlay: bump the version or revision when
it changes.

## 4. Settings: a file under /etc as a package

This is an example. For a setting of your own
that every machine (or every machine with a role) should have:

    # app-meta/etc-sshd/etc-sshd-20261209.ebuild
    EAPI=8

    DESCRIPTION="My sshd settings"
    HOMEPAGE="https://wiki.gentoo.org/wiki/Custom_repository"
    S="${WORKDIR}"

    LICENSE="public-domain"
    SLOT="0"
    KEYWORDS="~amd64"
    IUSE="laptop"

    src_install() {
        insinto /etc/ssh/sshd_config.d
        doins "${FILESDIR}"/50-me.conf
        use laptop && doins "${FILESDIR}"/60-laptop.conf
    }

The files go in `app-meta/etc-sshd/files/`. Add `app-meta/etc-sshd` to the metapackage's
`RDEPEND` and it follows the roles like any program.

What Portage then does:

| Case | Result |
|---|---|
| You change the file in the overlay | bump the package revision to ship it on the next update |
| You edited the file by hand on one machine | yours is kept; the new one waits for `dispatch-conf` |
| You remove the file from the package | it is removed from every machine |
| You drop the package from the metapackage | `--depclean` removes it and its files |

Rules:

- **Only files nothing else installs:** drop-in directories (`*.d/`) and files a program
  reads in /etc to override its defaults. `qfile /etc/some/file` names the owner, if any.
- **Not files another package owns** (`/etc/login.defs`, say). Edit those by hand on each
  machine; Portage protects the edit across updates.
- **Not secrets, not state.**
- Make one only when you catch yourself making the same /etc change on a second machine.

**The one that exists: `app-meta/presets`.** It installs
`/usr/lib/systemd/system-preset/80-environment.preset`, put together from one file per
role in the package's `files/`: the services a machine with those roles enables. A preset
is only systemd's default for `systemctl preset`; installing it enables nothing. On a new
machine, one command applies it:

    sudo systemctl preset-all --preset-mode=enable-only

`enable-only` matters: Gentoo's `99-default.preset` is `disable *`, so a plain
`preset-all` turns off everything that is not listed. Afterwards the machine's own
`systemctl enable` and `disable` stand until `preset` is run again. Checked with
`systemctl --root` on a scratch copy of fw13-gentoo's unit files: with all roles the
command enables exactly the system units that machine has enabled.

Two limits. User units have no `disable *` default in Gentoo, so there is no user preset;
the desktop role's sound services are enabled with one `systemctl --global enable` line
(see `README.md`). And the file lists `disable` lines for systemd-networkd, because
systemd's own preset would enable it next to NetworkManager.

## 5. Home directory: chezmoi

Portage installs for the whole system as root, so it has no business writing into one
user's home. Dotfiles also change far more often than /etc, and many programs rewrite
their own. chezmoi is built for exactly that, so home files are its job, in a third
repository: `~/.local/share/chezmoi`, an ordinary Git repository you own.

| To | Do |
|---|---|
| Start managing a file | `chezmoi add ~/.config/foo/config.toml` |
| Save a change you made to a managed file | edit it in place, then `chezmoi re-add` |
| See what would change in home | `chezmoi diff` |
| Bring this machine up to date | `chezmoi update` (a pull, then an apply) |
| List what is managed | `chezmoi managed` |
| First time on a new machine | `chezmoi init --apply URL-OF-DOTFILES` |

chezmoi does not commit or push. `add` and `re-add` only change files in the repository;
commit them yourself (`cd ~/.local/share/chezmoi`). It remembers what it last wrote, so
`apply` and `update` stop and ask before overwriting a file that changed on this machine:
show the diff, overwrite, or skip. To keep the local version, `chezmoi re-add`.

**What to add, and how:**

- **One file, not its directory,** whenever the directory also holds logs, sockets,
  sessions or tokens: `~/.config/herdr/config.toml`, `~/.ssh/config`. Never `~/.ssh`.
- **Not files that mix settings with machine state.** In Plasma that is `kwinrc` (desktop
  and screen IDs), `dolphinrc` and `spectaclerc` (timestamps, last paths), `kdeglobals`,
  `kglobalshortcutsrc`, the panel file, `mimeapps.list`. For those, set single keys:

      kwriteconfig6 --file kwinrc --group Desktops --key Number 4

  A script of such lines can live in the repository as `run_onchange_plasma.sh`; chezmoi
  runs it on `apply` whenever its contents change. Not set up yet.
- **Not settings that differ on every machine anyway,** such as Vorta's backup profiles.
- **Something that comes from elsewhere** is an external, not a copy. oh-my-zsh is cloned
  from its own repository by `.chezmoiexternal.toml`:

      [".oh-my-zsh"]
          type = "git-repo"
          url = "https://github.com/ohmyzsh/ohmyzsh.git"
          refreshPeriod = "168h"

  Files named `.chezmoi*` live only in the repository and are read from there; they are
  committed, not added.

**Roles.** A dotfile for a program that is not installed does nothing, so most need no
condition. Where a line would fail without its program, guard it in the file itself:

    (( $+commands[direnv] )) && eval "$(direnv hook zsh)"

**Several users.** Each user has their own chezmoi configuration and repository in their
own home. Programs come from the one system-wide metapackage; dotfiles are per person.

## 6. Flatpaks

Flatpak is outside Portage, so the metapackage cannot list them. Pick one way of
installing each program and use it on every machine: the autostart entry, the command
name and the place the settings live all differ between a Flatpak and a package. Prefer
a package (Gentoo, GURU or the overlay) where one exists, since it follows roles.

For the rest, the list can be a script in the chezmoi repository, run whenever it changes:

    # ~/.local/share/chezmoi/run_onchange_flatpaks.sh
    #!/bin/sh
    command -v flatpak >/dev/null || exit 0
    flatpak install -y --noninteractive flathub \
        io.missioncenter.MissionCenter \
        it.mijorus.gearlever

It only adds: removing a line uninstalls nothing. Not set up yet; the Flatpaks on
fw13-gentoo were installed by hand.

## 7. Day to day

| To | Do |
|---|---|
| Try a program | `sudo emerge -1 foo` |
| Keep it | add `category/foo` to the metapackage, bump its version, commit |
| Not keep it | nothing: the next `--depclean` removes it |
| Remove a program everywhere | delete its line, bump, commit; machines drop it at their next update |
| Change a USE flag, keyword or mask | edit /etc/portage as always, then `sudo git commit` |
| Give a machine a role, or take one away | edit the `app-meta/*::local` line in its host file, commit, update; services need a step of their own, see "Changing a machine's roles" in `README.md` |
| Keep a dotfile | `chezmoi add` it, or `chezmoi re-add` after a change; commit |
| Publish | push the three repositories |
| Bring a machine up to date | the update, in `README.md` |

**Why `-1`.** `emerge -1` (`--oneshot`) installs without writing to the world file. Portage
still works out keywords, unmasks and USE changes as usual, and those land in /etc/portage
where `git diff` shows them. If you keep the program, its line in the metapackage and
those settings are committed and travel together. A plain `emerge foo` writes to the world
file instead: the program then survives `--depclean` on that machine only and never
reaches the others. If the world file shows more than one line, `sudo emerge --deselect PKG`
and add the line to the metapackage if you want it. (To make this the default, set
`EMERGE_DEFAULT_OPTS="--oneshot"` in the common make.conf; not tried here.)

**The update** is the same on every machine: pull the two repositories, sync, update
world, depclean, then `chezmoi update` and `flatpak update`. The commands are in
`README.md`, under "Bringing a machine up to date".

Read the `--depclean` list before saying yes. It is also your reminder: a program you tried
with `-1` and never added shows up there. Its summary should say `Packages in world: 1`.

**What have I not saved?** Four commands, no tool:

    cat /var/lib/portage/world                        # more than one line: programs not decided about
    git -C /etc/portage status --short                # Portage settings not committed
    git -C /var/db/repos/local status --short         # overlay changes not committed
    git -C ~/.local/share/chezmoi status --short      # dotfiles not committed

## 8. Another machine

The steps are in `README.md`. In short: install Git, move the installed `/etc/portage`
aside and clone this repository in its place, create `hosts/NAME/` and the `host` link
before the first `emerge`, sync, clone the overlay, `emerge app-meta/environment`, then
`chezmoi init --apply`. Not run yet.

The roles are in place before the first `emerge` because /etc/portage was cloned, so one
run is enough.

## 9. Public or private

A public repository can be cloned on a new machine before it has any credentials. What
publishing shows:

- `/etc/portage` and the overlay: your hardware, your software list and, in the commit
  history, your name and email. Scanned 2026-12-09: no tokens, passwords, private
  addresses or home paths. Never put a `sync-uri` with a token, or a private binhost
  address, in a public repository.
- The chezmoi repository: whatever is in the files you add. `.gitconfig` holds your email
  and `.ssh/config` your host names. Tokens live in files such as `~/.config/gh/hosts.yml`
  and `.npmrc`; do not add those. Look at `git diff --staged` before every commit.

Git history is permanent. A secret that was pushed is leaked even if a later commit
removes it. The commit email is set per repository (`git config user.email`) and should be
decided before the first push.

## 10. Still to test

Run the setup in `README.md` on a fresh machine and try adding and removing roles.
Record any step that was wrong, unclear or repetitive before deciding on a helper.
