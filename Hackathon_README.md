# 🏭 Industrial Video Analytics System
### 24 Hour Hackathon Project

## 📌 Problem Statement
Design and develop a Video Analytics System for Industrial Safety and Productivity Monitoring using CCTV / RTSP video streams. The system should detect safety violations, monitor worker activity, generate events, and display analytics on a dashboard.

---

## 🧠 Background
Industrial environments such as factories, warehouses, and production lines require continuous monitoring for:
- Worker safety
- PPE compliance
- Restricted area monitoring
- Machine activity
- Material movement
- Productivity analytics
- Incident detection

Manual monitoring is inefficient and error-prone.  
The goal is to build an AI-powered video analytics platform to automate industrial monitoring.

---

## 🎯 Objectives
The system should:
1. Read video from CCTV / RTSP / video file
2. Perform object detection
3. Track objects across frames
4. Detect safety or productivity events
5. Log events
6. Display analytics on a dashboard

---

## ⚙️ Use Cases

### Safety Monitoring
- Person without helmet detection
- Person without safety vest detection
- Restricted zone intrusion detection
- Person too close to machine
- Fall detection
- Fire / smoke detection
- Forklift near human alert

### Productivity Monitoring
- Object counting on conveyor
- Worker idle detection
- Machine running / stopped detection
- People counting per zone
- Pallet / box movement tracking
- Queue length detection

---

## 🏗️ System Architecture

```
Camera / RTSP / Video File
            │
            ▼
       Frame Capture
            │
            ▼
     Object Detection
            │
            ▼
         Tracking
            │
            ▼
      Event Engine
            │
            ▼
      Database / Logs
            │
            ▼
         Dashboard
```

---

## 🧰 Suggested Technology Stack

| Component | Technology |
|-----------|------------|
| Video Input | RTSP / Video file |
| Detection | YOLOv8 |
| Tracking | ByteTrack / DeepSORT |
| Backend | FastAPI |
| Database | SQLite / PostgreSQL |
| Dashboard | Streamlit |
| Visualization | Plotly |
| Messaging (optional) | MQTT / Redis |
| Deployment | Docker |

---

## ✅ Minimum Features (Must Have)
- Read RTSP / video file
- Object detection (person / helmet / vehicle)
- Object tracking
- Zone-based event detection
- Event logging to CSV / Database
- Dashboard with:
  - Live video
  - Event logs
  - Object counts
  - Activity per zone

---

## ⭐ Bonus Features
- Multiple camera support
- Alerts (email / sound)
- REST API
- Replay events
- Heatmap visualization
- Web dashboard
- GPU inference
- Docker deployment
- Kafka / MQTT pipeline

---

## 📄 Event Log Format

```json
{
  "timestamp": "2026-03-30 14:23:10",
  "camera_id": "CAM_01",
  "event": "NO_HELMET",
  "object_id": 12,
  "zone": "Machine Area",
  "image_path": "events/event_142310.jpg"
}
```

---

## 📁 Suggested Project Structure

```
industrial-video-analytics/
│
├── camera/
│     └── rtsp_reader.py
│
├── ai/
│     ├── detector.py
│     ├── tracker.py
│     └── ppe_detection.py
│
├── events/
│     └── event_engine.py
│
├── backend/
│     └── api.py
│
├── dashboard/
│     └── streamlit_app.py
│
├── database/
│     └── events.db
│
├── utils/
│
├── main.py
│
└── README.md
```

---

## ⏱️ 24-Hour Development Plan

| Time | Task |
|------|------|
| Hour 1–2 | Setup repo, video input |
| Hour 3–6 | YOLO detection |
| Hour 7–10 | Tracking |
| Hour 11–14 | Event logic |
| Hour 15–18 | Database logging |
| Hour 19–22 | Dashboard |
| Hour 23 | Testing |
| Hour 24 | Demo preparation |

---

## 🏁 Final Deliverables
- Working demo
- Dashboard
- Event logs
- Architecture diagram
- GitHub repository
- Documentation
- Future improvements

---

## 🚀 Future Improvements
- Multi-camera tracking
- Edge deployment (Jetson)
- Triton inference server
- Kafka streaming pipeline
- Industrial IoT integration
- Predictive maintenance analytics
- Worker behavior analytics
- Digital twin integration

---

## 🎯 End Goal
Build a Smart Industrial Monitoring System using Video Analytics.