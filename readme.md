# Custom Saber Simulator

An open-source, ultra-accessible virtual soundboard emulation utility for iOS, Android, and Fire OS.

## 1. Project Overview

**Custom Saber Simulator** is a completely free, ad-free, and open-source mobile motion simulator designed for the lightsaber hobbyist and collecting community. 

Unlike standard marketplace applications that rely on hard-coded, proprietary audio assets locked behind paywalls, this application contains **zero built-in sound files**. It acts purely as a universal mobile soundboard player. It allows users to bulk-import their existing, physical sound font collections directly into a virtual hilt engine that maps high-fidelity audio tracks to the mobile device's internal hardware sensors.

This project is built from the ground up around native platform architecture to ensure 100% semantic compatibility with mobile screen readers, completely resolving the broken file-parsing layouts, sandboxing crashes, and unlabelled UI containers that cause legacy proprietary software to read as an "Empty List."

---

## 2. Core Functional Requirements

### 2.1 Universal Soundboard Directory Emulation
The app's file parsing engine recursively deep-scans directories to automatically recognize, map, and play back the standard file-naming conventions and structural layouts of major physical lightsaber soundboard manufacturers, including:
*   **Proffieboard / XenoPixel V3** (Smooth-swing paired tracks, accent swings, distinct clash pools)
*   **Crystal Focus X (CFX) & Golden Harvest v3 (GHv3)**
*   **Verso & Asteria**
*   **Theory Sabers & Fantasy Sabers custom sound configurations**

### 2.2 Direct Hardware USB-C Import Protocol
To accommodate advanced power-users managing large, multi-gigabyte collections (e.g., upwards of 90+ custom fonts), the app bypasses slow local wireless protocols. Users can back up their entire custom library directory onto a standard USB-C flash drive, plug it directly into their mobile phone or tablet, and initiate a one-click automated local library import via native system document pickers.

### 2.3 Low-Latency Motion & Audio Engine
*   **Sensor Integration:** Continuous polling of the device's gyroscope and accelerometer to calculate real-time rotational velocity.
*   **Smooth-Swing Emulation:** Dynamic real-time pitch-shifting and crossfading between pairs of background hums and motion tracks (`swng.wav` / `bgnswing.wav`) based on the speed of physical device movement.
*   **Audio Pool Execution:** Sub-millisecond execution of instant transient interruptions for clash files, ignitions, and retractions without audio popping or software-induced latency.

---

## 3. Strict Accessibility Standards

Because this application is led by a professional Digital Accessibility Auditor, compliance is a non-negotiable architectural pillar. The codebase must strictly adhere to WCAG 2.2 AA and platform accessibility guidelines (Apple Accessibility Pack / Android Accessibility Suite):
*   **Native Control Implementation:** All interactive controls, lists, and sliders must utilize native platform components (e.g., standard semantic elements in React Native or Flutter) rather than custom-drawn visual graphics containers.
*   **Explicit Labeling:** Every button, font slot, and configuration option must maintain unambiguous, programmatic accessibility labels and hints (`accessible={true}`, `accessibilityLabel`, `accessibilityHint`).
*   **Screen Reader Focus Management:** The application must utilize strict focus traps during modal popups and file-picker prompts. Font switches and list updates must immediately expose their state change to the system accessibility API to prevent VoiceOver, TalkBack, or VoiceView from reporting an "Empty List."
*   **Saber Operation Buffers:** The virtual saber play screen must accept broad touch gestures or device-shaking hooks so a blind user can flourish, swing, or clash the virtual blade freely without accidentally triggering native screen reader speech feedback or trapping the touch cursor.

---

## 4. Architecture & Contributor Scope

We are actively recruiting a technical co-creator / lead mobile developer to build out the core cross-platform execution layer. 

### Recommended Stack
*   **Framework:** React Native or Flutter (for true cross-platform deployment to iOS, Android, and Amazon Fire OS devices like the Fire HD 10).
*   **Audio Core:** Native audio wrappers capable of high-frequency manipulation, pitch-shifting, and multi-track looping (e.g., Superpowered SDK, Expo Audio primitives, or low-level OpenSL ES / AudioUnit bindings).

### Division of Labor
*   **Lead Accessibility Developer:** Responsible for the core audio pooling loops, file system parsing matrix, and sensor hooks.
*   **Product Owner & Lead QA (Andrew):** Providing comprehensive accessibility wireframes, handling strict compliance auditing, testing builds across native hardware (including iOS and Fire OS tablet environments), ensuring hobby-standard audio compliance (44.1 kHz, 16-bit Mono WAV parsing), and organizing initial system test packs.

---

## 5. Legally Safe & Open-Source

By keeping the application completely empty of audio files upon installation, the software operates purely as a media player utility. It completely bypasses corporate trademark issues, ensuring the project remains 100% legally compliant, safe to host openly on GitHub, and eligible for distribution on major app storefronts.

Join us in building the first truly open, accessible, and community-driven virtual saber engine in galactic history. Turn the repository clock over, check out the issue tracker, and let's build a masterpiece.