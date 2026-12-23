# NoPop Lantern Pairs (Android)

A calm lantern-festival tile-matching game for Android: pair up free tiles — a tile is free when its left or right side is open — and light up the whole festival. **18 levels across 3 festivals**, every board guaranteed solvable. Works fully offline.

## The NoPop promise

> **No ads. No popups. Just play.**
> AD-FREE GAMES AND APPS

NoPop games are **free and ad-free** — no ad banners, no popups in the
middle of your game, no accounts, no lives, no energy timers, and no
network needed. They work fully **offline** and never interrupt play to
sell you something. Lantern Pairs is part of the NoPop family of ad-free
games and apps; every NoPop title keeps this promise.

## Features

- **18 levels in 3 festivals** (6 each): First Glow, River Lights and Grand Festival. Boards grow from a gentle 6×4 to a grand 9×6. Finish a level to unlock the next; any unlocked level can be replayed any time.
- **Free-tile matching**: bright tiles are free, dim tiles are blocked. Tap a free tile, then its matching twin — lanterns, moons, koi, blossoms and more.
- **Help when you need it**: **Hint** glows a matching pair, **Shuffle** re-lights the remaining tiles (still guaranteed solvable), and **Undo** brings back your last pair.
- **Stars**: ★ for finishing, up to ★★★ for a speedy, hint-free run. Progress, stars and unlocks are saved on-device.
- **Look & feel**: a glowing night-festival scene, menu and level select with stars and locks, and a small dimmed corner HUD (level, pairs, timer) — no popups in the middle of the screen during play.
- **Touch-first**: big tap targets, haptic feedback, synthesized sounds with a mute toggle. No zoom, no scrolling, no network.

## Build

Requires JDK 17 and Android SDK build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk
./build-apk.sh
```

This produces `build/LanternPairs-v1.0.apk`.

## Install

[⬇ Download LanternPairs-v1.0.apk](https://github.com/minhasar/lantern-pairs-android/releases/download/v1.0/LanternPairs-v1.0.apk)
on your phone and open it. Android may ask you to allow installs from your
browser once. New games and apps are added daily at
[minhasar.github.io/nopop](https://minhasar.github.io/nopop/).

NoPop by Maximozzilla.

## How to play

1. Tap **Play** to continue at your furthest unlocked level, or choose any unlocked level from **Levels**.
2. Tap a **free** (bright) tile, then tap its matching twin to clear the pair.
3. A tile is free when the space to its **left or right** is empty.
4. Use **Hint**, **Shuffle** or **Undo** if you get stuck — there are no lives and no penalties.
5. Clear every pair to light the festival and earn up to ★★★.
