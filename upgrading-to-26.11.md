# Upgrading your repository to 26.11

You followed the book with the 26.05 ISO, on virtual machines, and your
`/etc/nixos` repository still follows `nixos-26.05`. This guide moves it up
to 26.11, along with the whole fleet it describes. This is the step to take
**before any real machine** (Appendix G): 26.05 reaches the end of its
maintenance at the end of December 2026, and a version that no longer
receives security fixes belongs in the laboratory and nowhere else.

This guide was played from start to finish on December 16, 2026, on a
complete fleet born from the 26.05 ISO and taken to the end of Appendix F:
the workstation, the showcase, granite and jury. The upgrade holds. Your
data stays, your services start again, and Home Manager does not say a
word. It only asks for a few steps that 26.05 could not announce; here they
are, in the order in which they were tested.

If you started from the 26.11 ISO, this guide is not for you: follow the
book with [“The 26.11 update to the book”](update-26.11.md) and the [`nixos-26.11` branch of the `companion` repository](https://github.com/nixos-the-declarative-system/companion/tree/nixos-26.11).

## Before you start

### The `stateVersion`s do not move

This is the rule the book has had you observe since the installation, and
this is where it does its work. `system.stateVersion` and
`home.stateVersion` say which conventions your data was born under, not
which version you are running. Yours were born in 26.05, and they stay
that way. That is why 26.11 keeps your PostgreSQL at version 17, the one
that wrote your databases, whereas a machine born in 26.11 starts at 18.

So never copy the `"26.11"` `stateVersion`s from the `nixos-26.11` branch
of the `companion` repository: they are made for machines that are born in
26.11.

### Depending on where you are

The guide assumes a repository that is a flake, so with chapter 19
(“Flakes: The Migration”) behind you. Before that point, your system still
follows a channel: carry on with the book in 26.05, in the laboratory,
which is its home ground, and come back here before the real machine.

Each step concerns you if you have done the chapter that gave rise to it:

| Step | Concerns you if you have done |
|---|---|
| 1, 2, 4: switch branches, read what breaks, switch the fleet over | chapter 19 |
| 3, `my-blog` | chapter 20 |
| 3, the htop and ripgrep tweaks | chapter 21 |
| 3 and 6, jury's runner | Appendix F |
| 3, the workstation's backup | chapter 27 |
| 5, PostgreSQL's collation | chapter 14 (workstation), chapter 23 (showcase) |

### The safety net: a snapshot of each VM

Generations will give you back the previous system, not the data. On its
first start, Forgejo migrates its database to its new version, and step 5
rebuilds PostgreSQL's indexes: neither one goes back with a rollback. The
safety net is therefore the laboratory's, a snapshot of each VM, taken
while it is shut down (taken cold, it also works on a UEFI VM):

```console
host$ virsh shutdown <vm>
host$ virsh snapshot-create-as <vm> before-26.11
```

Wait until the VM is off (`virsh list --all`) before taking the snapshot,
then start it again.

## 1. Switch branches

On the workstation, in `/etc/nixos`, two lines of `flake.nix` change:

```diff
-    nixpkgs.url = "github:NixOS/nixpkgs/nixos-26.05";
+    nixpkgs.url = "github:NixOS/nixpkgs/nixos-26.11";
     # to get back the exact versions the book prints:
     # nixpkgs.url = "github:NixOS/nixpkgs/b3fe9581c9061c749abef42b6d4ee7b7c05c33fa";
-    home-manager.url = "github:nix-community/home-manager/release-26.05";
+    home-manager.url = "github:nix-community/home-manager/release-26.11";
```

The second follows the first. That is the small chore from chapter 17:
Home Manager's branch matches the system's. The `b3fe958` comment, for its
part, now points to the past. Do not uncomment it again: it would bring
26.05 back over data that has moved to 26.11.

Then:

```console
workshop$ nix flake update
```

Every input moves forward, not only the two branches: sops-nix, disko, and
`site`, which catches up with the head of the notebook. That is what
`update` means without an argument.

## 2. Read what breaks

```console
workshop$ nix flake check
```

If you have done Appendix F, the check stops on jury:

```
       error:
       Failed assertions:
       - Running forgejo-runner via `services.gitea-actions-runner' is no longer supported.
       Please use `services.forgejo-runner' instead.
```

`nix flake check` stops at the first error. To see everything that breaks
at once, ask it to carry on:

```console
workshop$ nix flake check --keep-going
```

The second breakage is `my-blog`, and with it the showcase that serves it:

```
       > Running phase: installPhase
       > Building site...
       >
       > thread 'main' (76) panicked at components/templates/src/functions/load_data.rs:246:18:
       > reqwest client build: reqwest::Error { kind: Builder, source: General("No CA certificates were loaded from the system") }
```

Nothing else. Everything else evaluates without a single warning, and the
chapter 30 tests pass. (If `web-network-access` ever fails with `curl:
(7)`, 26.11 has nothing to do with it: see the [errata](errata.md).)

## 3. Repair the repository

First record the update itself, so that each repair gets its own commit:

```console
workshop$ git add flake.nix flake.lock
workshop$ git commit -m "update: the fleet moves to 26.11"
```

### `my-blog`: Zola wants its certificates (chapter 20)

Zola 0.23 sets up a web client as soon as it starts, even when the site
calls nothing on the network, and that client requires the system's
certificates. But the build sandbox has none, which is the whole point of
it. The `cacert` package brings them, among the build tools of
`packages/my-blog.nix`:

```diff
-{ stdenv, zola, src }:
+{ stdenv, zola, src, cacert }:
 …
-  nativeBuildInputs = [ zola ];
+  nativeBuildInputs = [ zola cacert ];   # zola 0.23 requires certificates, even offline
```

Before chapter 24, the first line does not have `src` yet: add `cacert` to
it all the same. Its hook exports `SSL_CERT_FILE`, Zola finds its
certificates, and the lesson of chapter 20 holds: neither Zola nor `cacert`
ends up in the site's closure.

```console
workshop$ git add packages/my-blog.nix
workshop$ git commit -m "my-blog: zola 0.23 requires certificates"
```

### Two tweaks that no longer tweak anything (chapter 21)

In chapter 21, your tweaks moved htop forward to 3.5.2 and ripgrep to
15.2.0, because 26.05 served older versions. Check again, this time
against the update. The system's registry still points to the 26.05
nixpkgs, the one that is running; `--inputs-from` makes Nix read `nixpkgs`
from your lock, the one you have just updated:

```console
workshop$ nix eval --inputs-from /etc/nixos nixpkgs#htop.version
"3.5.3"
workshop$ nix eval --inputs-from /etc/nixos nixpkgs#ripgrep.version
"15.2.0"
```

26.11 serves better than the first tweak, which would take htop back down
to 3.5.2 on all your machines, and exactly the version of the second, which
Nix would rebuild on your machine for nothing. This is the day the
chapter 21 guardrail announced: "your override no longer protects anything
and only masks. Delete it, since it is one line". In `overlays/tweaks.nix`,
remove both blocks; the other tweaks stay:

```diff
-  # htop, moved forward one version
-  htop = prev.htop.overrideAttrs (old: rec {
-    …
-  });
-
-  # ripgrep, moved forward one version — the second fingerprint served again
-  ripgrep = prev.ripgrep.overrideAttrs (old: rec {
-    …
-  });
-
```

The base system (`modules/tools.nix`) and camille's `home.packages` still
name `htop` and `ripgrep`, which now mean the ones from nixpkgs, served by
the cache. Only one comment stops telling the truth, in `home.nix`:

```diff
-    ripgrep   # yours, without the line saying so
+    ripgrep
```

```console
workshop$ git add overlays/tweaks.nix home.nix
workshop$ git commit -m "overlay: htop and ripgrep handed back to nixpkgs"
```

### Jury's runner changes modules (Appendix F)

In 26.11, the old module (`services.gitea-actions-runner`) refuses
`forgejo-runner`. Its successor, `services.forgejo-runner`, speaks only the
new language that the “Two ways to enroll” box announced: each runner is
declared to the forge in advance and receives its own pair, a UUID and a
token. “The 26.11 update to the book” rewrites Appendix F for readers who
are discovering it; you, on the other hand, already have two runners
enrolled the old way. Three steps now, and some cleanup after the
switchover (step 6).

**At the forge.** Through the avatar → "Site administration" → "Actions" →
"Runners", choose "Create new runner", twice: `jury`, then
`jury-container`. Each creation shows its pair only once, so note it down
before leaving the page. The new runners join the list next to the old
ones, which have the same names: the UUID shown under each name tells them
apart, and yours are the ones you have just noted down.

**In jury's vault.** Two more entries, the value alone (without the
`TOKEN=` prefix of the old token: the new module serves the value as is):

```console
workshop$ sops secrets/jury.yaml
```

```yaml
…
runner:
    registration: TOKEN=…
    jury: <jury's token>
    container: <jury-container's token>
```

`registration` stays until the cleanup: your 26.05 generations still need
it, should you have to go back.

```console
workshop$ git add secrets/jury.yaml
workshop$ git commit -m "the runners' tokens enter jury's vault"
```

**The module.** `/etc/nixos/modules/runner.nix` becomes the one from “The
26.11 update to the book”, with your two UUIDs in place of ours:

```nix
{ config, pkgs, ... }:

{
  sops.secrets."runner/jury" = { };
  sops.secrets."runner/container" = { };

  users.groups.runner = { };

  sops.templates."runner-netrc" = {
    content = ''
      machine forge
      login forgejo
      password ${config.sops.placeholder."forge/token"}
    '';
    group = "runner";
    mode = "0440";
  };

  systemd.tmpfiles.rules = [
    "L+ /var/lib/forgejo-runner/jury/.netrc - - - - ${config.sops.templates."runner-netrc".path}"
  ];

  systemd.services.forgejo-runner-jury.serviceConfig.SupplementaryGroups = [ "runner" ];

  virtualisation.podman.enable = true;

  services.forgejo-runner.instances = {
    jury = {
      enable = true;
      settings.server.connections.forge = {
        url = "https://forge";
        uuid = "13398069-c9dd-436c-b4fe-4ab33b9b1211";
      };
      secrets.server.connections.forge.token_url = config.sops.secrets."runner/jury".path;
      settings.runner.labels = [ "nixos:host" ];
      hostPackages = with pkgs; [
        bash coreutils curl gawk gitMinimal gnutar gzip
        nodejs wget nix
      ];
    };

    container = {
      enable = true;
      settings.server.connections.forge = {
        url = "https://forge";
        uuid = "9b66187d-fa7e-4e58-9c0d-7f22694be37d";
      };
      secrets.server.connections.forge.token_url = config.sops.secrets."runner/container".path;
      settings.runner.labels = [ "ubuntu-latest:docker://ghcr.io/catthehacker/ubuntu:act-22.04" ];
      settings.container = {
        options = "--add-host=forge:192.168.122.97 -v /etc/ssl/certs/ca-certificates.crt:/etc/ssl/certs/ca-certificates.crt:ro";
        valid_volumes = [ "/etc/ssl/certs/ca-certificates.crt" ];
      };
    };
  };
}
```

```console
workshop$ git add modules/runner.nix
workshop$ git commit -m "jury: the runner speaks the new language"
```

The “Appendix F” entry of “The 26.11 update to the book” explains what has
changed in this file: the connection to the forge, named under
`server.connections`, the token entrusted to systemd, and the `ExecPaths`
exemption, which disappears because the module now sets it itself.

### The workstation's backup steps over `~/.gvfs` (chapter 27)

Under 26.11, GNOME leaves a mount point in your home directory, `~/.gvfs`,
that even root cannot traverse. restic runs into it, takes its snapshot
anyway, but exits with an error, and the nightly unit ends in failure every
time:

```
error: lstat /home/camille/.gvfs: permission denied
```

Add a fourth exclusion to the workstation's backup, in
`machines/workshop/configuration.nix`:

```diff
       "/home/camille/.cache"
+      "/home/camille/.gvfs"
     ];
```

```console
workshop$ git add machines/workshop/configuration.nix
workshop$ git commit -m "the workstation's backup steps over ~/.gvfs"
```

It protects none of your data: it only spares restic a wall it cannot get
through.

## 4. Switch the fleet over

The check first, which must now pass in full:

```console
workshop$ nix flake check
…
all checks passed!
workshop$ git push
```

Then the workstation, through the loop you know, followed by a reboot to
start on the new kernel:

```console
workshop$ sudo nixos-rebuild test --flake /etc/nixos
workshop$ sudo nixos-rebuild switch --flake /etc/nixos
workshop$ sudo reboot
```

Finally the servers, from the workstation, with the command from chapter
25. The showcase first, since it carries the forge that jury needs:

```console
workshop$ nixos-rebuild switch --flake /etc/nixos#showcase \
    --target-host camille@showcase --sudo --ask-sudo-password
workshop$ ssh -t camille@showcase sudo reboot
```

then `granite` the same way, then `jury`.

What holds without your doing anything: PostgreSQL stays at 17 and keeps
its data; Forgejo migrates its database without a word; restic picks up
its repositories where it left them; Podman keeps the image jury had
already pulled; no server refuses the paths the workstation has built and
signed. On jury, the runners' journal (`journalctl -u forgejo-runner-jury
-n 15`) shows the new language:

```
… msg="runner: jury, with version: v13.3.0, with labels: [nixos], ephemeral: false, declared successfully"
```

One last adjustment if you have done Appendix F. The notebook's courtroom
installs Zola "at the version the house already uses", and the house has
just changed it. The appendix's own step gives it to you:

```console
workshop$ nix eval nixpkgs#zola.version
"0.23.6"
```

Copy it into the URL in `~/carnet/.forgejo/workflows/links.yaml` (it
appears there twice), then:

```console
workshop$ git commit -am "the notebook checks its links with the 26.11 zola"
workshop$ git push
```

This is not a breakage: the old Zola went on checking the links. It is a
matter of consistency, so that the courtroom checks the site with the same
Zola that builds it.

## 5. PostgreSQL: the collation (workstation, showcase)

On each machine that runs PostgreSQL, the first `psql` command after the
switchover opens with three lines you have never seen before:

```
WARNING:  database "camille" has a collation version mismatch
DETAIL:  The database was created using collation version 2.42, but the operating system provides version 2.44.
HINT:  Rebuild all objects in this database that use the default collation and run ALTER DATABASE camille REFRESH COLLATION VERSION, or build PostgreSQL with the right library version.
```

To sort text (an index on a name, a unique key), PostgreSQL borrows the
rules of glibc, the system's C library. When each database is born, it
records the version of those rules: 2.42, the one in 26.05. 26.11 brings
glibc 2.44. If the sort order has changed between the two, an index sorted
the old way may lie: a search that does not find what exists, a unique key
that appears twice. PostgreSQL cannot know whether your data is affected.
So it warns you at every connection, and its HINT gives the remedy: rebuild
whatever depends on the sort order, then record the new version. A machine
born in 26.11 never sees this message, because its databases are born with
2.44.

Which databases? Ask PostgreSQL:

```console
showcase$ sudo -u postgres psql -c "SELECT datname, datcollversion, pg_database_collation_actual_version(oid) FROM pg_database WHERE datallowconn"
```

The second column gives the version recorded at birth, the third the one
the system provides. All your databases are affected: `postgres`,
`template1`, `camille`, and `forgejo` on the showcase. `template1` counts
too: it is the mold for future databases, which would inherit its outdated
version.

On the showcase, Forgejo stops for the duration of the operation, because
`REINDEX` locks each table while it rebuilds its indexes:

```console
showcase$ sudo systemctl stop forgejo
showcase$ for base in postgres template1 camille forgejo; do
  sudo -u postgres psql -d $base -c "REINDEX DATABASE $base" \
    -c "ALTER DATABASE $base REFRESH COLLATION VERSION"
done
showcase$ sudo systemctl start forgejo
```

Each database answers, after the warning one last time, `REINDEX`,
`NOTICE:  changing version from 2.42 to 2.44` and `ALTER DATABASE`. On the
workstation, run the same loop without Forgejo and without its database:
`for base in postgres template1 camille`.

Finally, ask again: both columns give the same version, and `psql` falls
silent.

Do this once 26.11 is adopted, not before. Going back to a 26.05
generation would bring the warning back (2.44 recorded, 2.42 provided):
that is one of the reasons for the safety net.

## 6. Cleaning up after the runner (Appendix F)

Once jury has rebooted, the two new runners have shown up and the two old
ones have gone "Offline". Four steps complete the migration.

**Delete the old runners**, at the forge, on the runners page. They are the
two marked "Offline", the ones whose UUID is not in your module. Each row
has its "Delete" button; the forge asks "Confirm to delete this runner",
and you answer "Yes".

**Reset the registration token**, on the same page: "Show registration
token", then, under "Registration Token (Deprecated)", "Reset registration
token". The word "Deprecated" says it all: this is the old language. But
the old token stays valid until it is changed, and any machine that
presents it can still enroll. Nothing needs it any more, and once reset, it
is worthless.

**Remove it from the vault**, since it no longer serves:

```console
workshop$ sops secrets/jury.yaml
```

Delete the `registration:` line from the `runner:` block, then:

```console
workshop$ git add secrets/jury.yaml
workshop$ git commit -m "the old registration token leaves jury's vault"
workshop$ git push
workshop$ nixos-rebuild switch --flake /etc/nixos#jury \
    --target-host camille@jury --sudo --ask-sudo-password
```

**Delete the old module's state directory**, on jury. A service that
disappears leaves its state directory behind, and that is deliberate:
systemd never destroys on its own initiative what might be data. The old
runner's directory no longer serves any purpose. It holds the identity of
the two runners you have just deleted (their `.runner` files) and the cache
of the actions they had cloned; no unit and no line of the configuration
refers to it any more. Because the service was "dynamic", the directory
lives under `/var/lib/private`, and `/var/lib/gitea-runner` is only a link
to it:

```console
workshop$ ssh -t camille@jury sudo rm -r /var/lib/private/gitea-runner /var/lib/gitea-runner
```

At the next reboot, nothing comes back, and the two runners show up as
before.

## What you will see, and need not worry about

- At the first `switch` of each UEFI machine, systemd adds an entry to the
  firmware: `Created EFI boot entry "Fallback Linux Boot Manager".`
- The workstation's `nixos-rebuild test` starts a unit with a strange
  name, `orphaned-r…socket`; it disappears at the next reboot.
- `nixos-rebuild list-generations` shows `Unknown` as the kernel of your
  26.05 generations.
- On jury's first start in 26.11, systemd moves the first runner's state
  directory: `Found pre-existing public StateDirectory= directory
  /var/lib/forgejo-runner/jury, migrating to …`. The `.netrc` link had
  created it before the service; the link followed.

## What this guide does not do

- **PostgreSQL 18.** Your `stateVersion` keeps you at 17, and that is
  deliberate: moving to a new major version of PostgreSQL is an operation
  in its own right (the data has to be converted), to be decided, prepared
  and backed up for its own sake.
- **Your projects.** `~/src/pilotage` and the others have their own
  `flake.lock`: they do not move with the system. To move them up, run
  their own `nix flake update`, and see “The 26.11 update to the book”
  (chapter 29) for Python.
- **The rest of the book.** For Appendix G and everything you reread, “The
  26.11 update to the book” lists by page what changes in 26.11. Read the
  errata too: they apply to every reader.
