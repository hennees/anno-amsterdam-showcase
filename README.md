# Anno Amsterdam

A tourism app that opens up Amsterdam's undocumented historic architecture.
Commissioned client project at Hogeschool Inholland, Haarlem, 2023 to 2024.

**Description only, no source.** The work was done for an external client and
the project continues under other maintainers, so the code is not mine to
publish.

Commissioned by **Lyn Erisman** and **Pieter Both**, who held the brief and
acted as the client throughout.

<p align="center">
  <img src="docs/screenshots/01.png" width="220">
  <img src="docs/screenshots/02.png" width="220">
  <img src="docs/screenshots/03.png" width="220">
  <img src="docs/screenshots/04.png" width="220">
</p>

## The brief

Amsterdam has a great deal of historic building fabric that no guidebook
covers. Lyn Erisman and Pieter Both wanted an app that surfaces it where a
visitor is actually standing, rather than requiring them to know what to look
for in advance.

## My part

I owned the frontend, built natively for both platforms: **Kotlin** for
Android, **Swift** for iOS. Map-based browsing, location-anchored content, and
an augmented view for placing historic material against the present-day
street.

Working to an external client's requirements was the useful part. Scope
arrived from Lyn and Pieter as intent rather than specification, and turning
"we want people to notice buildings they walk past" into screens, states and
edge cases was most of the job.

## Stack

Kotlin, Swift, native map integration on both platforms, AR components.

## What I took away

**Two native codebases cost more than they look.** Every feature was designed
once and built twice, and the two builds drifted in small ways that only
surfaced in review. It is a large part of why I moved towards Flutter for
projects where a single team maintains both platforms.

**Location features fail in the field, not in the simulator.** Indoor
accuracy, dense-city GPS drift and permission states that change while the app
runs are all invisible on a desk. Testing on the actual streets changed the
design more than any meeting did.

## Context

Team project during my exchange semester in Mobile Development at Hogeschool
Inholland. Delivered to Lyn Erisman and Pieter Both, who took the project on
from there.
