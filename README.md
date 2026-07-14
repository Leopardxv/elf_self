# ELF Self

ELF2 board voice assistant and its training/dispatch server.

## Layout

- `voice_assistant/`: board-side voice pipeline, custom-knowledge sync, and RKNN validation.
- `deploy/board-systemd/`: user services for the assistant and low-memory board update poller.
- `server/`: knowledge-base and YOLO training/dispatch API, conversion pipeline, and web frontend.

## Deployment Model

The board starts `voice-assistant.service` and `board-sync.timer` at boot. The timer uses a one-shot worker with a 96 MB memory limit to pull queued knowledge and RKNN updates from the server. Every update is downloaded to a temporary file, SHA-256 checked, validated, atomically installed, and acknowledged.

The server web service is started by `server/start-elf2-server-web.sh`. `deploy/elf2-server-web.service` is the systemd option; `deploy/server-web.cron.example` is the user-crontab option for hosts where system-level installation is unavailable. Runtime files, models, datasets, credentials, and user knowledge are intentionally excluded from this repository.

## Required Configuration

Set `BOARD_SYNC_SERVER` to the server URL in the board service environment. The board may use Tailscale's local SOCKS endpoint through `BOARD_SYNC_SOCKS` when it runs in userspace networking mode.
