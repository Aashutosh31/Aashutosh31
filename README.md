# Aashutosh Bairagi

I'm a third-year computer science student building full-stack software. I'm most interested in what happens when a connection drops, a request is interrupted, or a user needs to undo an action.

[Portfolio](https://aashutoshbairagi.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/aashutosh-bairagi-559aa530b/) · [Resume](https://aashutoshbairagi.vercel.app/resume) · [Email](mailto:aashutosh.bairagi05@gmail.com)

[Technical writing](https://dev.to/aashutosh_bairagi_31)

## Selected projects

### ARC-AI · Streaming AI assistant

I built a web assistant that streams replies, runs tools, and retrieves relevant conversation context. I worked on making interrupted turns recoverable: ARC-AI reserves a reply ID before saving, so reopening a conversation can recover an already-saved answer without duplicating it. The job scheduler also lets users preview a schedule before creating it.

**Stack:** React, Node.js, MongoDB, Socket.IO

[Source](https://github.com/Aashutosh31/arc-ai-project) · [Live demo](https://arc-ai-project.vercel.app/)

### WebChat · Real-time messaging on web and Android

I built a chat app with direct messages, community channels, and voice and video rooms. Web and Android share one backend and use the same Socket.IO reconnect logic to retry dropped connections. Redis Pub/Sub relays events between server instances.

I tested public chat and DMs between desktop and Android, including sending after reopening the Android app.

**Stack:** React, TypeScript, Node.js, Socket.IO, Redis, LiveKit, Capacitor

[System design and API docs](https://github.com/Aashutosh31/webchat-system-design) · [Android release](https://github.com/Aashutosh31/webchat-system-design/releases/latest) · [Live demo](https://webchat.qzz.io)

### Review Cleaner · Review-first cleanup for Omarchy Linux

I built an Omarchy plugin that shows what a cleanup will remove before it runs. The backend checks that reviewed targets still match before deleting them, and the test harness uses an isolated home directory to exercise cleanup without touching personal files.

**Stack:** QML, Bash, Linux

[Source and documentation](https://github.com/Aashutosh31/omarchy-review-cleaner)

### Bulk Delete for ChatGPT · Firefox extension

I built a Firefox extension for selecting and deleting ChatGPT conversations in bulk. It starts with a preview and asks users to type the number of selected chats before sending any deletion requests. It runs on chatgpt.com without telemetry or a separate backend.

Reached 31 active users (December 2026, Mozilla developer dashboard).

[Source](https://github.com/Aashutosh31/bulk-delete-for-chatgpt) · [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/bulk-delete-for-chatgpt/)

## More work

- Smart Attendance · Attendance dashboards and role-based APIs for students, faculty, and administrators. [Frontend](https://github.com/Aashutosh31/smart-attendance-frontend) · [Backend](https://github.com/Aashutosh31/smart-attendance-backend)
- [Omarchy Guard](https://github.com/Aashutosh31/omarchy-guard) · Local system health and security dashboard for the Omarchy bar.
