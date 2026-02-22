# Canal

A native macOS app for backing up and managing iPhone content — photos, files, messages, and iCloud photos — to an external drive.

## What it does

Canal connects to an iPhone over USB and backs up content directly to an external drive:

- **Photos & Videos** — Copies the full camera roll, cross-referencing the Photos database to catch every file including hidden photos
- **Files** — Backs up app data (Downloads, Books, Recordings, etc.)
- **Messages** — Extracts SMS/iMessage conversations with attachments, exporting to searchable JSON and HTML
- **iCloud Photos** — Authenticates with Apple ID and downloads original-quality photos from iCloud Photo Library
- **Full Device Backup** — Creates a complete iOS backup for restoration

After backing up, you can review what's on the device vs. what's been backed up, browse message history, and safely delete files already confirmed on the drive.

## Architecture

- **Electron** — Native macOS desktop shell
- **FastAPI + Python** — Backend server handling device communication and file transfer over WebSocket
- **pymobiledevice3** — iPhone USB lockdown, AFC file transfer, and backup services
- **pyicloud** — Apple ID authentication and iCloud access

## License

Apache 2.0
