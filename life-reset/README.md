# Life Reset 66

Self-made habit tracker in the spirit of Life Reset: a 66-day season, daily quests, XP, levels, attributes, streaks.

- One file, `index.html`, no dependencies.
- In the Claude artifact, progress is stored in the cloud (`db`, private per user); opened as a plain file it falls back to `localStorage`.
- Backup/restore via JSON in the "Сохранение" block.
