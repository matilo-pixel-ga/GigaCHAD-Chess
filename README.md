# GigaCHAD Chess

A landscape iPhone chess game for two people sharing one device. Swift, UIKit, MetalKit and custom Metal shaders. iOS 16 or later. All geometry ships inside the app. No accounts, audio, network access or external runtime packages.

## Running on iPhone

Open GigaCHAD.xcodeproj with Xcode 16 or newer on a Mac. Select the GigaCHAD scheme and your phone, choose a development team under Signing & Capabilities, and run. Change the bundle identifier if it is already taken.

For the unsigned build, run `bash build.sh` from this folder on macOS with Xcode selected and the iOS SDK and Metal toolchain installed. This runs the Swift checks before building and packaging build/GigaCHAD-unsigned.ipa. Sign it before installing. This repository contains the complete Xcode project in GigaCHAD-Chess.zip. Extract it to edit locally. The repository workflow extracts the verified archive and builds it automatically. Start GigaCHAD iOS manually when needed. Download the GigaCHAD-unsigned artifact from the completed run.

## Controls

- Tap to skip the opening pan. Swipe left or right to cycle through the current side, including blocked pieces. Each portrait shows the piece, square and number of legal moves.
- Wait 2.35 seconds or tap to lift the camera. Tap a friendly piece to inspect it. Gold marks the selected square, blue marks a move, and red marks a capture. Tap the tile at the base of a target.
- Players alternate automatically. The camera turns to the next player's side. Use the circular arrow to restart.
- Try e2–e4, d7–d5, e4×d5 to see a capture. Fallen pieces are scenery and never affect legal moves.

## Implementation and checks

Game/Chess.swift implements move legality, king safety, castling, en passant, promotion, mate, stalemate and common insufficient-material draws. Repetition at three occurrences and the fifty-move rule are automatic house rules. A match lives in memory. There is no computer opponent.

Game/Dynamics.swift uses a timed tip and a planar capsule contact solver with drag, spin and board limits. Dense piles may overlap. Game/App.swift controls the cameras and touch rays. Game/Renderer.swift and Game/Light.metal draw the meshes, contact shading, rim lights, and mip-based glow. Tools/sculpt.py optionally regenerates Game/Sculpt.bin using Python 3 and NumPy.

Tests/main.swift includes initial-position move counts through depth four, special moves, mate and a topple-and-push check. The project was syntax-parsed and the meshes were checked and previewed separately in a non-Apple environment. The Swift checks, iPhone build and Metal runtime still need validation on macOS and iPhone.
