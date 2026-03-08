# LawFlow — Product Requirements Document

## Problem Statement
A full-featured mobile legal case management app for Indian advocates. Handles cases, clients, hearings, documents, voice notes, reminders, eCourts integration, WhatsApp alerts, and Google Drive file storage.

## Architecture
- **Frontend**: Expo (React Native) with expo-router, TypeScript
- **Backend**: FastAPI + MongoDB
- **State**: Single AppContext.tsx (global — ADD ONLY, never refactor)
- **Storage**: Google Drive for files, MongoDB for metadata, AsyncStorage for auth/settings

## User Personas
- Solo/small-firm Indian advocates
- Need quick case lookup, hearing reminders, document management on mobile

## Core Requirements (Static)
1. Phone OTP auth
2. Case CRUD + eCourts case status pull
3. Client management
4. Hearing calendar + reminders (WhatsApp + push)
5. Document + voice note storage (local + Google Drive)
6. PDF report generation
7. Bulk WhatsApp reminders
8. Settings: theme, notifications, storage, profile

## What's Been Implemented (chronological)

| Phase | Date | Feature |
|-------|------|---------|
| 1-5 | Earlier | Auth, Cases, Clients, Hearings, Calendar |
| 6-10 | Earlier | Documents, Reminders, eCourts, Reports, WhatsApp |
| 11-15 | Earlier | Bulk reminders, Firm profile, UI polish |
| 16-20 | Earlier | Voice notes (expo-audio), Settings, More tab |
| 21-22 | Earlier | Google Drive backup (full DB), eCourts review |
| 23 | 2026-03 | Google Drive per-file storage (docs + voice notes) |
| 24 | 2026-03-08 | Sync All button, background upload tracking, UI polish |

## Phase 24 — Implemented (2026-03-08)

### Task 1 — Sync All to Drive
- "Sync All to Drive" button in Settings → Storage (visible only when Drive connected)
- Progress: "Uploading X of Y files…" | Completion: "All files synced to Drive ✅"
- Per-file failure handling (skip and continue), shows failure count

### Task 2 — Background Upload Tracking
- `docUploadStatus: Record<string, 'uploading' | 'failed'>` in AppContext
- Functions: `setDocUploading`, `clearDocUpload`, `setDocUploadFailed`, `isDocUploading`, `isDocUploadFailed`
- Cases/[id].tsx uses global tracking — upload indicator persists across navigation
- Failed file cards show red `refresh-cw` retry button

### Task 3 — UI Polish
- VoiceNotesSection + voice-notes.tsx: record/play buttons now use `c.textPrimary` (was `c.primary` = undefined → invisible)
- Record active state: `c.textSecondary` instead of `#EF4444` (red)
- Drive banner: `c.surfaceHighlight` instead of yellow `#FEF3C7`

## Prioritized Backlog

### P0 — Blocking
- None

### P1 — High Value
- Split AppContext into smaller domain contexts (approaching 1250 lines)
- Fix TypeScript strict errors (RelativePathString, allowsRecordingIOS)

### P2 — Enhancements
- Offline queue: retry failed Drive uploads automatically when connection restored
- File compression before Drive upload for large PDFs
- Drive folder per client (not just per case)
- Push notification for sync completion on large batch uploads

## Critical Rules
1. NEVER refactor AppContext.tsx — only ADD
2. NEVER modify metro.config.js
3. NEVER change EXPO_PACKAGER_PROXY_URL / EXPO_PACKAGER_HOSTNAME
4. EXPO_PUBLIC_GOOGLE_CLIENT_ID = placeholder (user adds manually)
5. All backend routes MUST be prefixed with /api

## Test Credentials
- Phone: `9876543210` | OTP: `123456`
