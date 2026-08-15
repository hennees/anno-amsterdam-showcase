# Anno Amsterdam

An AR tourism app that opens up Amsterdam's historic architecture. Hold up your
phone, let the camera recognise a building, and its construction year, name and
history appear over the street in front of you.

Built for the city's **750th anniversary**, commissioned by heritage advocates
**Lyn Erisman** and **Pieter Both**. A [Styrialabs](https://styrialabs.com)
project with **[Fabian Greimel](https://styrialabs.com)**, during my exchange
semester in Mobile Development at Hogeschool Inholland, Haarlem.

**[Full project write-up by Fabian →](https://styrialabs.com/2025/04/15/anno-amsterdam-augmented-reality-meets-cultural-heritage/)**

**Description only, no source.** The work was done for an external client and
the project continues under other maintainers, so the code is not mine to
publish.

<p align="center">
  <img src="docs/screenshots/01.png" width="220">
  <img src="docs/screenshots/02.png" width="220">
  <img src="docs/screenshots/03.png" width="220">
  <img src="docs/screenshots/04.png" width="220">
</p>

## The brief

Amsterdam is lined with centuries-old buildings, each holding a story, and
almost all of those stories stay hidden in plain sight. No guidebook covers the
ordinary house you happen to be standing in front of.

Lyn and Pieter wanted an app that surfaces that history where a visitor
actually is, rather than requiring them to know what to look for in advance.
The audience was deliberately mixed: locals, tourists, and the moderators who
would keep the content alive afterwards.

## What it does

- **AR scanner** that recognises a building through the camera and overlays its
  year, name and historical notes, with a link into the full entry
- **Map-first browsing**, filterable by century, with a list of what is nearby
- **Detail pages** carrying images, timelines, routes and audio guides
- **Photo metadata** including source, copyright and date, because heritage
  images come with provenance attached
- **Dutch and English**, built to take more languages
- **Sign-in** via Apple, Google or a classic account
- **A moderation backend** for roughly 50 moderators and 10 administrators:
  stepwise building import, role management, usage statistics, and flags for
  entries that need verification
- **Community submissions**, reviewed by certified users before they go live

## My part

I built the frontend together with **Fabian Greimel**, natively on both
platforms: **Kotlin** for Android, **Swift** for iOS. Map browsing,
location-anchored content, the detail pages and the augmented view that places
historic material against the present-day street.

Working to an external client's requirements was the useful part. Scope arrived
from Lyn and Pieter as intent rather than specification, and turning "we want
people to notice buildings they walk past" into screens, states and edge cases
was most of the job. The Figma designs carried that translation from sketch to
screen.

This is also the project that pushed me towards UI/UX in the first place.

## Stack

Kotlin, Swift, native map integration on both platforms, AR components, Figma.

## What I took away

**Two native codebases cost more than they look.** Every feature was designed
once and built twice, and the two builds drifted in small ways that only
surfaced in review. It is a large part of why I reach for Flutter when a single
team maintains both platforms.

**Location and AR features fail in the field, not in the simulator.** Indoor
accuracy, dense-city GPS drift, changing light on a facade, and permission
states that change while the app runs are all invisible on a desk. Testing on
the actual streets changed the design more than any meeting did.

**Content needs an owner after launch.** The moderation backend was not a
side feature, it was the thing that decides whether the app still holds true
information in three years.

## Credits

Client: Lyn Erisman and Pieter Both ·
Project and write-up: [Fabian Greimel, Styrialabs](https://styrialabs.com) ·
Frontend: Fabian Greimel and Patrick Hennes ·
Academic context: Hogeschool Inholland, Haarlem
