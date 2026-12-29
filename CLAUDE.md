# oxdesk — entry point for agents

An open source product for driving several computers on one LAN from one
panel: switching keyboard and mouse between machines, our own remote
screen, clipboard and files. It started as "a Logitech Flow that works on
Linux" and grew.

The reference deployment is three machines — Ubuntu, Windows and a Mac —
and that is where every measurement in these specs was taken. It is a
reference, not an assumption: anything that works only on those three is a
bug, and anything that names them is a defect; specs use the stable aliases
([`.claude/rules/no-personal-data.md`](.claude/rules/no-personal-data.md)).

**This repository is public** (since 2026-11-15). [`specs/018`](specs/018-open-source.md)
is the record of how it got there: what the pre-publish audit found, in
what order the work happened, and the argument against each part of it. Three rules come
from it and apply to every change from now on — no personal data, no
secrets in source, English only.

| Directory | Contents | When to read it |
|---|---|---|
| [`.claude/rules/`](.claude/rules/) | Inviolable rules — traps that have already cost time | Before touching any machine |
| [`.claude/skills/`](.claude/skills/) | Procedures — recipes that worked | When the task is "how do I do X again" |
| [`docs/`](docs/) | Domain knowledge with [[wikilinks]] | To understand how the pieces fit together |
| [`specs/`](specs/) | Specifications, from `000-overview` to `027-disk-space` | To understand *why* the system is the way it is |
| [`README.md`](README.md) | The product's front door: what it is, what it needs, how to install | Before changing anything a newcomer reads first |
| [`THIRD-PARTY.md`](THIRD-PARTY.md) | What else is inside what we distribute, and under which terms | Before adding a dependency that ships in a package |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | The inbound licence grant, the hardware a patch needs, how we work | Before accepting or writing a contribution |
| [`SECURITY.md`](SECURITY.md) | What is in scope, what is not, where the keys live | Before reporting or triaging a vulnerability |

## Rules (executive summary)

1. [Each machine has its own config, and nothing syncs](.claude/rules/config-per-machine.md)
2. [Restarting the agent: the process name is not the binary name](.claude/rules/restart-the-agent.md)
3. [Remote PowerShell: always `-EncodedCommand` from a file](.claude/rules/remote-powershell.md)
4. [`E_ACCESSDENIED` in DXGI: four causes, and the most common is the screensaver](.claude/rules/windows-locked-screen.md)
5. [Windows without a mouse has no cursor, and drawing it in the stream doesn't help whoever looks at the monitor](.claude/rules/cursor-without-mouse.md)
6. [What depends on the graphical session is not born over SSH](.claude/rules/graphical-session.md)
7. [Sent is not arrived; a check that measured nothing passes; a number nobody prints, nobody checks](.claude/rules/verify-what-arrived.md)
8. [Capture pixel ≠ injection point](.claude/rules/coordinate-spaces.md)
9. [Code for another OS compiles here — switch the `cfg` and check](.claude/rules/check-the-other-cfg.md)
10. [One supervisor per daemon — and never the GUI](.claude/rules/one-supervisor-per-daemon.md)
11. [Nothing in the tree identifies a person, a machine or a household](.claude/rules/no-personal-data.md)
12. [No credential and no authorized identity lives in source](.claude/rules/no-secrets-in-source.md)
13. [Every word a contributor reads is English](.claude/rules/english-only.md)
14. [Uploading to Windows: one cause can look like three failures](.claude/rules/windows-uploads.md)

## Skills (procedures)

- [Deploy to the three machines](.claude/skills/deploy.md)
- [Change config on the three machines](.claude/skills/change-config-on-all-three.md)
- [Grant access to the input devices (KVM)](.claude/skills/grant-input-access.md)
- [Test the screen host with the screen off](.claude/skills/test-with-screen-off.md)
- [Clipboard between the machines](.claude/skills/clipboard.md)
- [Verify screen, mouse and keyboard on the Mac](.claude/skills/verify-the-mac.md)
- [Configure a machine (setup wizard)](.claude/skills/configure-a-machine.md)
- [Reach the machines outside the LAN](specs/012-outside-the-lan.md)
- [Enable and operate automatic updates (OTA)](.claude/skills/enable-ota.md)
- [Audit a repository before making it public](.claude/skills/audit-before-publishing.md)

## Docs

- [[docs/index]] — index
- [[docs/new-computer]] — bringing a machine in without relying on memory
- [[docs/screen-paths]] — who captures, encodes and decodes on each pair

## The components

| Dir | What |
|---|---|
| [`oxdesk/`](oxdesk/) | Control plane in Rust: API, panel, machine switching, probes |
| [`stream/`](stream/) | Remote screen and KVM: capture, NVENC/NVDEC, QUIC, input |
| [`hidpp/`](hidpp/) | HID++ 2.0 over raw HID — Easy-Switch channel switching |
| [`gui/`](gui/) | Electron shell: window and tray. **No logic** |
| [`agent/`](agent/) | Windows side: CLI over SSH |
| [`ota/`](ota/) | `oxdesk-ota`: downloads the Release, verifies, signs, swaps and rolls back |

## Decisions not to be undone without justification

**Deskflow and Solaar are gone.** Machine switching is physical (HID++
0x1814) and edge detection is ours. Solaar competed for the same
receiver.

**Never write an IP in config.** The Windows IP changed once and broke
Deskflow, SSH and the panel all at once. Use mDNS, or the tailnet name on
a machine that leaves the LAN ([`specs/012`](specs/012-outside-the-lan.md)).

**On the Mac, Tailscale is the brew one, never the app.** Its network
extension took down the machine's internet on 2026-11-07.

**RDP and KDE Connect are gone** (2026-11-04). The four screen paths are
ours, and so is the clipboard — through Mutter's private API on Linux,
with SSH as transport. Text only, for now.

**One dongle only.** Two Logitech receivers close together don't work:
the pairing follows the dongle, not the machine. See [`specs/005`](specs/005-input-switch.md).

## Working rules in this repo

1. **Verify, don't assume.** Half the findings here contradict the
   official documentation — and half contradict what this repository
   itself said in the previous commit. GNOME's `InputCapture` exists and
   does **not** work for enabling capture on demand; a "locked screen"
   diagnosis turned out to be a screen that was off; the "faulty" dongle
   is not proven. Test before asserting, and correct what was already
   asserted.
2. **Measure before optimizing, and print what you measured.** Two bugs
   survived for weeks for lack of one log line.
3. **Record the failures, not just the successes.** They are worth more
   than what works, because they keep the same investigation from being
   done twice.
4. **Everything in English** — code, comments, commits, file names, log
   lines, error messages and UI strings
   ([`.claude/rules/english-only`](.claude/rules/english-only.md)). It
   used to be a deliberate mix with the interface in pt-BR, and open
   source removed the premise: a contributor who cannot read a log line
   cannot debug what printed it. The person at the screen still gets
   Portuguese if they want it: the panel and the wizard are **written** in
   English and **shown** in English or Brazilian Portuguese, through one
   catalog, `oxdesk/static/i18n/pt-BR.json`
   ([`specs/022`](specs/022-two-languages.md)). A new visible string gets
   its translation in the same change, or `check.sh` fails.
5. **Minimal telemetry that can be turned off; cloud optional; LAN
   always.** Since 2026-11-07 oxdesk is a product
   ([`specs/017`](specs/017-product.md)): trust comes from each
   machine's key, the server is ours or the user's, and with LAN alone
   everything keeps working. The old trust model is in
   [`specs/008-security.md`](specs/008-security.md).
