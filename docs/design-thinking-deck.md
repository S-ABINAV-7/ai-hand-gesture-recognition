# Design Thinking Summary

## 1. Introduction
Standard cameras and computer vision translate selected hand gestures into readable text and optional speech.

## 2. Problem Identification
Most listeners do not understand sign language, human interpreters are scarce, and public spaces like clinics, transit, and shops create daily communication delays. Design opportunity: build an affordable webcam tool that translates core signs clearly.

## 3. Target Users and Stakeholders
- **Primary users:** deaf and hard-of-hearing people, non-speaking individuals, and family and peers.
- **Ecosystem stakeholders:** educators and staff, healthcare and frontline workers, and assistive technology builders.

## 4. Empathy Study
- User interviews: explore daily friction scenarios and preferred sign vocabularies.
- Contextual observation: study natural signing pace and lighting in public settings.
- Structured surveys: validate privacy expectations, output modes, and regional variations.

## 5. Problem Definition
**How might we** help deaf and non-speaking people communicate selected everyday messages with non-signers using an accessible camera-based tool?

Goals: accessible (standard webcam hardware), privacy-first (local on-device processing), and transparent (clear uncertainty indicators).

## 6. Ideation
| Idea | Concept | Limitation |
|---|---|---|
| 01 | Printed sign cards | Limited to fixed phrases |
| 02 | Mobile dictionary | Manual lookup slows live dialogue |
| 03 | Sensor glove | High hardware cost and wearable bulk |
| 04 (selected) | Camera + AI vision | Contactless recognition on everyday webcams |

## 7. Proposed Solution
A focused prototype that recognizes core everyday hand signs and converts them into clear text with optional voice output.

## 8. System Architecture
Camera input (live RGB stream) → hand tracking (21 key landmarks) → AI classifier (sign matching) → text and voice (instant output).

## 9. Working Principle and Implementation
1. Video capture
2. Hand detection
3. Feature extraction
4. Classification
5. Message output

## 10. Benefits and Societal Impact
- Immediate clarity in conversations across sign-language gaps.
- Runs on standard laptops and webcams with no extra hardware.
- Ethical, private design, co-designed with signers while protecting video privacy.
- Smoother daily interactions in public spaces, awareness of inclusive assistive tools, and a scalable foundation for regional languages.

## 11. Conclusion and Future Scope
The prototype translates core hand gestures into clear text, offering a practical assistive aid for deaf and non-speaking individuals. Future work: expand the sign vocabulary with experts, add multilingual output and natural speech, and move toward continuous real-time sentence translation.
