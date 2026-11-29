# IceTome decision log

IceTome is the IceSuite fork of Grimmory that adds a theme engine, aiming for parity with IceRom's. This folder,
`icetome/`, holds the fork's own files. Everything outside it is Grimmory's and comes from upstream, so upstream
adoption never touches this log.

Newest first. Each entry gives the date, the decision, and why.

## 2026-11-29: the theme engine plan

Written for the IceSuite 2027 master plan (Phase 4b). The engine follows IceRom 3.0.0 on the same receiver, aiming
for parity around 5 February 2027.

- **Grimmory's palettes become packs.** Each palette becomes a built-in IceTheme pack, generated from Grimmory's
  palette file so the packs regenerate when upstream changes it. *Custom* stays as an accent picker on top of any
  pack. *Why:* one way to theme the app, without losing a choice users already have.
- **Packs style the app only.** The reader's page themes stay Grimmory's; accessibility packs also reach the reader's
  controls. *Why:* page themes are a reading setting, not branding, and the controls must stay usable.
- **Every user picks, as today; admins can turn personal choice off for a role.** The pick syncs through Grimmory's
  own user-preference API. *Why:* Grimmory already lets every user choose, and removing that would be a regression.
- **Releases follow IceRom's scheme.** Image `ghcr.io/stealthx3/icetome`, versions
  `<major>.<feature>.<fix>-<Grimmory version>`, starting at 1.0.0.

## Decided earlier

- **2026-11-28 · Automatic upstream adoption.** icesuite-forkkit adopts each Grimmory release automatically when the
  checks, including the theme tests, pass. *Why:* Grimmory moves fast; the patches stay few and fail loudly, and
  most of the engine is new files rather than edits.
- **The engine runs on IceTheme's web receiver with an IceTome profile** (IceTheme's decision 9). *Why:* the same
  packs work in IceRom and IceTome.
- **Parity with IceRom is the goal.**
