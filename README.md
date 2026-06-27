# iMagic - Medical Imaging PACS/RIS System

A full-featured prototype of a medical imaging system with DICOM management, patient management, worklist, image viewing, and reporting capabilities.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Electron Desktop App                       │
├─────────────────────────────────────────────────────────────┤
│  Frontend (React + MUI)          │  Backend (Express.js)     │
│  - Dashboard                     │  - REST API               │
│  - Patient Management            │  - DICOM Simulation       │
│  - Study Management              │  - SQLite Database        │
│  - Worklist                      │  - File Storage           │
│  - Image Viewer                  │  - Audit Logging          │
│  - Reporting                     │                           │
│  - DICOM Manager                 │                           │
│  - Administration                │                           │
└─────────────────────────────────────────────────────────────┘
```

## Tech Stack

- **Desktop**: Electron (cross-platform: Windows, Mac, Linux)
- **Frontend**: React 18 + Material UI 5
- **Backend**: Node.js + Express
- **Database**: SQLite (via better-sqlite3)
- **Charts**: Recharts
- **DICOM**: Simulated C-FIND, C-STORE, C-MOVE operations

## Quick Start

### Prerequisites
- Node.js 18+ installed
- npm or yarn

### Installation

```bash
# 1. Install root dependencies (server + electron)
npm install

# 2. Install client dependencies
cd client
npm install
cd ..
```

### Running in Development

**Option 1: Run as web app (recommended for exploring)**
```bash
# Terminal 1 - Start the backend server
npm run server

# Terminal 2 - Start the React frontend
cd client
npm start
```
Then open http://localhost:3000 in your browser.

**Option 2: Run as Electron desktop app**
```bash
npm run dev
```

## Modules

### 1. Dashboard
- Overview statistics (patients, studies, worklist, reports)
- Modality distribution chart
- Recent studies list

### 2. Patient Management
- Register new patients
- Search, edit, delete patients
- View patient history and studies

### 3. Study Management
- Create new imaging studies
- Track study status (scheduled → in_progress → completed)
- Multiple modalities: CT, MR, US, XR, CR, DX, MG, NM, PT, RF

### 4. Worklist
- Schedule procedures
- Priority management (STAT, Urgent, Routine)
- Status tracking

### 5. Image Viewer
- Window/Level controls with presets (Lung, Bone, Brain, etc.)
- Zoom, Pan, Rotate
- Measurement tools
- Invert/Negative display

### 6. Reporting
- Create radiology reports
- Draft → Preliminary → Final → Verified workflow
- Template support

### 7. DICOM Manager
- C-FIND query simulation (Patient/Study/Series level)
- C-STORE simulation (create studies from DICOM metadata)
- Server status monitoring
- AE Title and port configuration

### 8. Administration
- User management with roles (Admin, Radiologist, Technician, Receptionist)
- System settings (DICOM AE Title, port, storage path)
- Audit log viewer

## Default Login
- Username: `admin`
- Password: `admin123`

## File Structure

```
PMH/
├── electron/           # Electron main process
│   ├── main.js         # App entry point
│   └── preload.js      # Context bridge
├── server/             # Backend API
│   ├── index.js        # Express server
│   ├── database/
│   │   └── init.js     # SQLite schema & seeding
│   ├── routes/
│   │   ├── patients.js
│   │   ├── studies.js
│   │   ├── worklist.js
│   │   ├── images.js
│   │   ├── reports.js
│   │   ├── admin.js
│   │   └── dicom.js
│   └── utils/
│       └── logger.js
├── client/             # React frontend
│   ├── public/
│   ├── src/
│   │   ├── App.js
│   │   ├── components/
│   │   │   └── Layout.js
│   │   ├── pages/
│   │   │   ├── Dashboard.js
│   │   │   ├── Patients.js
│   │   │   ├── PatientDetail.js
│   │   │   ├── Studies.js
│   │   │   ├── StudyDetail.js
│   │   │   ├── Worklist.js
│   │   │   ├── Viewer.js
│   │   │   ├── Reports.js
│   │   │   ├── Administration.js
│   │   │   └── DicomManager.js
│   │   └── services/
│   │       └── api.js
│   └── package.json
├── data/               # SQLite database (auto-created)
├── storage/            # DICOM file storage (auto-created)
├── logs/               # Application logs (auto-created)
└── package.json
```

## Notes

- This is a **prototype** for learning and exploration
- DICOM operations are simulated (no real DICOM network protocol)
- Authentication is simplified (no hashing, no JWT tokens)
- For production use, you would need proper security, real DICOM libraries, and medical compliance
