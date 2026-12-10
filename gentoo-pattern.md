# One environment on several Gentoo machines, with plain Portage and Git

Written 2026-12-09. This is the whole pattern in one place: what it is, how each piece
works, how to use it day to day, how to add a machine, and (last) how to convert
fw13-gentoo to it. It replaces `portage-in-git.md` and
`second-roles-and-config-packages.md` in this folder.

There is no helper program. Every step is a file you edit or a stock command.

## 1. The idea

Three things decide what a Gentoo machine is, and each gets one home in Git:

| What | Where it lives | How it travels |
|---|---|---|
| How things are built: USE flags, keywords, masks, make.conf | `/etc/portage`, which is itself a Git repository | `git pull` |
| Which programs are installed | one metapackage in your overlay; its USE flags are roles | `git pull`, then `emerge` |
| Your own system settings under /etc | small packages in your overlay that install the files | the same |

What differs between machines is kept small and explicit: three files per machine under
`/etc/portage/hosts/NAME/`, and which roles the machine turns on.

You keep working the way you always have. Try a program with `emerge -1`, edit a file in
/etc/portage, and decide afterwards what to keep. Keeping something is a line in a file
and a commit.

Not covered, on purpose: files in your home directory (use chezmoi), files that other
packages own, and state such as enabled services, firewall rules, saved networks and
printers. Those are set on each machine with their own tools.

## 2. /etc/portage as a Git repository

`/etc/portage` is the repository, owned by root. There is one copy, so there is nothing to
sync by hand, and `git status` there shows what you changed since the last commit.

    /etc/portage/
      .gitignore
      make.conf/
        00-common.conf                         tracked: everything every machine shares
        50-host.conf -> ../host/make.conf      tracked link
      package.use/
        mesa, pipewire, ...                    tracked, common
        00-host -> ../host/package.use         tracked link
      package.accept_keywords/  package.mask/  package.unmask/
      env/  package.env  patches/  repos.conf/  binrepos.conf/  sets/
      hosts/
        fw13-gentoo/   make.conf  package.use  tracked: every machine's files are here
        NAME/          make.conf  package.use
      host -> hosts/fw13-gentoo                NOT tracked: the one per-machine link

How the per-machine part works:

- `make.conf` may be a directory; Portage reads its files in name order (make.conf(5)).
  So the host file is read after the common one.
- `host` is a link each machine makes once, to its own directory under `hosts/`. The two
  links that go through it are the same on every machine, so they are tracked.
- Portage follows links, skips `.git` and names starting with a dot, and ignores top-level
  names it does not know (`hosts`, `host`).

**What goes in the host files.** As little as possible:

| File | Holds |
|---|---|
| `hosts/NAME/make.conf` | `MAKEOPTS`; anything else in make.conf that depends on the hardware |
| `hosts/NAME/package.use` | `CPU_FLAGS_X86`, `VIDEO_CARDS`, and the machine's roles (section 3) |

Everything else is common. A keyword, USE line, mask or patch for a package that is not
installed does nothing, so settings for laptop-only packages can sit in the common files
on a desktop.

**What is not tracked** (the `.gitignore`):

    # Portage's keyring for binary packages: private keys, made on each machine.
    /gnupg/
    # Set with eselect profile on each machine.
    /make.profile
    # Written by packages when they are installed.
    /savedconfig/
    # The one per-machine link.
    /host
    # Pending config updates and editor leftovers.
    ._cfg*
    *~
    *.swp

`gnupg/` is the only one that matters for safety. Always look at `git status` before the
first commit on a machine.

**Working with a root-owned repository:**

    git config --global --add safe.directory /etc/portage    # once: status, diff, log without sudo
    cd /etc/portage && git diff                              # what did I change?
    sudo git commit -am "pipewire: v4l"
    sudo --preserve-env=SSH_AUTH_SOCK git push               # root uses your SSH agent
    sudo --preserve-env=SSH_AUTH_SOCK git pull

`emerge --autounmask-write` puts its changes in `package.use/zz-autounmask` (and the
matching keyword file). Read them in `git diff` and commit them, or move the lines into a
named file first.

## 3. Programs: one metapackage, roles as USE flags

Your overlay (`/var/db/repos/local`, its own Git repository, owned by you) holds one
package that installs nothing and depends on everything you want:

    # app-meta/environment/environment-20261209.ebuild
    EAPI=8

    DESCRIPTION="My environment: the programs each of my machines gets, by role"
    HOMEPAGE="https://wiki.gentoo.org/wiki/Custom_repository"
    S="${WORKDIR}"

    LICENSE="metapackage"
    SLOT="0"
    KEYWORDS="~amd64"
    IUSE="desktop dev laptop"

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
        laptop? (
            sys-power/power-profiles-daemon
        )
    "

- Lines outside a block are for every machine. A `flag? ( ... )` block is a role.
- A machine says which roles it has in its host file:

      # /etc/portage/hosts/NAME/package.use
      app-meta/* desktop dev laptop

  `app-meta/*` covers the metapackage and the settings packages of section 4. Flags a
  package does not have are ignored.
- The world file (`/var/lib/portage/world`) holds one line, `app-meta/environment`. That
  is what makes the metapackage the single list: anything not reachable from it is removed
  by `emerge --depclean`.
- Something for one machine only is a role that only that machine turns on.
- The overlay needs `app-meta` in `profiles/categories`, and Portage needs to accept its
  `~amd64` packages: one line, `app-meta/* ~amd64`, in `package.accept_keywords/`.

**After changing the ebuild, rename it** to a new version, so Portage records the new list:

    cd /var/db/repos/local/app-meta/environment
    git mv environment-*.ebuild environment-$(date +%Y%m%d).ebuild     # add .1 for a second change that day

Editing in place mostly works too, because Portage reads dependencies from the overlay by
default (`--dynamic-deps`, emerge(1)); the rename removes the doubt.

## 4. Settings: a file under /etc as a package

For a setting of your own that every machine (or every machine with a role) should have:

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
| You change the file in the overlay | every machine gets it on its next update |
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

## 5. Day to day

| To | Do |
|---|---|
| Try a program | `sudo emerge -1 foo` |
| Keep it | add `category/foo` to the metapackage, rename the ebuild, commit |
| Not keep it | nothing: the next `--depclean` removes it |
| Remove a program everywhere | delete its line, rename, commit; machines drop it at their next update |
| Change a USE flag, keyword or mask | edit /etc/portage as always, then `sudo git commit` |
| Give a machine a role, or take one away | edit the `app-meta/*` line in its host file, commit, update |
| Publish | push both repositories |
| Bring a machine up to date | the update, below |

**Why `-1`.** `emerge -1` (`--oneshot`) installs without writing to the world file. Portage
still works out keywords, unmasks and USE changes as usual, and those land in /etc/portage
where `git diff` shows them. If you keep the program, its line in the metapackage and
those settings are committed and travel together. A plain `emerge foo` writes to the world
file instead: the program then survives `--depclean` on that machine only and never
reaches the others. `cat /var/lib/portage/world` should always show one line; if it shows
more, `sudo emerge --deselect PKG` and add the line to the metapackage if you want it.
(To make this the default, set `EMERGE_DEFAULT_OPTS="--oneshot"` in the common make.conf;
not tried here.)

**The update,** on any machine:

    cd /etc/portage && sudo --preserve-env=SSH_AUTH_SOCK git pull
    git -C /var/db/repos/local pull
    sudo emerge --sync
    sudo emerge -avuDN @world
    sudo emerge --ask --depclean

Read the `--depclean` list before saying yes. It is also your reminder: a program you tried
with `-1` and never added shows up there.

**What have I not saved?** Three commands, no tool:

    cat /var/lib/portage/world            # more than one line: programs not decided about
    git -C /etc/portage status --short    # Portage settings not committed
    git -C /var/db/repos/local status --short

## 6. Another machine

After a base install with the same profile. `NAME` is the new machine's host name. This
section has not been run.

    sudo mv /etc/portage /etc/portage.stage3
    sudo git clone URL-OF-PORTAGE-REPO /etc/portage
    sudo cp -a /etc/portage.stage3/gnupg /etc/portage.stage3/make.profile /etc/portage/

    cd /etc/portage
    sudo mkdir hosts/NAME
    echo 'MAKEOPTS="-jN -lN"'       | sudo tee hosts/NAME/make.conf
    echo 'app-meta/* desktop dev'   | sudo tee hosts/NAME/package.use      # this machine's roles
    sudo ln -s hosts/NAME host
    sudo eselect profile set default/linux/amd64/23.0/desktop/plasma/systemd

    sudo install -d -o $USER -g $USER /var/db/repos/local
    git clone URL-OF-OVERLAY /var/db/repos/local

    sudo emerge --sync                                  # also fetches GURU, from repos.conf
    sudo emerge --ask --noreplace @kernel-lts
    sudo emerge --ask app-meta/environment              # no -1: this one belongs in world
    sudo emerge -avuDN @world
    sudo emerge --ask --depclean

Then add the machine's `CPU_FLAGS_X86` (from `cpuid2cpuflags`) and `VIDEO_CARDS` to
`hosts/NAME/package.use`, commit `hosts/NAME` and push. Both host files must exist before
the first `emerge`.

The roles are in place before the first `emerge` because /etc/portage was cloned, so one
run is enough.

## 7. Public or private

Both repositories as they stand on fw13-gentoo hold no secrets (scanned 2026-12-09: no
tokens, passwords, private addresses or home paths; only public URLs). Publishing them
shows your hardware, your software list and, in the overlay's history, your name and
email. A public overlay can be cloned on other machines without credentials. Never put a
`sync-uri` with a token, or a private binhost address, in a public repository.

---

# Converting fw13-gentoo and ~/gentoo-config

Where things are now:

- `/etc/portage`: a plain root-owned directory, one `make.conf` file.
- `~/gentoo-config/portage`: a Git repository holding an rsync copy of it. No remote.
- `~/gentoo-config/overlay`: a link to `/var/db/repos/local`, a Git repository with
  uncommitted work (`media-gfx/dotwork`, README.md). No remote.
- `/var/lib/portage/world`: 111 entries. `world_sets`: `@kernel-lts`.
- Drafts made this evening, in `~/gentoo-config/overlay-draft/`: the metapackage with all
  111 entries sorted into roles, its `metadata.xml`, and `profiles/categories`.

**What was checked.** Steps 1 and 2 below were run on a scratch copy of /etc/portage and of
the overlay, as a normal user (`PORTAGE_CONFIGROOT`), on 2026-12-09:

- `emerge --info` before and after the split differed only in the free-memory line;
- the metapackage resolved with all six roles on, as the only package to merge;
- `emerge -pvuDN @world` afterwards: 0 packages;
- `app-meta/* ...` in the host file did not disturb packages without those flags;
- `git add -A` with the `.gitignore` above staged no `gnupg/`, `savedconfig/` or
  `make.profile`, and stored the two host links as links.

Not checked: anything needing root (the real merge, the world file change, `--depclean`),
the remotes, and section 6.

## Step 0. Back up

    sudo cp -a /etc/portage /etc/portage.bak
    sudo cp /var/lib/portage/world /var/lib/portage/world.bak
    emerge --info > ~/portage-info.before

## Step 1. Split out the host files

    cd /etc/portage
    sudo mkdir -p hosts/fw13-gentoo
    sudo ln -s hosts/fw13-gentoo host

    sudo mv make.conf make.conf.tmp
    sudo mkdir make.conf
    sudo mv make.conf.tmp make.conf/00-common.conf
    grep '^MAKEOPTS=' make.conf/00-common.conf | sudo tee hosts/fw13-gentoo/make.conf
    sudo sed -i '/^MAKEOPTS=/d' make.conf/00-common.conf
    sudo ln -s ../host/make.conf make.conf/50-host.conf

    cat package.use/00cpu-flags package.use/00video_cards | sudo tee hosts/fw13-gentoo/package.use
    sudo rm package.use/00cpu-flags package.use/00video_cards
    sudo ln -s ../host/package.use package.use/00-host

Check:

    emerge --info > ~/portage-info.after
    diff ~/portage-info.before ~/portage-info.after      # only the "KiB Mem ... free" line may differ

While you are in `00-common.conf`: the comment block at its end ("Later: compiling
everything tuned for this machine") names the two files you just merged, and both tuned
lines are already active. Reword or delete it.

## Step 2. The metapackage

First commit what is pending in the overlay (`media-gfx/dotwork`, README.md). Then read
`~/gentoo-config/overlay-draft/app-meta/environment/environment-20261209.ebuild` and move
lines between roles until it is how you think of your machines. The draft's roles:

| Role | What it brings |
|---|---|
| (none) | system tools, shell, neovim, git, chezmoi, networking, Btrfs, the kernel |
| `desktop` | Plasma, KDE apps, browsers, office, media, printing, fonts, VPN clients, Flatpak |
| `dev` | podman, distrobox, helix, vscodium, zed, direnv, just, clojure, uv, gh, lazygit, nodejs |
| `virt` | libvirt, virt-manager, virtiofsd |
| `laptop` | power-profiles-daemon, fprintd, sof-firmware |
| `framework` | framework_tool, fw-fanctrl, framework-charge-limit |
| `gaming` | game-device-udev-rules |

Then:

    cp -r ~/gentoo-config/overlay-draft/app-meta /var/db/repos/local/
    cp ~/gentoo-config/overlay-draft/profiles/categories /var/db/repos/local/profiles/

    cd /etc/portage
    echo 'app-meta/* ~amd64' | sudo tee -a package.accept_keywords/local
    echo 'app-meta/* desktop dev virt laptop framework gaming' | sudo tee -a hosts/fw13-gentoo/package.use

    emerge --pretend --verbose app-meta/environment
    # expect one package: app-meta/environment, all six flags on, 0 KiB

    sudo emerge --ask app-meta/environment          # seconds; no -1, so it goes into world

## Step 3. The world file

    echo 'app-meta/environment' | sudo tee /var/lib/portage/world
    emerge --pretend --depclean                     # expect: nothing to remove
    emerge --pretend -uDN @world                    # expect: 0 packages, or what was pending before

If `--depclean` wants to remove something you want, you installed it after the draft was
made (2026-12-09, 111 entries): `sudo cp /var/lib/portage/world.bak /var/lib/portage/world`,
add it to the ebuild, and repeat this step.

`sys-kernel/gentoo-kernel-bin` is in the metapackage for every machine (it was a plain
world entry) and is also pinned to 6.18 by the `kernel-lts` set, which stays in
`world_sets`. Both were kept so nothing changes; decide later whether you want both.

## Step 4. Make /etc/portage a repository

    cd /etc/portage
    sudo tee .gitignore >/dev/null <<'EOF'
    # Portage's keyring for binary packages: private keys, made on each machine.
    /gnupg/
    # Set with eselect profile on each machine.
    /make.profile
    # Written by packages when they are installed.
    /savedconfig/
    # The one per-machine link.
    /host
    # Pending config updates and editor leftovers.
    ._cfg*
    *~
    *.swp
    EOF

    sudo git init -b main
    sudo git config user.name  "YOUR NAME"
    sudo git config user.email "YOUR EMAIL"      # a noreply address if the repository will be public
    sudo git add -A
    sudo git status                              # no gnupg/, no savedconfig/, no make.profile
    sudo git commit -m "Portage configuration, fw13-gentoo"
    git config --global --add safe.directory /etc/portage

## Step 5. Commit the overlay, add remotes

    cd /var/db/repos/local
    git add app-meta profiles/categories
    git commit -m "Add app-meta/environment: my programs, by role"
    git remote add origin URL-OF-OVERLAY && git push -u origin main

    cd /etc/portage
    sudo git remote add origin URL-OF-PORTAGE-REPO
    sudo --preserve-env=SSH_AUTH_SOCK git push -u origin main

## Step 6. Tidy ~/gentoo-config

    mv ~/gentoo-config/portage ~/gentoo-config/portage-old      # the rsync copy and its sync script
    ln -s /etc/portage ~/gentoo-config/portage

Afterwards `~/gentoo-config` is two links (`portage`, `overlay`) and this document. Once
the new setup has run for a while, delete:

- `portage-old/` (its six commits are superseded by the new repository);
- `overlay-draft/` and `sets-draft/` (the drafts; the sets were replaced by the metapackage);
- `portage-in-git.md` and `second-roles-and-config-packages.md` (replaced by this document);
- `/etc/portage.bak`, `/var/lib/portage/world.bak`, `~/portage-info.*`.

Keep `restart-starter.md` if you still want the notes on what a helper might do.

Update the overlay's README.md: it names `~/Work/gentoo-config` and `~/Work/gentoo-overlay`,
describes the rsync copy, and its "Using it on a machine" section writes keyword and USE
files by hand, which now arrive with the /etc/portage repository.

## Undo

Before step 4 there is no repository to fall back on, so this is the way back:

    sudo rm -rf /etc/portage && sudo mv /etc/portage.bak /etc/portage
    sudo cp /var/lib/portage/world.bak /var/lib/portage/world
    sudo emerge --ask --depclean          # removes app-meta/environment, which installed no files

The overlay changes are undone with Git (`git reset --hard` to the commit before step 5,
or delete `app-meta/` and `profiles/categories` if not committed yet).

## While doing it by hand

Note each step that was wrong, unclear, or that you had to do more than twice. That list
is what decides whether anything here deserves a helper.
