# Aankh — Product Spec

## Problem
Looking at a screen from too close strains the eyes and the neck. Most people do not notice they have leaned in.

## Goal
A small, battery-friendly app that warns the user when their face is closer than a safe distance.

## How distance is measured
- Front camera frames are analysed on-device with ML Kit Face Detection.
- Distance is estimated from the face's bounding box width: a bigger face means a closer face.
- Each device has a different camera, so the first run has a 5-second calibration: hold the phone at arm's length.
- A reading counts only if it stays under the limit for 2 seconds, so a passing hand does not trigger a warning.

## Core features (v1)
1. Live distance check while the app is on screen
2. Warning overlay + gentle beep when too close
3. Adjustable limit: 25 cm to 60 cm (default 35 cm)
4. 20-20-20 break reminder
5. Daily summary: minutes watched, number of warnings
6. All settings local, no account, no internet needed

## Privacy
- Camera frames are processed in memory and dropped immediately.
- No video, photo or face data is stored or sent anywhere.

## Platforms
- Android first (Play Store)
- Laptop second (Windows, macOS, Linux)
- iOS: dropped from scope
