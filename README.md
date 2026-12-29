# GigaCHAD Chess · 1.1 (2)

A landscape iPhone chess game for two people sharing one device. Swift, UIKit, MetalKit and custom Metal shaders. iOS 16 or later. All geometry ships inside the app. No accounts, audio, network access or external runtime packages.

## Running on iPhone

Open GigaCHAD.xcodeproj with Xcode 16 or newer on a Mac. Select the GigaCHAD scheme and your phone, choose a development team under Signing & Capabilities, and run. Change the bundle identifier if it is already taken.

For the unsigned build, run `bash build.sh` from this folder on macOS with Xcode selected and the iOS SDK and Metal toolchain installed. This runs the Swift checks before building and packaging build/GigaCHAD-unsigned.ipa. Sign it before installing. This repository contains the complete Xcode project in GigaCHAD-Chess-2.zip. Extract it to edit locally. The repository workflow extracts the verified archive and builds it automatically. Start GigaCHAD iOS manually when needed. Download the GigaCHAD-unsigned artifact from the completed run.

## Controls

- Each turn starts with a slow pan across the active side from the center aisle. Drag to move the lens and tap a piece. Swipe during the portrait to reach pieces hidden behind others.
- The portrait includes a read-only preview. Gold shows the selected piece, cyan a move, and red a capture. The diagram ignores taps and drags. It disappears automatically after 2.35 seconds. Tap outside it to lift early.
- Wait for the low angled view to settle. Tap the destination on the 3D board. The small floating rings remain visible if another piece blocks your view. Drag to orbit, tap a friendly piece to change selection, or use the back arrow to return to the lineup.
- The tracking camera follows moves and captures. Try e2–e4, d7–d5, e4×d5. Fallen pieces are scenery and never affect legality. Use the circular arrow to restart.

## Implementation and checks

Game/Chess.swift implements move legality, king safety, castling, en passant, promotion, mate, stalemate and common insufficient-material draws. Repetition at three occurrences and the fifty-move rule are automatic house rules. A match lives in memory. There is no computer opponent.

Game/Dynamics.swift uses a timed tip and a planar capsule contact solver with drag, spin and board limits. Dense piles may overlap. Game/App.swift controls the cameras and touch rays. Game/Renderer.swift and Game/Light.metal draw the meshes, contact shading, rim lights, and mip-based glow. Tools/sculpt.py optionally regenerates Game/Sculpt.bin using Python 3 and NumPy.

Tests/main.swift includes camera framing, preview orientation, initial-position move counts through depth four, special moves, mate and a topple-and-push check. The project was syntax-parsed and the meshes were checked and previewed separately in a non-Apple environment. The Swift checks, iPhone build and Metal runtime still need validation on macOS and iPhone.
