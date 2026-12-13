# CrowdIntelligence
### AI-Powered Crowd Monitoring and Predictive Intelligence System

**Understand the Crowd. Predict the Risk. Protect the People.**

CrowdIntelligence is an AI-powered crowd monitoring and decision-support platform designed to improve crowd visibility, identify congestion patterns and support safer crowd management in large public gatherings.

Combining Computer Vision, Object Tracking, Zone Intelligence and Crowd Analytics, the platform helps event organisers understand crowd conditions across different venue zones and make informed operational decisions.

---

## Overview

Large public gatherings such as concerts, religious festivals, sporting events, exhibitions and public celebrations involve constantly changing crowd conditions.

Traditional CCTV surveillance primarily provides visual monitoring, requiring security personnel to manually observe multiple camera feeds.

CrowdIntelligence aims to transform surveillance observations into actionable crowd intelligence through automated person detection, occupancy analysis, congestion monitoring and connected-zone impact assessment.

## Key Features

### 1. Command Centre
- Centralised venue monitoring dashboard.
- Overall crowd occupancy and key performance metrics.
- Overview of venue-wide crowd conditions.

### 2. Zone Intelligence
- Zone-wise population and capacity monitoring.
- Occupancy percentage calculation.
- Classification of zones into Normal, Busy, Crowded and Critical categories.

### 3. Live Camera Intelligence
- YOLO11n-based person detection in uploaded images and videos.
- Bounding-box visualisation and people counting.
- ByteTrack-based tracking across consecutive video frames.
- Movement-related video analytics.

### 4. Prediction & Early Warning
- Occupancy threshold-based classification.
- Short-term linear trend projection.
- Identification of zones experiencing increasing congestion.
- Early warning indicators for organiser attention.

### 5. Crowd Ripple Intelligence
- Connected-zone crowd impact simulation.
- Visualisation of potential congestion effects across neighbouring zones.
- Identification of potentially affected areas.
- Suggested preventive actions.

### 6. Safety Operations & Analytics
- Crowd-related alerts and notifications within the dashboard.
- Recommended safety actions.
- Organiser checklists and zone status.
- Historical analytics and downloadable CSV reports.

### 7. Visitor Dashboard
- QR-code-based visitor access.
- No separate application installation required.
- Zone-wise crowd condition information.
- Destination selection and venue information.
- Visitor safety guidance.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Streamlit | Interactive dashboard |
| YOLO11n | Person detection |
| ByteTrack | Object tracking |
| OpenCV | Image and video processing |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Plotly | Interactive data visualisation |
| Pillow | Image processing |
| Cloudflare Tunnel | Temporary public access to local application |
| GitHub | Version control and project hosting |

---

## System Architecture

```text
          INPUT SOURCES
                 |
       ---------------------
       |                   |
 Simulated Venue      Uploaded Images
     Data              and Videos
       |                   |
       |             YOLO11n Detection
       |                   |
       |             ByteTrack Tracking
       |                   |
       -----------+---------
                  |
          CROWD INTELLIGENCE
                  |
       -------------------------
       |          |            |
   Occupancy   Trend        Crowd Ripple
   Analysis  Projection      Analysis
       |          |            |
       -------------------------
                  |
           ALERT GENERATION
                  |
       -------------------------
       |                       |
  ORGANISER DASHBOARD    VISITOR DASHBOARD
       |                       |
  Safety Operations       QR Code Access
  and Analytics           Crowd Information
```

---

## Methodology

1. **Input Collection:** Simulated venue-wide crowd data and uploaded image/video inputs are provided to the system.
2. **Person Detection:** YOLO11n identifies people in uploaded images and video frames.
3. **Object Tracking:** ByteTrack associates detections across consecutive frames using temporary tracking IDs.
4. **Occupancy Analysis:** The system analyses estimated population and configured zone capacities.
5. **Trend Analysis:** Short-term linear trend projection highlights increasing occupancy.
6. **Crowd Ripple Analysis:** A rule-based engine illustrates how congestion in one zone may affect connected zones.
7. **Visualisation:** Crowd conditions, alerts and analytical results are displayed through interactive dashboards.

---

## Crowd Occupancy Classification

The prototype uses the following predefined occupancy thresholds:

| Occupancy | Crowd Status |
|---|---|
| Below 60% | Normal |
| 60% – 74.99% | Busy |
| 75% – 89.99% | Crowded |
| 90% and above | Critical |

*These are configurable prototype thresholds, not universal safety standards.*

---

## Current Implementation

The current prototype includes:

- Six integrated organiser dashboard modules.
- Simulated venue-wide crowd monitoring.
- Zone-wise occupancy and congestion analysis.
- YOLO11n person detection on uploaded images.
- YOLO11n and ByteTrack video processing.
- Temporary object tracking IDs.
- Movement-related video analytics.
- Rule-based early warning and trend projection.
- Crowd Ripple congestion simulation.
- Visitor dashboard with QR access.
- Alerts, recommended actions and CSV reporting.

---

## Future Scope

- Integration with live CCTV and IP camera feeds.
- Multi-camera processing and camera-to-zone mapping.
- Physical calibration for accurate crowd-density estimation.
- Advanced predictive models trained and validated using real-world crowd datasets.
- Improved Crowd Ripple analysis using actual venue layouts and movement patterns.
- Hardware-based alert systems using ESP32, LEDs, OLED displays and buzzers.
- Secure cloud deployment and permanent hosting.
- Mobile notifications for authorised event organisers.
- Real-world pilot testing and performance validation.

---

## Real-World Applications

CrowdIntelligence has potential applications in:

- Religious festivals and large temple gatherings.
- Concerts and music festivals.
- Stadiums and sporting events.
- Public celebrations and exhibitions.
- Convention centres and shopping malls.
- Large-scale public gatherings and event venues.

---

## Project Vision

CrowdIntelligence aims to transform conventional crowd surveillance into connected, intelligent crowd monitoring.

By combining computer vision, occupancy analytics and connected-zone intelligence, the platform seeks to help event organisers identify developing congestion, understand potential crowd-flow impacts and make better-informed safety decisions.

**We don't just want cameras to watch crowds. We want systems that help people understand them.**

### CrowdIntelligence
**Understand the Crowd. Predict the Risk. Protect the People.**
