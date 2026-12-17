---
title: Arda
description: Medical drone deliveries in The Gambia, with apps for health centers to order supplies, for the hub to fly them, and for the phone that rides on each drone.
year: 2023
company: Lemon.io
role: Android Developer
impact: 4
icon:
  src: ./arda/icon.png
---

Arda is a US-based foundation registered in The Gambia. In 2023, with the Ministry of Health and the Medical Research Council, it ran the country's first medical drone deliveries, a pilot in the West Coast Region; one flight carried supplies from Brikama to the health facility in Gunjur in about fifteen minutes.

## What I did

From October 2022 to September 2023 I worked remotely on Arda's Android apps through Lemon.io, in a small team, before, during and after the pilot.

- **The hub's flight screen.** Redesigned it with the drone's route, progress and time left, and the safety checks a drone has to pass before it takes off.
- **Requests.** Made the hub's list of pending requests update on its own, and fixed request history and flight plans in the health center and hub apps.
- **One project.** After the pilot, brought the three apps together into one codebase, and added a new preflight checklist, warnings when the network drops and a mode that keeps the drone's phone awake.

## The platform

- **Arda Request.** A health center signs in, picks an item and the number of units, and sends the request to its distribution hub. It follows the drone on a map with the time until arrival, then confirms the delivery or reports it missing.
- **Arda Deliver.** The hub sees pending requests and accepts or rejects them, picks a drone and goes through the preflight checks, then watches the flight with buttons to bring the drone back or shut it down.
- **Onboard controller.** An Android phone on each drone, wired to its flight controller, that takes commands from the hub and reports where the drone is over the mobile network. A short step-by-step guide walks through setting it up.
