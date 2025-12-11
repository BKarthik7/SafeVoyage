# Safe Voyage

https://github.com/user-attachments/assets/7bc776b0-e886-497a-a72a-207a5afcf101

## Overview
- Purpose: Safe Voyage is a passenger safety platform connecting Tourists, Guides, and Police with real-time route tracking, geofencing, alerts, EFIR reporting/dispatch, panic escalation, AI safety scoring, and emergency calls.
- Repo layout: backend services in `backend/`, web frontend in `frontend/`, mobile client in `mobile/`.

## Contents
1. RBAC (Role-Based Access Control)
2. Tourist & Guide
3. Messaging between Guide and Tourist
4. Route Tracking
5. Geo-Fences (set in Police Dashboard)
6. Alerts for Geofence Enter/Exit
7. EFIR and Immediate Police Dispatch
8. Panic Button / Alerting System
9. AI-based Safety Score (location + context)
10. Emergency Calls to Registered Contacts

1. RBAC (Role-Based Access Control)
- Roles: `admin`/police, `guide`, `tourist`, `inspector`.
- Enforcement: backend middleware validates JWT and role claims to protect API routes and UI features. See `backend/src/middleware/auth.js` and `backend/src/models/User.js` for the current implementation and examples.
- Policies: police/admin can manage geofences and dispatch; guides have elevated access for assigned groups; tourists are limited to their own trips, messages, and alerts.

2. Tourist & Guide
- Tourist: creates trips, shares live route & location, receives alerts and EFIR guidance.
- Guide: creates/publishes routes, monitors assigned tourists, broadcasts messages to groups, and can trigger dispatch workflows.
- Relevant code: frontend pages under `frontend/src/pages/` (e.g. `EFIRPage.js`, `GeoPage.js`) and mobile screens under `mobile/src/screens/`.

3. Messaging between Guide and Tourist
- Channels: in-app messaging for live communication; SMS and voice fallback via Twilio for critical events.
- Flow: guides message assigned tourists; tourists can send panic or EFIR messages that escalate to police and contacts.
- Implementation notes: backend realtime endpoints live in `backend/` routes and controllers; SMS/call integration is in `backend/src/services/smsService.js`.

4. Route Tracking
- Live tracking: mobile clients stream GPS updates to the backend; guides and police view live positions and historical tracks on maps.
- Client components: `frontend/src/components/MapView.js` and mobile location services in `mobile/src/services/globalLocationTracker.js`.
- Storage: route and alert models exist in `backend/src/models/` (e.g. `Inspector.js`, `Alert.js`, `Efir.js`).

5. Geo-Fences (set in Police Dashboard)
- Functionality: police/admin can define polygon/circle geofences to protect zones or supervise VIP routes.
- Detection: backend evaluates incoming coordinates against stored geofences using helpers in `backend/src/utils/geoUtils.js`.
- Actions: configured enter/exit rules trigger alerts, notifications, and escalation.

6. Alerts for Geofence Enter/Exit
- Targets: both guide and tourist receive enter/exit alerts; police/admin notified for high-severity zones.
- Channels: in-app push + SMS via Twilio for critical notifications.
- Implementation: alert creation and handling are in `backend/src/controllers/alertsController.js`.

7. EFIR and Immediate Police Dispatch
- EFIR: users submit an Electronic First Information Report which creates an incident record in the backend.
- Dispatch: EFIRs can automatically trigger dispatch workflows and notify nearby responders via the police dashboard and communication channels.
- Code pointers: EFIR handling is implemented in `backend/src/controllers/efirController.js`.

8. Panic Button / Alerting System
- Behavior: panic triggers immediate incident creation, shares live location, starts automated calls/SMS to configured responders and emergency contacts.
- Sequence: raise incident → notify guide & police → call contacts (Twilio) → optionally create EFIR.
- Mobile: panic UI and handlers are in `mobile/src/screens/emergency/` and services in `mobile/src/services/AlertsService.js`.

9. AI-based Safety Score (Location + Context)
- Concept: compute a safety score from historic incidents, geospatial risk, time-of-day, crowding, route features, and live telemetry.
- Use: surfaces risky segments, prioritizes dispatch, and triggers proactive alerts.
- Implementation approach: run training pipelines offline and deploy a scoring microservice the backend calls. Backend geo helpers in `backend/src/utils/geoUtils.js` provide features for scoring.

10. Emergency Calls to Registered Contacts
- Contacts: users register emergency contacts; panic triggers SMS/call notifications to these contacts and optionally to local emergency numbers.
- Service: Twilio programmable voice and SMS integration lives in `backend/src/services/smsService.js` and requires environment credentials.

## Tech & Integrations
- Maps & Geofencing: supports Google Maps / Mapbox for UI; geofence math handled server-side via `backend/src/utils/geoUtils.js`.
- Realtime: websockets or push notifications recommended for low-latency updates; mobile clients stream locations to backend.
- Safety ML: offline training + deployed scoring endpoint that backend calls for real-time scoring.
- Twilio: used for SMS and voice fallbacks. Add Twilio credentials to environment before enabling SMS/voice flows.

## Quick Start (dev)
1. Backend: set environment variables and run:

```bash
cd backend
npm install
npm start
```

2. Frontend: run the web app:

```bash
cd frontend
npm install
npm start
```

3. Mobile: install deps and run via React Native tooling per `/mobile`.

## Notes & Next Steps

- Configure ML scoring endpoint to enable full alerting and safety scoring.
- Consider adding tests and CI for EFIR workflows and geofence detection logic.
