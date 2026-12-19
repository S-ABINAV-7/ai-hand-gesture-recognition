# ai-hand-gesture-recognition
AI-based hand gesture recognition system that converts everyday sign gestures into text and speech using a webcam
# AI-Based Hand Gesture Recognition System

Bridging everyday communication for deaf and non-speaking communities through real-time computer vision.

## Overview

This project uses a standard webcam and computer vision to recognize selected everyday hand signs and convert them into clear on-screen text, with optional speech output. It is designed to help deaf and non-speaking people communicate basic messages with people who do not know sign language, without requiring any specialized hardware.

## Problem

- **Shared language barrier:** most listeners do not understand sign language.
- **Scarce interpreter access:** human interpreters are often unavailable on demand.
- **Public friction points:** clinics, transit, and shops create daily communication delays.

## Proposed Solution

1. **Capture:** a webcam streams live hand frames.
2. **Recognize:** a vision model classifies the hand geometry.
3. **Display:** the matched message appears as text or is spoken aloud.

## System Architecture

Camera Input → Hand Tracking (21 key landmarks) → AI Classifier (sign matching) → Text & Voice Output

## Working Pipeline

1. Video capture
2. Hand detection
3. Feature extraction (finger joint coordinates)
4. Classification (closest trained sign)
5. Message output (text and speech)

## Design Principles

- **Accessible:** runs on standard webcam hardware.
- **Privacy-first:** local, on-device processing.
- **Transparent:** clear uncertainty indicators for each recognition.

## Target Users

- Deaf and hard-of-hearing people
- Non-speaking individuals
- Family and peers in shared conversations
- Educators and staff, healthcare and frontline workers, and assistive technology builders

## Roadmap

- **Expanded vocabulary:** partner with sign experts on broader sign sets.
- **Multilingual output:** add regional text and natural speech synthesis.
- **Continuous recognition:** move toward real-time sentence translation.

## Team

- Debanshu Saint (26CS056)
- Gowtham S (26CS121)
- Ram Prasath (26CS291)
- Abinav (26CS007)

Design Thinking Project, CSE - B

## License

To be decided.
