# Supported features

These features are implemented in the current source. Implementation does not mean every feature has passed physical Xbox or release testing.

| Area | Features |
| --- | --- |
| Discovery | Movie and TV catalogues, featured titles, search, title details and episodes |
| Providers | Compatible add-on import, progressive stream results, duplicate filtering and metadata fallback |
| Accounts | Stremio sign-in, external Facebook sign-in flow, session restoration, add-on and library sync |
| Library | Save/remove titles, truthful empty-state notice and local Continue Watching progress |
| Playback | Supported direct HTTP(S) media, configured remote torrent service and embedded MonoTorrent playback |
| Player | Live stage, elapsed time, measured or indeterminate buffer progress, native transport controls, supported tracks and speed options |
| Navigation | Xbox-oriented focus movement, back navigation, responsive effective-pixel layouts |
| Diagnostics | Connection and playback status, in-app technical diagnostics and local startup crash log |

## What determines playback compatibility?

The chosen source must be accessible, authorised and supported by the provider, available engine and native media decoder. Network throughput, media bitrate, storage and peer availability can change results. Open Stream does not guarantee that all sources will play.

See [known limitations](https://github.com/lukeponga-dev/Open-Stream/wiki/known-limitations) and [testing status](https://github.com/lukeponga-dev/Open-Stream/wiki/testing).
