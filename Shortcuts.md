# Shortcuts auto-record

Trailhound starts and stops trips through **Shortcuts Personal Automations**. Apple does not let a third-party app write those automations for you.

**Entry point:** **Pairing** tab → **Auto-start with Shortcuts**. The same sheet opens from onboarding (“Open setup guide”) and Settings. There is no fifth tab and no SwiftData “automation status” entity.

In-app Bluetooth audio-route auto-start was removed. Auto-record relies on Shortcuts.

## Product flow

1. Create a **named Shortcut** per vehicle with **Start trip** + **Vehicle** (e.g. “Start Vespa”). Personal Automations often hide the Vehicle picker if you add Start trip directly.
2. Create a Personal Automation (Bluetooth / CarPlay / Wi‑Fi **connect**) whose action is **Run Shortcut** → that named Shortcut.
3. Use **End trip** on **disconnect**. Turn **Ask Before Running** off for hands-free start/stop.
4. Repeat with a second named Shortcut + automation for another vehicle or trigger.

**Siri (EN):** “Start trip in Trailhound”, “Pause trip in Trailhound” (vehicle-aware phrases when the Shortcut name includes the car)  
**Siri (TR):** matching phrases when Siri language is Turkish

Siri language and system language can differ. Shortcuts list follows system language; voice phrases follow Siri language. A **physical iPhone** is recommended for real automations.

## Pairing wizard (one glass card at a time)

The in-app wizard remembers the trigger and vehicle, shows every Shortcuts step (including Run Shortcut), hands off with `ShortcutsLink`, tests that Trailhound handles an external start, and offers a “not working” checklist.

1. **Trigger** — Bluetooth / CarPlay / Wi‑Fi. CarPlay copy notes wireless vs wired.
2. **Vehicle** — name + avatar. Named Shortcut must include Start trip + Vehicle.
3. **Silent start** — inverted confirm-before-external-start. Location Always uses the existing banner.
4. **Connect** — all seven Shortcuts steps in one card, including Run Shortcut and Ask Before Running.
5. **Disconnect** — four steps; End trip; Ask Before Running off.
6. **Handoff** — open Shortcuts, then “I’ve finished Shortcuts setup”.
7. **Test** — same path as an external Start trip. Proves Trailhound handles the vehicle start. Does **not** prove the car automation fired. A successful test discards the session so empty miles are not saved.
8. **Checklist** — checkable items. Pairing **Not working** opens this page.

Wizard trigger, checklist, and last test live in `UserDefaults` (`shortcuts.setup.*`). Silent start and the recording vehicle live in the App Group. No schema bump.

## Intents

App Intents: **Start trip**, **Pause trip**, **Resume trip**, **End trip**. Start trip requires **Vehicle**. Widget, Live Activity, and deep links use the same recording bridge.

The first manual **Start** in the app shows a one-time **Eyes on the road** reminder: do not use the phone while driving; a passenger uses the map and controls. Shortcut and automation starts record on their own and never show it.

## Related

- Repo wizard: [docs/SHORTCUTS_AUTORECORD.md](https://github.com/nurettinbas/Trailhound/blob/main/docs/SHORTCUTS_AUTORECORD.md)
- Run / Siri: [Setup](Setup)
- Architecture intents: [Architecture](Architecture)
- Vehicle profiles: [Vehicle Care](Vehicle-Care)

## See also

- [Setup](Setup)
- [Architecture](Architecture)
- [Home](Home)
