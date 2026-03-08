# LawFlow — Handoff Document

## Current Status — Phase 26 IN PROGRESS (code complete, untested)

---

## ⚠️ Phase 26 State: Code Written, NOT Tested

All Phase 26 code was written and the session was stopped before the testing agent
could run Playwright tests. The testing agent did a code-review pass only (no UI
execution). No Phase 26 test report file exists (last test report: iteration_9.json).

### Known Minor Issue (unfixed, low priority)
`settings.tsx` line 322: `Alert.alert('Calendar permission required...')` uses
only one argument (title). Should be two args: title + message.
Fix: `Alert.alert('Permission Required', 'Calendar permission required. Enable it in your device settings.')`

---

## Phase 26 — What Was Done

### File: /app/frontend/src/services/calendarSync.ts — CREATED ✅
New service file. All 4 functions fully implemented:
- `requestCalendarPermission()` — returns false on web, requests on device
- `getOrCreateLawFlowCalendar()` — throws on web, creates/finds 'LawFlow Hearings' calendar
- `syncHearingToCalendar(p)` — throws on web, creates or updates a calendar event
- `deleteCalendarEvent(eventId)` — returns early on web, deletes silently
All functions are web-safe (Platform.OS === 'web' guards).

### File: /app/frontend/app.json — MODIFIED ✅
Added to expo.plugins array:
```json
["expo-calendar", {
  "calendarPermission": "LawFlow needs calendar access to save your court hearing dates."
}]
```

### File: /app/frontend/package.json — MODIFIED ✅ (via npx expo install)
`"expo-calendar": "~15.0.8"` added to dependencies.

### File: /app/frontend/src/context/AppContext.tsx — MODIFIED ✅ (ADD ONLY — rule respected)
All of the following were added:
- Import block: `syncHearingToCalendar`, `deleteCalendarEvent`, `requestCalendarPermission`, `getOrCreateLawFlowCalendar` from calendarSync.ts
- Context type: `calendarSyncEnabled`, `deviceCalendarId`, `hearingCalendarEventIds`, `enableCalendarSync`, `disableCalendarSync`, `setHearingCalendarEventId`
- State: 3 new useState (calendarSyncEnabled=false, deviceCalendarId=null, hearingCalendarEventIds={})
- Refs: `clientsRef`, `calSyncRef`, `calIdRef`, `calEventIdsRef`
- useEffects: syncing the 4 new refs to their state values
- load(): restores `@lawflow_cal_sync`, `@lawflow_cal_id`, `@lawflow_cal_event_ids` from AsyncStorage
- `addHearing`: appended silent calendar sync IIFE at end (before return)
- `updateHearing`: appended silent calendar update IIFE at end
- `deleteHearing`: prepended silent `deleteCalendarEvent` call before state removal
- Functions: `enableCalendarSync`, `disableCalendarSync`, `setHearingCalendarEventId`
- Provider value: all 6 new fields added

### File: /app/frontend/app/settings.tsx — MODIFIED ✅
- Import: `syncHearingToCalendar` from calendarSync.ts
- Import: changed `{ Linking }` from 'react-native' → `import * as Linking from 'expo-linking'`
- Context destructure: added `calendarSyncEnabled`, `deviceCalendarId`, `hearingCalendarEventIds`, `enableCalendarSync`, `disableCalendarSync`, `setHearingCalendarEventId`
- State: added `calendarSyncing` useState
- UI: full CALENDAR section inserted between NOTIFICATIONS section and DATA section
  - sectionLabel "CALENDAR"
  - Toggle row (testID="calendar-sync-toggle") with on/off subtitle
  - "Sync All Existing Hearings to Calendar" button (testID="sync-all-hearings-btn") — visible only when calendarSyncEnabled && deviceCalendarId
  - Toggle ON: calls enableCalendarSync(), shows Alert if denied
  - Toggle OFF: Alert confirm then disableCalendarSync()

### File: /app/frontend/app/cases/[id].tsx — MODIFIED ✅
- Import: `syncHearingToCalendar` from calendarSync.ts
- Context destructure: added `calendarSyncEnabled`, `deviceCalendarId`, `hearingCalendarEventIds`, `setHearingCalendarEventId`
- Per-hearing calendar icon added to each hearing row (hearingTop):
  - testID=`calendar-icon-${h.id}`
  - Colour: textTertiary (sync off) → textSecondary (sync on, not synced) → #34C759 (synced)
  - Tap when sync off: Alert "Enable calendar sync in Settings first."
  - Tap when synced: no-op
  - Tap when sync on + not synced: calls syncHearingToCalendar, then setHearingCalendarEventId

---

## Phase 26 — What Is NOT Done

- **End-to-end testing**: No Playwright tests were run. Testing agent was called but
  returned code-review-only output. Next agent MUST run testing agent after confirming
  the app builds cleanly.
- **Alert.alert minor fix**: settings.tsx line 322 still has single-arg Alert call.

---

## What Next Agent Must Do First

1. DO NOT refactor anything. Check the app builds cleanly:
   ```
   cd /app/frontend && npx tsc --noEmit 2>&1 | grep "calendarSync\|Phase 26\|settings\|cases"
   ```
2. Restart frontend:
   ```
   rm -rf /app/frontend/.metro-cache/cache && sudo supervisorctl restart expo
   ```
3. Fix the minor Alert.alert issue in settings.tsx line 322 (one-arg → two-arg).
4. Run testing agent to verify Phase 26 end-to-end.
5. Update HANDOFF.md to say Phase 26 Complete once tests pass.

---

## Phases Complete (before Phase 26)

### Phase 24 — Background Upload + UI Polish
- Sync All to Drive button in Settings → Storage
- Global docUploadStatus tracking in AppContext
- Failed uploads show retry button (refresh-cw) in Case Detail
- Voice Notes: record/play buttons fixed (c.primary → c.textPrimary)
- Drive banner: yellow → c.surfaceHighlight

### Phase 23 — Google Drive File Storage
- expo-av replaced with expo-audio
- Per-file Drive upload (docs + voice notes) to LawFlow/[CaseName]/
- MongoDB stores metadata only

### Phase 25 — Google Drive OAuth Fix + Profile Cleanup
- usePKCE: false added to AuthRequest (fixes code_challenge_method error)
- DEFAULT_PROFILE fake data cleared (no more "Priya Sharma")
- mockData.ts fake advocate data cleared
- otp.tsx: checks all 3 fields (name + enrollmentNumber + barCouncil) before routing
- index.tsx: checks profile completeness on app relaunch
- EXPO_PUBLIC_GOOGLE_CLIENT_ID set to real value

---

## Architecture
```
/app
├── backend/          FastAPI + MongoDB
│   ├── server.py     Main routes
│   ├── models/       Pydantic models
│   └── scheduler.py  APScheduler
└── frontend/
    ├── app/          Expo Router screens
    │   ├── (tabs)/   Main tab nav
    │   ├── cases/    Case list + detail
    │   ├── settings.tsx
    │   ├── voice-notes.tsx
    │   └── ...
    └── src/
        ├── context/AppContext.tsx   ~1340 lines — ADD ONLY NEVER REFACTOR
        ├── services/
        │   ├── calendarSync.ts      NEW — Phase 26
        │   └── googleDriveFiles.ts
        ├── theme/      Colors, Typography, Spacing, Radius
        └── types/
```

## Critical Rules
1. **NEVER refactor AppContext.tsx** — only ADD new state/functions
2. **NEVER modify metro.config.js**
3. **NEVER change** `EXPO_PACKAGER_PROXY_URL` or `EXPO_PACKAGER_HOSTNAME`
4. **Use `c.textPrimary`**, not `c.primary` — `c.primary` is undefined in the palette
5. **EXPO_PUBLIC_GOOGLE_CLIENT_ID** is set — do not change it

## Setup Commands
```bash
cd /app/backend && source /root/.venv/bin/activate
uvicorn server:app --host 0.0.0.0 --port 8001 --reload &
rm -rf /app/frontend/.metro-cache/cache && sudo supervisorctl restart expo
```

## Test Credentials
- Phone: `9876543210` | OTP: `123456`

## Repo
github.com/x0lver/LawFlow
