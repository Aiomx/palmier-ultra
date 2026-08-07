# Sparkle Key Rotation and Orion Release Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Replace the upstream Sparkle signing key, rebuild and notarize the P0 application and DMG, publish the signed update, and advertise `orion-0.7.2` through the owned appcast.

**Architecture:** Generate a new Sparkle Ed25519 key in a dedicated macOS Keychain account. Embed only its public key in the app; keep the private key local and use it to sign the final stapled DMG and appcast metadata. Rebuild the app before notarization, staple the accepted app, create and notarize the final DMG, then update the appcast and GitHub Release asset.

**Tech Stack:** SwiftPM, SwiftUI/AppKit, Sparkle, Developer ID codesign, Apple notarytool/stapler, GitHub CLI.

---

### Task 1: Rotate Sparkle signing key

**Files:**
- Modify: `Sources/PalmierPro/Resources/Info.plist`

**Step 1:** Generate a new Sparkle key pair under a dedicated Keychain account and record only the public key.

**Step 2:** Replace `SUPublicEDKey` with the new public key.

**Step 3:** Verify the appcast signer account and the embedded public key match.

### Task 2: Build and sign P0

**Files:**
- Build artifact: `.build/P0.app`
- Build artifact: `.build/P0.zip`

**Step 1:** Run the supported non-MLX debug bundle build with the Haokir Developer ID identity.

**Step 2:** Verify the new public key, bundle version, hardened runtime, nested Sparkle signatures, and Developer ID chain.

**Step 3:** Submit the app archive to Apple and wait for `Accepted`.

**Step 4:** Staple and validate the accepted app.

### Task 3: Build and notarize final DMG

**Files:**
- Build artifact: `.build/P0.dmg`

**Step 1:** Create the DMG from the stapled app with the P0 icon and Applications shortcut.

**Step 2:** Developer ID sign the DMG and submit it to Apple.

**Step 3:** Wait for `Accepted`, staple the DMG, and validate the final artifact.

### Task 4: Publish Sparkle update metadata

**Files:**
- Modify: `appcast.xml`

**Step 1:** Sign the final DMG with the new Sparkle private key and capture its signature and byte length.

**Step 2:** Add the `orion-0.7.2` item pointing to the owned GitHub Release asset.

**Step 3:** Verify the appcast enclosure signature with the embedded public key.

### Task 5: Publish and verify

**Files:**
- GitHub Release: `Aiomx/palmier-ultra` tag `orion-0.7.2`

**Step 1:** Commit the public configuration and appcast changes.

**Step 2:** Push the commit and replace the GitHub Release DMG asset.

**Step 3:** Verify the Release asset URL, notarization ticket, and appcast entry.
