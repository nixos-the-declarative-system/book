# Errata

Corrections to the book *NixOS: The Declarative System* as printed, written
and checked on NixOS 26.05. They apply to every reader, whatever your
version.

Each entry gives the page, the section, the printed text and the text to
read instead, then the reason for the correction. The entries follow the
order of the pages. Their number is the order in which they were found,
shared with the French edition, and other documents cite them by it, such
as the 26.11 command sheets of the
[snippets](https://github.com/nixos-the-declarative-system/snippets/tree/nixos-26.11)
repository. A missing number is a correction that only concerns the French
edition.

## E4 — ch. 10, stage 2 and the init

Chapter 10, “The Boot: Where Everything Comes Together”.

- p. 63, section “The standard sequence, and where NixOS steps in”, for
  “The init that gets launched belongs to a generation, and its first step
  is _activation_”, read “The init that gets launched belongs to a
  generation, and _activation_ comes just before it”.
- p. 64, map of the insertions, for “Stage 2: the generation's init runs
  the activation”, read “Stage 2: before init, stage 1 runs the
  generation's activation”.
- p. 64, section “It starts at the menu”, for “Above all, `init=`: the
  entry script of a generation”, read “Above all, `init=`: the entry point
  of a generation”.
- p. 66, section “Stage 2: activation, explained at last”, for “Stage 1
  then steps aside by running the famous `init=` from the command line: the
  generation's entry script. That is *stage 2*, and it is short. At its
  heart is a step this book has owed you since the first chapter of this
  part: *activation*.”, read “Before stepping aside, stage 1 hands over to
  the generation named by the famous `init=` on the command line. That is
  *stage 2*, and it is short: on the mounted root, stage 1 runs the
  generation's `prepare-root` script, at whose heart is a step this book has
  owed you since the first chapter of this part: *activation*. Then it
  switches to the real root and launches `init`.”
- p. 66, for “`init` (stage 2 itself)”, read “`init` (a copy of the
  generation's systemd, the future PID 1), `prepare-root` (the stage 2
  script)”.
- p. 66, for “and it does exactly three kinds of things:”, read “and it
  does exactly two kinds of things before the handover:”.
- p. 66, for “Then it *hands over*: it `exec`s the generation's systemd,
  which becomes PID 1 and starts units”, read “Finally, the *handover*:
  stage 1 switches to the real root and launches `init`, the generation's
  systemd, which becomes PID 1 and starts units”.
- p. 67, sequence “The handover, from the loader to systemd”: the
  “Stage 2” column is the generation's `prepare-root` script, run by
  stage 1. For “exec init=/nix/store/…-nixos-system-…/init”, read “runs
  prepare-root of the generation named by init=”; for “exec systemd” (from
  Stage 2 to systemd), read “switches root, launches init, its systemd”
  (from Stage 1 to systemd).
- p. 409, Glossary, entry “Activation”, for “at boot (stage 2)”, read “at
  boot (run by stage 1, just before systemd)”.

Reason: since NixOS 26.05, the initrd is a miniature systemd (p. 65). It
runs activation through the generation's `prepare-root` script, then
starts `init`, a copy of the generation's systemd. The listing on p. 66
already shows it (`prepare-root`), and `journalctl -b` tells the story:
`initrd-nixos-activation`, `running activation script...`, `Switching
root.`

## E8 — ch. 16, the software center

Chapter 16, “The Desktop”, section “The desktop in five
lines”.

- p. 125, for “The software center, however, will remain a shop window,
  because installing with one click would mean reopening the service door
  sealed in the previous chapter.”, read “You will not find a software
  center, however: the GNOME module installs one only alongside Flatpak, and
  installing with one click would mean reopening the service door sealed in
  the previous chapter.”

Reason: NixOS's GNOME module installs the software center
(`gnome-software`) only when Flatpak is enabled; the workstation has none.

## E9 — ch. 17, the `switch` that does not undo the drift

Chapter 17, “Home Manager”, section “The desktop
settings, at last”.

- p. 144, for “But at every `switch`, Home Manager writes your declared
  values back into it. The database can drift, and the description brings
  it back. That is exactly how `/etc` has worked since the chapter on the
  boot.”, read “But at every boot, and at every `switch` that changes your
  space, Home Manager writes your declared values back into it. The database
  can drift, and the description brings it back. (A `switch` that changes
  nothing in `home.nix` does not restart Home Manager, and the drift stays
  until the next boot.) That is how `/etc` has worked since the chapter on
  the boot.”

Reason: the Home Manager service runs only at boot and when its generation
changes; a `switch` that leaves `home.nix` untouched does not restart it,
and the drift stays.

## E10 — ch. 19, three clarifications on the migration

Chapter 19, “Flakes: The Migration”.

- p. 160, section “The migration, step by step”, step “Check the result”,
  for “Look instead at what did _not_ change: the same building blocks, the
  same modules, the same kernel on both lines of the logbook. You have just
  replaced the foundations of a house while people were living in it, and
  the only sign of the work is the new label on the mailbox.”, read “Look
  instead at what did _not_ change: the same modules, the same kernel on
  both lines of the logbook, and almost the same building blocks. You have
  just replaced the foundations of a house while people were living in it,
  and the new label on the mailbox is not the only sign of the work: a
  service has left without a sound. `command-not-found`, which suggests a
  package when a command is missing, relies on a database,
  `programs.sqlite`, that the channel's archive contained and that the
  flake's source, fetched from GitHub, lacks. Without that database, the
  module turns itself off, and an unknown command no longer gets a
  suggestion.”
- p. 162, section “The generation that knows where it comes from”, for
  “That is the price: a rebuild at every commit, a short one (only the
  system's own derivation, nothing to download or compile).”, read “That is
  the price: a rebuild at every commit, a short one, with nothing to
  download or compile. It touches a little more than that string, though: the
  revision also goes into the small `nixos-version` command, which recites
  it, and so into the system's assembly (`system-path`) and what depends on
  it, fewer than twenty derivations; `polkit` and `accounts-daemon`, which
  follow that assembly, restart along the way.”
- p. 167, box “`nixos-hardware` plugs in like Home Manager”, for “and nix
  reminds you at the trial: `function 'outputs' called with unexpected
  argument 'nixos-hardware'`”, read “and nix reminds you at the trial:
  `undefined variable 'nixos-hardware'`, the name the module list uses and
  no argument has bound”.

Reason: the nixpkgs source a flake serves, a GitHub archive, lacks the
channel archive's `programs.sqlite` database, without which the
`command-not-found` module stays off; the recorded revision goes into the
`nixos-version` command, on which the system's assembly depends; a name used
without being bound is rejected as soon as the file is read, before any
function is called.

## E11 — ch. 22, putting the encrypted copy to the test

Chapter 22, “Secrets”, box “Protect `keys.txt` with a
passphrase”.

- p. 205, for “`SOPS_AGE_KEY_FILE=keys.age sops decrypt
  /etc/nixos/secrets/workshop.yaml > /dev/null` puts the copy to the test.
  The variable tells sops which identity to use, sops asks for the
  passphrase, and it stays silent if the vault opens.”, read “`age -d
  keys.age | cmp - keys.txt` puts the copy to the test. age asks for the
  passphrase, decrypts the copy and compares it with the original, then
  stays silent if the two are identical.”

Reason: sops also reads `~/.config/sops/age/keys.txt`, alongside the
identity the variable names. The vault therefore opens with the original,
without asking for the passphrase, and a botched copy would pass the test
before the next step replaced the original with it.

## E12 — ch. 24, the test restarts `nix-daemon`

Chapter 24, “The Private Forge”, section “A declared
forge”.

- p. 235, for “Along the way, watch the switch restart `nix-daemon`”, read
  “Along the way, watch the test restart `nix-daemon`”.

Reason: the test applies the trust and restarts the daemon; the `switch`
that follows installs the same configuration and has nothing left to
restart.

## E14 — ch. 26, the network cycle and nixos-anywhere's last message

Chapter 26, “Provisioning from Scratch: disko and
nixos-anywhere”.

- p. 272, section “A single command”, note “Two messages that are not what
  they seem”, for “So it waits for a machine to come back, and the machine
  does not come back.”, read “That refusal is in fact the signal it is
  watching for: “Waiting for the machine to become unreachable” waits for
  the machine to go down, not to come back, and the tool concludes at once
  with `### Done!`. The machine itself does not come back: flagged as single
  use, it has shut down instead of rebooting.”
- p. 272, section “The server at the end of the world”, the two blocks
  (`host$ virsh net-edit default`, then the `<host …/>` line) and the
  sentence “Slip it into the `<dhcp>` block, then cycle the network
  (`virsh net-destroy default && virsh net-start default`) before switching
  the VM on.” read:

  ```
  host$ virsh net-update default add ip-dhcp-host \
      "<host mac='52:54:00:…' name='granite' ip='192.168.122.62'/>" \
      --live --config
  ```

  “Run it before switching the VM on. The reservation goes into the running
  network (`--live`) and into its configuration (`--config`) without
  restarting it. Cycling the network would cut off every running VM, the
  workshop included, because libvirt does not plug their interfaces back in;
  only a full stop of each one (`virsh shutdown`, then `virsh start`, not a
  mere `reboot`) would reconnect them.”

Reason: after the reboot it orders, nixos-anywhere only waits for the
machine to go down, and the `Connection refused` ends its work. Cycling the
network unplugs the running VMs from the bridge, and libvirt does not plug
them back in; `net-update` adds the reservation without cutting anything
off.

## E15 — ch. 27, the dead machine's address and the reloaded databases

Chapter 27, “Rebuilding from Scratch”, section “The
rebirth”; Appendix G.

- p. 295, the two blocks (`host$ virsh net-edit default`, then the
  `<host …/>` line) read:

  ```
  host$ virsh net-update default add ip-dhcp-host \
      "<host mac='52:54:00:…' name='showcase' ip='192.168.122.97'/>" \
      --live --config
  ```

- p. 295, for “Cycle the network (`virsh net-destroy default && virsh
  net-start default`), and the replacement will answer at the dead machine's
  address.”, read “The reservation goes into the running network without a
  network cycle, which would cut off the workshop and granite (see the
  erratum for the previous chapter), and the replacement will answer at the
  dead machine's address.”
- p. 295, before “Boot it from the ISO”, add:

  “One timing detail before you start: the dead machine did not give its
  address back when it shut down. dnsmasq, libvirt's DHCP server, keeps it
  for the length of its lease, an hour at most, and hands it to no one
  else, reservation or not. If you go straight on without waiting, check:

  ```
  host$ virsh net-dhcp-leases default
  ```

  As long as a line shows `192.168.122.97` under the dead machine's name,
  release the lease on its behalf with the tool dnsmasq provides for that
  purpose, `dhcp_release`; depending on your distribution, it comes with the
  `dnsmasq` package or is added by a `dnsmasq-utils` package. Give it the
  `default` network's interface, the address, and the dead machine's MAC as
  that line shows it:

  ```
  host$ sudo dhcp_release virbr0 192.168.122.97 52:54:00:…
  ```

  The command prints nothing; the line leaves the list, and the address
  waits for the replacement. Without the tool, all that remains is to wait
  for the lease to run out, an hour at most.”
- p. 297, after the reload block, add: “Each reload opens with an error,
  `ERROR: database "forgejo" already exists`, then `"camille"`, and it is
  harmless. The backup module dumps with `pg_dump -C`, so each dump carries
  the creation of its database, which runs into the one that already
  exists; psql carries on, connects to it, and restores everything.”
- p. 465, Appendix G, section “The showcase moves in, and its forge with
  it”, after the reload block, add: “Both open with `ERROR: database "…"
  already exists`, as in the exercise. It is harmless: psql carries on and
  restores everything.”

Reason: dnsmasq keeps a switched-off machine's address for the length of
its lease and does not serve the replacement's reservation before then;
cycling the network releases nothing and cuts off the running VMs. The
dumps made by `services.postgresqlBackup` recreate their database
(`pg_dump -C`): the error is expected and the restore is complete.

## E1 — ch. 28, the list nix-ld serves

Chapter 28, “Binaries from
Elsewhere”, section “Binaries that arrive on their own: nix-ld”.

- p. 315, after the `/etc/nixos/machines/workshop/configuration.nix` block,
  add: “The module does not start from scratch. On its own, it already
  serves a base of fourteen libraries, the ones systemd and Nix need (zlib,
  zstd, `stdenv.cc.cc`, curl, openssl, acl, attr…), and your list is added
  on top. The three lines of the kit are already in that base: they record
  what you expect from the doorman, and they mark the place where the next
  ones will go.”
- p. 316, for “and hands it the list of libraries you have just written”,
  read “and hands it its list: the module's base plus yours”.
- p. 316, for “but what it serves is a list declared in your repository,
  versioned and reviewed”, read “but what it serves is a declared list,
  versioned with the system: the base comes from the module at your nixpkgs
  pin, the additions from your repository”.
- p. 316, box “For the curious: where the doorman reads its list”, for “the
  real loader and your list, merged”, read “the real loader and the list,
  base and additions merged”.

Reason: the nix-ld module declares a base list of its own; list options
concatenate, so the reader's list is added to it rather than replacing it.

## E2 — ch. 28, the weight of `fhs`

Chapter 28, section “buildFHSEnv: the
whole world, rented”.

- p. 317, for “Stage, try, and keep an eye on the download. Renting an
  entire world comes to nearly two hundred and fifty megabytes, pinned and
  shared like everything else”, read “Stage, try, and keep an eye on what
  lands in the store. Once unpacked, renting an entire world comes to nearly
  two hundred and fifty megabytes (far less to download, compressed), pinned
  and shared like everything else”.

Reason: two hundred and fifty megabytes is the unpacked size in the store;
the compressed download is far smaller.

## E7 — ch. 30, the witness waits for its address

Chapter 30, “Testing Your
Configuration”, section “Several machines in the same test”.

- p. 336, in the `tests/web-network-access.nix` file, after the line
  `closed.wait_for_unit("nginx.service")`, add the line:

  ```python
      witness.wait_for_unit("network-addresses-eth1.service")
  ```

- p. 336, after “Three machines face each other: two showcases (one with the
  switch on, the other left at its default) and a witness knocking on both
  doors.”, add: “Each waits until it is ready: the showcases for their nginx,
  the witness for the unit that gives it an address on the test network,
  `network-addresses-eth1.service`. Without that line, the witness could
  knock before it has an address, and the test would fail at random.”

Reason: without that line, the test can fail at random with `curl: (7)`,
because the witness has no address yet, on the workstation as on the
Appendix F runner. Waiting for `multi-user.target` would not be enough: no
target waits for that address.

## E16 — ch. 31, the weight of the tooling

Chapter 31, “Images and Containers”, section “The pocket
VM”.

- p. 347, for “and the workshop starts by fetching the tooling it lacks,
  QEMU first and foremost, a few hundred megabytes, once and for all.”, read
  “and the workshop starts by fetching the tooling it lacks, QEMU first and
  foremost: a few tens of megabytes to download, a few hundred once unpacked
  in the store, once and for all.”

Reason: as with erratum E2, the hundreds of megabytes are the unpacked size
in the store; the compressed download is far smaller.

## E5 — Appendix G, the copy that comes down from the workshop

Appendix G, “The
Workstation on Real Hardware”, section “The stick in the drawer”.

- p. 433, for “The file arrives marked as it was in the store, read-only
  (`r--r--r--`): the store's label has traveled with it. Nothing about that
  gets in the way of what follows, which will only read it. But the label
  has a consequence, and you may have just run into it:”, read “The file
  most likely arrives writable for you (`rw-r--r--`): since OpenSSH 9.0,
  `scp` adds that permission to the copy it pulls (it used to keep the
  store's `r--r--r--`). Nothing about that gets in the way of what follows,
  which will only read it. But a push does keep the store's label, and you
  may have just run into the consequence:”.
- p. 433, for “Born read-only too, it does not let itself be overwritten”,
  read “Pushed from the workshop, it was born read-only, as in the store,
  and does not let itself be overwritten”.

Reason: since OpenSSH 9.0, `scp` opens the copy it receives with its
owner's write permission; a push sends the file's mode along, so the
read-only file is the ISO pushed in “Images and Containers”.
