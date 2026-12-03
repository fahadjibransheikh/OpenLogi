---
title: ring-buzz buzzing on every cursor move
author: Fahad
date: 2026-12-03
branch: contrib/droppy-ring-haptics
cost: { minutes: 1, tokens: 915 }
id: l-41781fd6
scope: repo
status: active
src: agent
touches:
  - contrib/droppy-ring-haptics/RingBuzz.swift
---

contrib/droppy-ring-haptics/RingBuzz.swift: Droppy's 1 Dec 2026 nightly keeps the Action Ring's window (alpha 0, layer 1000) after the ring closes, so the 'Action Ring' AX element stays readable. Tracker.refreshRing must check axWindowShown (window on screen, matched by frame in CGWindowList), not just that findRing returns an element. Rebuilding via install.sh changes the ad-hoc cdhash: toggling the old Accessibility entry does nothing and tccutil can't reset a bare binary; remove the entry and add the binary again.
