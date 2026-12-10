# Auto Video Player – content

The app on the phone reads `config.json` from this repository.

- **Add a video:** upload the .mp4 file into `videos/`, then add an entry to `config.json`
  with a new `id` and the link `https://raw.githubusercontent.com/neeyam1/auto-video-player-content/main/videos/<file name>`.
- **Remove a video:** delete its entry from `config.json`.
- **Change the times:** edit the `"time"` values (24-hour format, e.g. `"21:00"`).

Phones pick up changes within about 30 minutes, or right away when the app is opened.
