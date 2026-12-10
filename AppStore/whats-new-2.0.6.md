# JellyGoose 2.0.6 — App Store copy (iPhone and iPad only)

A fix release on top of 2.0.5, build 113, prepared 2026-12-10. It carries the fix
for issue #28 (#29): on iPhone and iPad the app closed a second after every launch
while the server was out of reach (offline, airplane mode, away from home with
downloads). Just after launch the system asks the app's Siri queries for their
suggestions, and the music one handed back a network error that can't be sent
to the system, so the system stopped the app.

Apple TV and Mac stay on 2.0.5: nothing in their builds changed since. (#27, the
car screen's Search player, is in the iPhone build too, but the car screen is only
reachable in a developer's own car build, never the App Store one.)

The app's What's New card shows 2.0's on 2.0.6 (`WhatsNew.version` maps 2.0.6 to 2.0),
so someone coming straight from 1.8.1 still sees it, and no one sees it twice.

Description, promotional text, keywords, screenshots and review notes: 2.0.5's,
unchanged (App Store Connect carries all but the promotional text to a new version,
so that is copied from 2.0.5; What's New is set).

## iPhone and iPad — What's New

```
• Fixed: JellyGoose closed a second after opening whenever your server was out of reach, as on a plane with downloads to watch. It now stays open
```
