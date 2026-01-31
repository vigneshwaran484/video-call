# Deepfake Defender - README

## 🛡️ Overview

**Deepfake Defender** is a hackathon-ready system that detects deepfake-based cyber fraud during real-time audio and video communication.

The system analyzes audio and video streams during calls to detect suspicious patterns indicative of synthetic media and alerts users to exercise caution.

### ⚠️ Key Principle
This is an **advisory risk indicator system**, NOT a definitive verdict. Users must verify identity through secondary channels before sharing sensitive information.

---

## 🎯 What It Does

### Real-Time Analysis
- **Audio Analysis**: Detects synthetic voice indicators (spectral artifacts, pitch instability, unnatural speech patterns)
- **Video Analysis**: Detects deepfake indicators (facial landmark jitter, unnatural blink rates, lighting inconsistencies)
- **Risk Aggregation**: Combines audio + video signals over time to generate risk levels

### Risk Levels
- 🟢 **Low**: Call appears normal
- 🟡 **Medium**: Some anomalies detected, exercise caution
- 🔴 **High**: Multiple suspicious indicators, verify identity immediately

### Alerts
- Real-time alerts show detected indicators
- Recommendations provided for safe call handling
- Alert history tracks all risk events

---

## 🏗️ System Architecture

### Three-Tier Stack

```
Frontend (React + WebRTC)
    ↓ (Signaling + Analysis requests)
Backend (Node.js + Socket.IO)
    ↓ (Audio/Video features)
AI Service (Python + FastAPI)
```

### Components

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Frontend** | React, Vite | User interface, WebRTC peer connection, audio/video sampling |
| **Backend** | Node.js, Express, Socket.IO | Call signaling, metrics aggregation, alert routing |
| **AI Service** | Python, FastAPI, librosa, MediaPipe | Audio/video feature extraction and risk scoring |

---

## 🚀 Quick Start

### Option 1: Local Setup (5 min)

```bash
# Terminal 1: Backend
cd backend && npm install && npm run dev

# Terminal 2: AI Service
cd ai-service
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload

# Terminal 3: Frontend
cd frontend && npm install && npm run dev
```

Then open: **http://localhost:5173**

### Option 2: Docker (Recommended)

```bash
docker-compose up --build
```

Open: **http://localhost:5173**

---

## 📖 Documentation

- **[ARCHITECTURE.md](./ARCHITECTURE.md)** - System design, data flows, API contracts
- **[IMPLEMENTATION_PLAN.md](./IMPLEMENTATION_PLAN.md)** - Feature roadmap and timeline
- **[DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md)** - Setup, testing, troubleshooting

---

## 🔍 How It Works

### Call Flow

```
1. User A & B login with user IDs
2. A initiates call to B
3. B accepts → WebRTC P2P connection established
4. Audio/video samples extracted on browser:
   - Audio: 3-5 sec samples, 16 kHz
   - Video: 1-2 FPS frames
5. Samples sent to Backend → AI Service
6. Analysis runs asynchronously (doesn't block call)
7. Risk scores aggregated over 60-second window
8. Alerts generated if risk persists/increases
9. Alerts sent to both participants via WebSocket
```

### Audio Analysis Pipeline

```
PCM Audio
  ↓
MFCC Extraction (spectral characteristics)
  ↓
Pitch Stability Analysis
  ↓
Spectral Artifact Detection
  ↓
Heuristic Scoring
  ↓
Risk Level (Low/Medium/High) + Indicators
```

### Video Analysis Pipeline

```
Video Frame
  ↓
Facial Landmark Detection (MediaPipe)
  ↓
Stability & Jitter Analysis
  ↓
Blink Rate Detection
  ↓
Lighting Consistency Check
  ↓
Texture Smoothness Analysis
  ↓
Risk Level (Low/Medium/High) + Indicators
```

---

## 📊 Key Features

### ✅ Implemented
- [x] WebRTC audio/video calling
- [x] Real-time audio feature extraction
- [x] Real-time video frame analysis
- [x] Audio deepfake heuristics
- [x] Video deepfake heuristics
- [x] Risk aggregation & alert generation
- [x] WebSocket alert broadcasting
- [x] Risk alert panel UI
- [x] Disclaimer & transparency messaging
- [x] Docker deployment support

### 🎯 Tested
- [x] Two-user calls
- [x] Audio/video sampling
- [x] Risk scoring
- [x] Alert generation

---

## 🔬 Technology Stack

### Frontend
- **React 18** - UI framework
- **Vite** - Build tool
- **Socket.IO Client** - Real-time communication
- **Web Audio API** - Audio capture & analysis
- **HTML5 Canvas** - Video frame capture
- **WebRTC** - P2P communication

### Backend
- **Node.js 18** - Runtime
- **Express** - HTTP server
- **Socket.IO** - WebSocket signaling
- **Axios** - HTTP client for AI service

### AI Service
- **Python 3.9+** - Language
- **FastAPI** - REST API framework
- **librosa** - Audio analysis
- **MediaPipe** - Facial landmarks
- **NumPy/SciPy** - Signal processing

---

## ⚠️ Assumptions & Limitations

### Assumptions
1. Users have stable internet (≥2 Mbps)
2. Users allow camera + microphone permissions
3. Call participants not using extreme VPNs
4. Deepfakes created with common tools
5. Baseline audio/video quality

### Limitations
1. **NOT 100% accurate** - False positives/negatives possible
2. **3-5 sec latency** - Analysis runs behind real-time
3. **In-app only** - Cannot analyze WhatsApp, Zoom, phone calls
4. **No biometric ID** - Cannot verify identity
5. **No data storage** - No full audio/video saved
6. **Heuristic-based** - Pattern matching, not deep learning

### What This Does NOT Do
- ❌ Intercept calls (WhatsApp, Zoom, etc.)
- ❌ Perform facial recognition
- ❌ Guarantee 100% detection
- ❌ Make final verdicts
- ❌ Store conversations
- ❌ Work offline

---

## 🎓 Use Cases

### Primary
- Fraud detection during executive impersonation calls
- Family member impersonation prevention
- Government official impersonation detection

### Secondary
- Call security verification
- Identity confirmation assistance
- Risk awareness training

---

## 🔐 Privacy & Ethics

### Privacy-First Design
- ✅ No raw audio/video stored
- ✅ Only extracted features analyzed
- ✅ P2P communication (no interception)
- ✅ User-controlled opt-in
- ✅ No biometric identification
- ✅ Session data cleared after call

### Ethical Considerations
- ✅ Advisory alerts, not verdicts
- ✅ Explicit transparency messaging
- ✅ No false claims of accuracy
- ✅ User must verify identity
- ✅ Clear recommended actions
- ✅ Explainable indicators

---

## 🎬 Demo Scenario

### Setup
1. Open two browsers (User A & User B)
2. Both login (use different user IDs)

### Normal Call
1. A initiates call to B
2. B accepts
3. Have normal conversation
4. Observe "Low" risk throughout
5. No alerts generated

### Deepfake Detection
1. During call, A plays synthesized audio
2. System detects spectral artifacts
3. Audio risk rises to "Medium/High"
4. Alert displayed with indicators
5. Both users see recommendation

---

## 📊 Example Alert

```json
{
  "alert_severity": "High",
  "alert_confidence": 0.84,
  "detected_indicators": {
    "audio": [
      "Elevated spectral jitter detected",
      "Unusual pitch contour pattern"
    ],
    "video": [
      "Unnatural blink pattern (1.8 blinks/min)",
      "Landmark jitter near face boundaries"
    ]
  },
  "recommended_actions": [
    "Exercise caution and verify identity through secondary channels",
    "Ask security questions or request callback",
    "Do NOT share sensitive information",
    "Contact authorities if fraud suspected"
  ],
  "transparency_note": "This is an advisory risk indicator, NOT a definitive verdict."
}
```

---

## 🚀 Deployment

### Local Development
```bash
npm install  # Both backend and frontend
python -m venv venv && pip install -r requirements.txt  # AI service
npm run dev  # Run all services
```

### Production
See [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) for:
- Docker containerization
- Environment configuration
- Security hardening
- Performance optimization

---

## 🔗 API Documentation

### Swagger UI
```
http://localhost:8000/docs
```

### Key Endpoints

**Frontend → Backend**
- `POST /api/analyze/audio` - Send audio features
- `POST /api/analyze/video` - Send video features
- WebSocket: `call/initiate`, `call/accept`, `call/end`

**Backend → AI Service**
- `POST /analyze/audio` - Audio analysis
- `POST /analyze/video` - Video analysis
- `POST /analyze/batch` - Combined analysis

---

## 📈 Success Metrics

| Metric | Target |
|--------|--------|
| Call latency impact | <200 ms |
| Analysis latency | 3-5 seconds |
| False positive rate | <15% |
| Detection rate (obvious deepfakes) | >70% |
| Alert delivery | <1 second |

---

## 🤝 Contributing

### Adding Features
1. Fork repository
2. Create feature branch
3. Implement & test
4. Submit pull request
5. Update documentation

### Code Style
- Backend: Express conventions
- Frontend: React hooks
- AI: PEP 8 Python style

---

## 📝 License

This project is provided as-is for hackathon purposes. See LICENSE file for details.

---

## 📞 Support

### Documentation
- [ARCHITECTURE.md](./ARCHITECTURE.md) - System design
- [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) - Setup instructions
- [IMPLEMENTATION_PLAN.md](./IMPLEMENTATION_PLAN.md) - Roadmap

### Debugging
- Check logs: `docker-compose logs -f`
- API docs: `http://localhost:8000/docs`
- Browser console: Press F12

---

## 🎯 Quick Links

| Resource | Link |
|----------|------|
| Architecture | [ARCHITECTURE.md](./ARCHITECTURE.md) |
| Deployment | [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) |
| Implementation Plan | [IMPLEMENTATION_PLAN.md](./IMPLEMENTATION_PLAN.md) |
| API Docs | `http://localhost:8000/docs` |
| Frontend App | `http://localhost:5173` |

---

## ⭐ Hackathon Checklist

- [x] Real-time WebRTC audio/video calling
- [x] Audio deepfake detection (heuristic-based)
- [x] Video deepfake detection (heuristic-based)
- [x] Risk aggregation & alert generation
- [x] Real-time alert UI
- [x] Privacy-first architecture
- [x] Ethical messaging & disclaimers
- [x] Complete documentation
- [x] Docker deployment support
- [x] Demo-ready scenario

---

## 🚀 Good Luck! 

Build amazing things with Deepfake Defender! 🛡️

For questions or issues, refer to the documentation or check the logs.

#   v i d e o - c a l l  
 