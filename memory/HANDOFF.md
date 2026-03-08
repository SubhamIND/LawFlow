# LawFlow — Handoff Document

## Current Status — Phase 24 Complete

### What's Running
- **Backend**: FastAPI on port 8001, MongoDB local
- **Frontend**: Expo with tunnel, port 3000
- **Auth**: Phone-based OTP (dev mode: any 6-digit OTP for 9876543210)

### Phase 24 Additions
1. **Sync All to Drive button** — Settings → Storage section (only when Drive connected)
   - Progress: "Uploading 3 of 12 files…"
   - Completion: "All files synced to Drive ✅"
   - Per-file failure handling (skip & continue)
2. **Background upload tracking** — Cases/[id].tsx
   - Global `docUploadStatus` state in AppContext (not local screen state)
   - Upload indicator persists when navigating away from Case Detail
   - Failed uploads show red retry button (`refresh-cw` icon)
3. **UI Polish**
   - Voice Notes: record/play buttons now use `c.textPrimary` (visible black)
   - Drive banner: changed from yellow (#FEF3C7) to neutral `c.surfaceHighlight`
   - All `c.primary` references removed (it was undefined in the palette)

### Phase 23 (Previous) — Google Drive File Storage
- expo-av replaced with expo-audio
- Google Drive file storage for docs + voice notes
- Files stored in user's Drive: LawFlow/[CaseName]/
- Local device copy kept as fallback
- MongoDB stores metadata only

## Architecture
```
/app
├── backend/          FastAPI + MongoDB
│   ├── server.py     Main app + all routes
│   ├── models/       Pydantic models
│   ├── scheduler.py  APScheduler (reminders, eCourts)
│   └── database.py   MongoDB connection
└── frontend/
    ├── app/          Expo Router screens
    │   ├── (tabs)/   Main tab nav (cases, calendar, more)
    │   ├── cases/    Case list + detail + new
    │   ├── settings.tsx
    │   ├── voice-notes.tsx
    │   └── ...
    └── src/
        ├── context/AppContext.tsx   Global state (ALL app state)
        ├── services/
        │   └── googleDriveFiles.ts  Drive upload/sync logic
        ├── components/common/
        │   └── VoiceNotesSection.tsx  Inline voice notes widget
        ├── theme/      Colors, Typography, Spacing, Radius
        └── types/      TypeScript interfaces
```

## Critical Rules
1. **NEVER refactor AppContext.tsx** — only ADD new state/functions
2. **NEVER modify metro.config.js**
3. **NEVER change** `EXPO_PACKAGER_PROXY_URL` or `EXPO_PACKAGER_HOSTNAME`
4. **EXPO_PUBLIC_GOOGLE_CLIENT_ID** is placeholder — user adds real value manually

## Setup Commands
```bash
# Backend
cd /app/backend && source /root/.venv/bin/activate
pip install -r requirements.txt
pip install beautifulsoup4 lxml pytz apscheduler
uvicorn server:app --host 0.0.0.0 --port 8001 --reload &

# Frontend
cd /app/frontend && yarn install
npx expo start --tunnel

# Restart services
sudo supervisorctl restart backend
rm -rf /app/frontend/.metro-cache/cache && sudo supervisorctl restart expo
```

## Test Credentials
- Phone: `9876543210` | OTP: `123456`
- Dev mode auto-accepts any 6-digit OTP for this number

## AppContext — Phase 24 Additions
```typescript
// New state
docUploadStatus: Record<string, 'uploading' | 'failed'>

// New functions
setDocUploading(id: string): void
clearDocUpload(id: string): void
setDocUploadFailed(id: string): void
isDocUploading(id: string): boolean
isDocUploadFailed(id: string): boolean
syncAllToDrive(onProgress, onDone): Promise<void>
```

## Known Pre-existing Issues (not blocking)
- TypeScript strict errors: RelativePathString, allowsRecordingIOS — expo-router type strictness, runtime works fine
- `FileSystem.EncodingType` in googleDriveFiles.ts — runtime uses string literal fallback
- AppContext.tsx is ~1240 lines — consider splitting upload tracking to a hook in Phase 25+

## Repo
github.com/x0lver/LawFlow
