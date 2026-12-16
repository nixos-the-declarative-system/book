# The 26.11 update to the book

This book was written and checked on NixOS 26.05. Version 26.11 has been
released since, and it is the one the download page offers. This document
is for readers whose machines are born in 26.11. Follow the printed book,
and whenever 26.11 changes a step or makes an explanation wrong, an entry
below tells you so, down to the page. The whole book was replayed on
machines born in 26.11, in December 2026.

If you installed 26.05 to follow the book to the letter, this document is
not for you: before any real machine, read the guide [“Upgrading your repository to 26.11”](upgrading-to-26.11.md).

Read the [errata](errata.md) too. They correct the book itself, whatever your version.

**One rule above all.** Never paste the pin the book prints, `b3fe9581`,
onto a machine born in 26.11: it is a snapshot of 26.05. When the book
suggests pinning a commit (chapter “Flakes: The Migration”), take the one
your own channel serves.

**What changes everywhere**, and the entries do not repeat:

- **The numbers.** Software versions, path counts, store hashes and
  paths, pinned commits: your outputs will not show the book's. When the
  prose quotes a number ("more than five thousand paths"), it gives an
  order of magnitude.
- **Your `stateVersion`.** The installer writes `"26.11"` where the book
  prints `"26.05"`, and Home Manager expects the same value. Keep the
  value each machine was born with, as the box in the chapter
  “Installation” says.
- **Your branches.** `nixos-26.11` for nixpkgs and `release-26.11` for
  Home Manager, wherever the book writes `nixos-26.05` and
  `release-26.05`: Home Manager's branch matches the system's (chapter
  “Home Manager”).
- **PostgreSQL 18.** Your `stateVersion` picks the engine's version
  (chapter “Services”): with `"26.11"`, that is 18, in
  `/var/lib/postgresql/18`.
- **A few extra lines, sometimes fewer.** `nixos-rebuild` slips in lines
  the book does not print (`[systemd-run]`, `switching to system
  configuration …`), and so does Nix 2.35 (`unpacking … into the Git
  cache`, `Output paths:` under a refusal, `derivation evaluated to`);
  the first line of some error traces changes too. The book's lines are
  all still there, in the same order.
- **Advice reworded.** When a new file is not tracked by git, Nix 2.35
  suggests `git add -N` where the book prints `git add`: either will do.

The complete files for this version are in the [`nixos-26.11` branch of the `companion` repository](https://github.com/nixos-the-declarative-system/companion/tree/nixos-26.11), and its commands in the [26.11 command sheets of the `snippets` repository](https://github.com/nixos-the-declarative-system/snippets/tree/nixos-26.11): the entries point to them.

## ch. 8 — the build options change keys

Chapter 8, “Where Packages Come From: Derivations and
nixpkgs”, section “The derivation: the frozen plan”.

- p. 47, in the `nix derivation show` block, `"env"` keeps only the output
  paths; `configureFlags` (now a list), `pname` and `version` are filed
  further down, under a new key, `"structuredAttrs"`:

  ```
      "env": {
        "debug": "/nix/store/vca06bpl...-bash-interactive-5.3p20-debug",
        ...
        "out": "/nix/store/wjs5vnkw...-bash-interactive-5.3p20"
      },
      ...
      "structuredAttrs": {
        ...
        "configureFlags": [
          "--without-bash-malloc",
          "--with-installed-readline"
        ],
        ...
        "pname": "bash-interactive",
        ...
        "version": "5.3p20"
      },
  ```
- p. 48, for “*`env`*: the build options, down to the smallest `./configure`
  flag.”, read “*`structuredAttrs`*: the build options, down to the smallest
  `./configure` flag (`env` now keeps only the output paths).”

Reason: in 26.11, a derivation files its options under `structuredAttrs`;
if you look for the flag under `env`, you will not find it.

## ch. 14 — Zola wants its certificates, `\conninfo` answers with a table

Chapter 14, “Services”.

- p. 105-106, section “The first visible service: nginx”, box “For the
  curious: a page served from the store”, the `runCommand` block becomes:

  ```nix
    services.nginx.virtualHosts."localhost".root =
      pkgs.runCommand "my-blog" { nativeBuildInputs = [ pkgs.zola pkgs.cacert ]; } ''
        cd ${./site}
        zola build -o $out
      '';
  ```

  and, for “(here Zola, the only tool allowed into the sandbox)”, read
  “(here Zola, allowed into the sandbox together with `cacert`, the
  certificate authorities, which Zola has required since version 0.23,
  even when the site downloads nothing)”.
- p. 108, section “State takes the stage: postgresql”, `psql -c
  '\conninfo'` returns a table:

  ```
  $ psql -c '\conninfo'
           Connection Information
        Parameter       |      Value
  ----------------------+-----------------
   Database             | camille
   Client User          | camille
   Socket Directory     | /run/postgresql
   Server Port          | 5432
   Options              |
   Protocol Version     | 3.0
   Password Used        | false
   GSSAPI Authenticated | false
   Backend PID          | 9961
   SSL Connection       | false
   Superuser            | off
   Hot Standby          | off
  (12 rows)
  ```

  and, after “(a local socket connection, a database in her name, ready for
  projects).”, add: “The table spells it out line by line: `Socket
  Directory`, `Database`, and even `Password Used | false`.”
- p. 108, box “Where is the password?”, for “Look at the `\conninfo` again,
  where it is all in the words _via socket_.”, read “Look at the
  `\conninfo` again, where it is all in the `Socket Directory` and
  `Password Used` lines.”

Reasons: Zola 0.23 panics in the sandbox without certificates (`No CA
certificates were loaded from the system`); the `psql` of PostgreSQL 18
presents `\conninfo` as a table.

## ch. 16 — two sessions, and the GTK settings move house

Chapter 16, “The Desktop”, section “The
laboratory, back in service”.

- p. 122, for “Open it, and _three_ sessions are now on offer at every
  login: GNOME, Plasma (Wayland) and Plasma (X11). The newcomer even brings
  its own spare tire, which GNOME has abandoned.”, read “Open it, and _two_
  sessions are now on offer at every login: GNOME and Plasma (Wayland). The
  newcomer has given up its spare tire too: since version 6.8, Plasma no
  longer has an X11 session.”
- p. 123, `ls ~/.config` no longer shows `gtkrc-2.0`: Plasma 6.8 writes that
  file one level up, as `~/.gtkrc-2.0`. For “even some for its neighbor
  (`gtkrc-2.0`, because Plasma styles GTK applications too, which is why
  the "phantom theme" of shared desktops is no myth)”, read “even some for
  its neighbor (in `gtk-3.0`, where GNOME had put only `bookmarks`, Plasma
  adds `colors.css`, `gtk.css` and `settings.ini`, because Plasma styles
  GTK applications too, which is why the "phantom theme" of shared desktops
  is no myth)”.

Reason: Plasma 6.8 no longer has an X11 session, and writes its GTK 2
setting to `~/.gtkrc-2.0`.

## ch. 17 — the old `programs.git` names are refused

Chapter 17, “Home Manager”, section
“The first dotfile: your git identity”.

- p. 141, box “Renamed options: follow the warning”, for “They still work,
  but at evaluation you will see a warning: "has been renamed to
  `programs.git.settings.…`". That is the module system (the same engine as
  in Part II) politely renaming things, and the warning always hands you
  the new name.”, read “In 26.11 they no longer work: evaluation stops with
  a refusal, `Failed assertions:`, followed by "… no longer has any effect;
  please remove it. Use `programs.git.settings.user.name` instead.". That is
  the module system (the same engine as in Part II) guarding the door, and
  the refusal always hands you the new name.” The box title reads “Renamed
  options: follow the refusal”.

Reason: Home Manager 26.05 renamed these options with a warning; Home
Manager 26.11 has removed them, and refuses them.

## ch. 18 — the reminder of the old names

Chapter 18, “Channels and Their Limits”, section “What a
channel pins down”.

- p. 149, for “Even names change only politely. Remember the renaming
  warnings for `programs.git` in the previous chapter, where the old name
  still worked and the warning offered the new one. The stable river
  sometimes shifts its banks, but it drowns no one.”, read “Even names
  change, but only at the pace of major versions. Remember the old
  `programs.git` names in the previous chapter: 26.05 still renamed them
  with a warning, 26.11 refuses them. The refusal came with the major
  version, not along the branch.”

Reason: the old name no longer works in 26.11 (see the entry for chapter
17); the stable branch's contract still holds.

## ch. 19 — the book's pin is not yours

Chapter 19, “Flakes: The Migration”.

- p. 159, section “The migration, step by step”, box “For the curious:
  pinning exactly the water from your channel”, for “The trick has a
  second audience, too: this precise commit is the one this book pinned.
  If the river has moved on since then (with your channel serving fresher
  water than ours), paste this value rather than your own, and your
  nixpkgs will be byte for byte the one in these pages.”, read “Make sure
  you paste _your_ channel's commit, never the one this book prints:
  `b3fe9581` is a snapshot of 26.05, and your machine was born in 26.11.
  Pasted on your machine, it would take the system down a major version,
  under a Home Manager still on 26.11 that would complain at every
  rebuild, and the PostgreSQL service would start over in version 17, in a
  fresh directory, next to your data in 18.”
- p. 164, section “Everyday commands, translated”, “This book will stay,
  right to its last pages, on the water you know it by (`b3fe9581`), and
  the book's workstation with it”: your own workstation stays on your
  channel's water, the snapshot your lock took; the rest of the paragraph
  holds as is.

Reason: when the book was written, 26.05 was the only public version, and
the book's pin suited every reader; on a machine born in 26.11, it mixes
two major versions (evaluated: a Home Manager warning, PostgreSQL 17 next
to the version 18 database).

## ch. 20 — `my-blog` takes `cacert`

Chapter 20, “Packaging: Your First Derivation”, section “A
package that is not a program”.

- p. 177, the file `/etc/nixos/packages/my-blog.nix` becomes:

  ```nix
  { stdenv, zola, cacert }:

  stdenv.mkDerivation {
    pname = "my-blog";
    version = "1.0";

    src = ../site;   # no fetcher: a path in the repository is enough

    nativeBuildInputs = [ zola cacert ];   # zola 0.23 requires certificates, even offline

    installPhase = ''
      zola build -o $out
    '';
  }
  ```
- p. 177, for “the site needs one more tool, and this line is its
  invitation: Zola enters the sandbox for the duration of the build, and
  not a second longer.”, read “the site needs more tools, and this line is
  their invitation: Zola enters the sandbox for the duration of the build,
  and not a second longer, and `cacert`, the certificate authorities, comes
  in with it, because since version 0.23 Zola refuses to start without
  them, even when the site downloads nothing.”
- p. 178, for “Zola does not appear in the result's closure”, read “neither
  Zola nor `cacert` appears in the result's closure”.

Reason: Zola 0.23 panics in the sandbox without certificates (`No CA
certificates were loaded from the system`), so `my-blog` no longer builds.
All of Part V publishes this site with this recipe (see also the entry for
chapter 24).

## ch. 21 — htop is no longer behind, ripgrep moves forward to 16.0.0

Chapter 21, “Overlays and
Overrides”.

- p. 183, section “Moving the version forward: the htop case”: your
  check answers `htop 3.5.3`, and the project's releases page shows
  nothing newer (December 2026). It is not behind, so there is nothing to
  move forward: read the section without writing the tweak, which would
  take your htop _down_ to 3.5.2. The 26.11 version does not tweak htop:
  26.11 already serves 3.5.3, newer than the book's 3.5.2, and upstream has
  released nothing since. So you will not see the `rehash` trap or the
  disagreement between the two htops on this version; they remain
  described in the chapter.
- p. 185, section “The second fingerprint: the ripgrep case”, for “whose
  upstream has published a 15.2.0 that nixpkgs does not have yet”, read
  “whose upstream has published a 16.0.0 that nixpkgs does not have yet
  (26.11 serves 15.2.0)”. In the tweak, `version = "16.0.0";`. The
  refusals name `ripgrep-16.0.0` and give, in order, the source's
  fingerprint, `sha256-EW+k5vMcWYUdaTKpcyZcXj9DgIfsiesuJPrOD+5O/O8=`, then
  the vendor's (`ripgrep-16.0.0-vendor-vendor-staging`),
  `sha256-jq74hAlDGhkKHKkiLezAwnR0UDKc7Ydt3KYdMajagz4=`; `rg --version`
  answers `ripgrep 16.0.0`.
- p. 187, the collision box: the message names `bin/rg`, not `_rg`, then
  adds two `hint:` lines; the question reads “which `rg` should it serve?”.
- p. 190 to 193 (“The problem with in-place tweaks”, “The overlay: the
  tweak inserted into the pipeline”): without the htop tweak, your `htop`
  and the base system's are one and the same 3.5.3; read the disagreement,
  the agreement, the diagram and the htop line of the cleanup without
  replaying them. In `overlays/tweaks.nix`, write only the tweaks for
  ripgrep (at 16.0.0) and tomate; the complete file is in the `nixos-26.11`
  branch of the `companion` repository. Later on (chapter 32, p. 369), the
  book shows this file with its htop line: yours does not have it.

Reason: 26.11 already serves htop 3.5.3 (the latest release) and ripgrep
15.2.0. Followed to the letter, the htop exercise downgrades htop, the
overlay then downgrades the base system (and the Part V server), and the
ripgrep exercise rebuilds the version already served.

## ch. 23 — `\conninfo` from a distance, and the tweaks without htop

Chapter 23, “Birth of the Server:
Several Machines, a Single Repository”.

- p. 209, section “The second pass of the sieve”, for “Camille's `htop`
  must be hers everywhere.”, read “Camille's `ripgrep` must be hers
  everywhere.” (the 26.11 version does not tweak htop: see the entry for
  chapter 21).
- p. 225, section “The adoption”, for “(htop, ripgrep, tomate)”, read
  “(ripgrep, tomate)”.
- p. 226-227, section “The showcase at work”, `\conninfo` returns the same
  table as in chapter 14 (see its entry), with two differences: `Host |
  showcase` and `Host Address` (the showcase's address) instead of `Socket
  Directory`, and `Password Used | true`. For “Part III's `\conninfo` said
  _via socket_. This one says _on host "showcase"_.”, read “Part III's
  `\conninfo` said `Socket Directory` and `Password Used | false`. This one
  says `Host | showcase` and `Password Used | true`.”

Reasons: the `psql` of PostgreSQL 18 presents `\conninfo` as a table; the
26.11 version does not tweak htop.

## ch. 24 — the workstation fails too, and the recipe keeps `cacert`

Chapter 24, “The Private
Forge”, section “Access for the machines”.

- p. 242, the diff of `packages/my-blog.nix` starts from the chapter 20
  recipe:

  ```
  { stdenv, zola, cacert }:          # [-]
  { stdenv, zola, cacert, src }:     # [+]
  ```
- p. 243, the line `workshop$ sudo nix build /etc/nixos#my-blog        #
  succeeds` fails as well; after the paragraph “Two machines, the same
  command, two verdicts. […] because someone else has already paid.”
  (p. 244), add: “Under NixOS 26.11, the workstation fails too, with the
  same words. Its Nix (2.35) now keeps the locked input in camille's git
  cache, without copying it to the store, and root, who has no such cache,
  has to go and fetch it. The false comfort has not gone away; only its
  trigger has changed. Let a `nix build` by camille run before root's, and
  the source is in the store, where root finds it without having to talk
  to anyone.”

Reason: Nix 2.35 no longer puts into the store the source that a `nix
flake lock` locks.

## ch. 25 — the message about the forgotten option

Chapter 25, “Deploying Remotely”, section “The
move”.

- p. 254, after “The sentence names the place as much as the oversight,
  since the `sudo` that failed is the one on the other side.”, add: “Under
  NixOS 26.11, the message gives the option its new name: "did you forget
  to use --ask-elevate-password?". `--ask-sudo-password` has become its
  alias and does exactly the same thing, so the book's command still
  works.”

Reason: in 26.11, `--sudo` and `--ask-sudo-password` are aliases for
`--elevate=sudo` and `--ask-elevate-password`, which the messages use.

## ch. 27 — the workstation's backup steps over `~/.gvfs`

Chapter 27, “Rebuilding from Scratch”,
section “The human's state”.

- p. 302, the backup fragment gains a fourth exclusion, after `.cache`:

  ```nix
      exclude = [                                                    # [+]
        "/home/camille/.ssh"                                         # [+]
        "/home/camille/.config/sops"                                 # [+]
        "/home/camille/.cache"                                       # [+]
        "/home/camille/.gvfs"                                        # [+]
      ];                                                             # [+]
  ```
- p. 302, for “except the three exclusions”, read “except the four
  exclusions”, and after “The third is the cache, which can be recomputed,
  since that is its job.”, add: “The fourth protects none of your data: it
  is a mount point that GNOME leaves in the home directory (`~/.gvfs`), and
  that even root cannot traverse. Without that line, restic runs into it,
  takes its snapshot anyway, but exits with an error, and the nightly unit
  ends in failure every time.”

Reason: in 26.11, the activation of Home Manager's dconf settings leaves an
orphaned `~/.gvfs` mount at every boot; restic cannot read it and exits
with an error (code 3).

## ch. 29 — `pilotage` moves to Python 3.13

Chapter 29, “Development Environments”.

- p. 320 (opening), for “the day `pilotage` wants Python 3.12 while another
  project wants 3.13”, read “the day `pilotage` wants Python 3.13 while
  another project wants 3.14”.
- p. 325, section “pilotage: a loaded Python”, the
  `~/src/pilotage/flake.nix` file becomes:

  ```nix
  {
    inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-26.11";

    outputs = { self, nixpkgs }:
      let pkgs = nixpkgs.legacyPackages.x86_64-linux;
      in {
        devShells.x86_64-linux.default = pkgs.mkShell {
          packages = [
            (pkgs.python313.withPackages (ps: [ ps.fastapi ps.psycopg ps.uvicorn ]))
          ];

          PGHOST = "/run/postgresql";
          PGDATABASE = "camille";
        };
      };
  }
  ```

  then, after the block, add: “A word on choosing the version. nixpkgs
  carries several Pythons, but the cache serves libraries for only some of
  them. For the others, the first `nix develop` builds everything, tests
  included: long minutes, and now and then a flaky test that brings the
  whole thing down. Before you pin a version, `nix build --dry-run` tells
  you what will be downloaded and what will be built.”
- p. 327, the commit message becomes “Development environment: Python 3.13,
  fastapi, psycopg, uvicorn”.
- p. 329, `python --version` prints `Python 3.13.18` (on our bench, on
  December 12).
- p. 330, diagram: “python 3.12” reads “python 3.13” (twice).

Reason: in 26.11 the cache no longer serves the Python 3.12 libraries; the
first `nix develop` would build them all (about twenty minutes, tests
included), and a flaky test can make it fail.

## ch. 30 — the `shell_interact` warning

Chapter 30, “Testing Your Configuration”,
section “Stepping inside the test machine”.

- p. 339, after “where `shell_interact` gives you a shell”, add: “In 26.11,
  this step first prints a warning, `DeprecationWarning: Use the SSH
  backdoor instead`: nixpkgs is announcing a successor to
  `shell_interact`, but here it works as described, so carry on.”

Reason: the warning is new in 26.11. Without a word about it, you might
think the step is broken, or head for the SSH backdoor, which changes the
very machine whose firewall you are reading.

## ch. 31 — three passages of “Images and Containers”

Chapter 31, “Images and Containers”.

- p. 345, section “The ISO: a rescue stick of your own”, after the block
  that builds the ISO, add: “In 26.11, only the first warning appears: the
  switch that upstream announced has happened (`boot.zfs.forceImportRoot`
  now defaults to `false`). The `nix eval` that follows is still worth
  running: it shows that the installation module supports every file
  system, ZFS included.”
- p. 356-357, section “The container: a closure that travels”, add: “In
  26.11 (Podman 6), `podman load` no longer prints its `Copying blob`
  lines, so you will not see the `skipped: already exists`. The sharing
  still holds: the fix changed only the configuration object, and the six
  layers that `podman inspect` lists further on are those of the first
  image.”
- p. 359, section “Other people's images”, at the deployment of the agent,
  add: “In 26.11, this deployment may be refused at first: `error: cannot
  add path '…-jansson-…' because it lacks a signature by a trusted key`.
  Podman pulls in nftables and jansson, which the workshop holds, unsigned,
  from its installation. This is the case “Deploying Remotely” planned
  for: re-stamp the showcase's closure, then run the deployment again.
  `sudo nix store sign --recursive --key-file
  /run/secrets/nix/signing-key $(nix build --no-link --print-out-paths
  /etc/nixos#nixosConfigurations.showcase.config.system.build.toplevel)`”

Reasons: the ZFS switch happened in 26.11; Podman 6 no longer displays the
layers as it loads them; `nixos-install` copies the ISO's paths without
their signatures, and Podman 6 pulls two of them into the showcase's
closure.

## Appendix F — the runner speaks the new language

Appendix F, “The Forge Runner”.

- p. 421, section “The forge opens registration”, from the paragraph “One
  last thing remains to collect before registering” to the end of the box
  “Two ways to enroll”, read: “One last thing remains to set up: the
  enrollment, through which a runner will introduce itself. It lives on
  the administration side, through the avatar → "Site administration" →
  "Actions" → "Runners". The page offers two ways in. "Show registration
  token" is the old language, a single token that any runner could
  present, and the 26.11 module no longer speaks it. "Create new runner"
  is the new one: a runner _declared_ in advance, which the forge itself
  identifies and hands a pair that belongs to it alone, a UUID and a
  connection token. Create two, one per courtroom (the next section will
  explain why two): `jury`, then `jury-container`. Each creation shows its
  pair only once ("Copy the token now as you will not be able to see it
  again!"), so note it down before leaving the page. Both runners appear
  in the list at once, "Offline": declared, but not here yet.”
- p. 421, instead of the paragraph “You know where this token belongs”,
  read: “You know where these tokens belong. Each one grants a right, the
  right to talk to your forge on behalf of a runner, so its copy travels
  through the vault and never sits in the clear in the repository. That
  makes two more entries in jury's vault, the value alone, because the
  module will serve them as they are. The UUID, on the other hand, is only
  a name, and it will go in the clear in the module.” The vault block
  becomes:

  ```yaml
  …
  runner:
      jury: 06615feecb13…
      container: b282d046338d…
  ```

  and the commit, `git commit -m "the runners' tokens enter jury's vault"`.
- p. 422-423, section “Enrolling jury”, the file
  `/etc/nixos/modules/runner.nix` becomes (with your two UUIDs in place of
  ours):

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

- p. 423, for “The module that carries it all comes first:
  `services.gitea-actions-runner`. Its name tells a story, since Forgejo is
  a fork of Gitea and NixOS serves both with the same module. The package,
  however, really is `forgejo-runner`, chosen explicitly.”, read: “The
  module that carries it all comes first: `services.forgejo-runner`,
  Forgejo's own since 26.11 (the old one, shared with Gitea, now refuses
  this package).”; after “will recognize its sections.”, add: “The
  connection to the forge is written there under `server.connections`,
  with the UUID in the clear. The token goes through `secrets` instead:
  the module entrusts it to systemd, which hands it to the service when it
  starts, without the service ever being able to read the vault's file.”
- p. 423, for the paragraph “Next comes `ExecPaths`, the finest lesson in
  the file. […] The hardening steps back by exactly one pace, and the step
  is on record.”, read: “One line remains that you cannot see, and it
  holds the finest lesson of this courtroom. Modern systemd mounts the
  state directory of dynamic services _noexec_, so what gets written does
  not get executed (the W^X doctrine, applied to services by default). An
  admirable principle… and here is a machine whose very job is to execute
  what it has just downloaded. Actions are repositories cloned into that
  state directory, and their first script would die with a "Permission
  denied". The exemption is called `ExecPaths`, and the module sets it by
  itself on every `host` courtroom, _targeted_ at that one directory,
  _declared_ in its source, comment included. The hardening steps back by
  exactly one pace, and nixpkgs signs for it.”
- p. 424, for “The module handles the hookup on its own, even disguising
  podman as docker for the runner.”, read: “The module handles the hookup
  on its own, and the runner finds podman's door by itself.”
- p. 424, the deployment block shows `adding secrets: runner/container,
  runner/jury` and `forgejo-runner-container.service,
  forgejo-runner-jury.service`; the introductions command becomes
  `systemctl list-units 'forgejo-runner*'`, and the journal's `journalctl
  -u forgejo-runner-jury -n 15`, which shows:

  ```
  … forgejo-runner[1291]: … msg="Starting runner daemon"
  … forgejo-runner[1291]: … msg="runner: jury, with version: v13.3.0,
      with labels: [nixos], ephemeral: false, declared successfully"
  … forgejo-runner[1291]: … msg="[poller] launched"
  ```

  and, p. 425, for “The warning is the box from the registration section
  coming true: the binary itself preaches the new language. We speak the
  old one, with our eyes open. Then comes what matters: registered,”, read:
  “No registration and no warning: declared in advance, the runner shows
  up with its pair. What matters: declared,” (two systemd lines may come
  first, `Found pre-existing public StateDirectory= directory
  /var/lib/forgejo-runner/jury, migrating to …`: the `.netrc` link created
  that directory before the first start; systemd moved it, and the link
  followed).
- p. 427, for `qemu-host-cpu-only-for-vm-tests`, read `qemu-for-vm-tests`
  (the block and the sentence that comments on it).

Reason: in 26.11, the appendix as printed no longer evaluates (an assertion
in the old module); the new module accepts only the modern enrollment,
which the book's box announced.

## Appendix G — one warning fewer, two more

Appendix G, “The Workstation on Real Hardware”.

- p. 432, section “The stick in the drawer”, after the block that builds
  the ISO, add: “In 26.11, this block prints nothing: the ZFS warning is
  gone (see the entry for the chapter “Images and Containers”). The image
  also weighs a little over one and a half gigabytes.”
- p. 455, section “The proof, the commit, the switch”, after the build
  block, add: “In 26.11, the build also prints two `evaluation warning:`
  lines (`stdenv.isLinux` and `stdenv.isDarwin` are deprecated). They come
  from the dependencies of lanzaboote v1.1.0, not from your repository,
  and will come back at every rebuild of the workstation: they ask nothing
  of you.”

Reasons: the ZFS switch in 26.11; nixpkgs 26.11 deprecates `stdenv.isLinux`
and `stdenv.isDarwin`, which the dependencies of lanzaboote v1.1.0 (crane,
rust-overlay) still use.
