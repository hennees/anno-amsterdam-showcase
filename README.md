# Anno Amsterdam

An AR tourism app for Amsterdam's historic architecture. Hold up your phone,
let the camera recognise a building, and its year, name and history appear over
the street in front of you.

Commissioned by heritage advocates **Lyn Erisman** and **Pieter Both** for the
city's 750th anniversary. Team project during my exchange semester in Mobile
Development at Hogeschool Inholland, Haarlem, 2023 to 2024.

**Description only, no source.** The work was done for an external client and
the project continues under other maintainers, so the code is not mine to
publish.

<p align="center">
  <img src="docs/screenshots/01.png" width="220">
  <img src="docs/screenshots/02.png" width="220">
  <img src="docs/screenshots/03.png" width="220">
  <img src="docs/screenshots/04.png" width="220">
</p>

## What I worked on

The frontend, natively on both platforms: **Kotlin** for Android, **Swift** for
iOS. Two codebases, one design.

**Map-first browsing.** The map is the home screen, not a feature buried in a
tab. Filtering by century, a list of what is near you, and detail pages holding
photographs, timelines and routes.

**The AR view.** Point the camera at a facade, get the building's year and
history laid over it. This is the part that sells the app in ten seconds and
the part that took longest to make dependable.

**Provenance in the interface.** Heritage photographs arrive with a source, a
copyright holder and a date attached, and all three had to stay visible. That
constraint shaped the gallery more than any aesthetic decision did.

## What I took away

**Scope arrives as intent, not specification.** Lyn and Pieter did not hand us
a feature list. They said they wanted people to notice the buildings they walk
past every day. Turning that into screens, states and edge cases was most of
the work, and it is the part I got better at.

**Two native codebases cost more than they look.** Every feature was designed
once and built twice, and the two builds drifted in small ways that only
surfaced in review. It is a large part of why I reach for Flutter when one team
maintains both platforms.

**AR and location fail in the field, not in the simulator.** Dense-city GPS
drift, changing light on a facade, permission states that flip while the app is
open. None of that shows up at a desk. Walking the streets with a build changed
the design more than any meeting did.

**Someone has to own the content afterwards.** The app is only as true as the
data behind it, and heritage data goes stale. The moderation side was not an
afterthought, it decided whether the thing still works in three years.

This is also the project that pushed me towards UI/UX in the first place.

## Stack

Kotlin, Swift, native map integration on both platforms, AR components, Figma.

## Credits

Commissioned by Lyn Erisman and Pieter Both. Built as a team project at
Hogeschool Inholland, Haarlem.
