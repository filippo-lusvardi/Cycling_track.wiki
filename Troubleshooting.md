# Troubleshooting

- **"intervals.icu didn't accept the API key"**: copy the key again from intervals.icu → Settings → Developer Settings.
- **A page is blank or "isn't cached yet" when offline**: Cirmolo can only show offline what it fetched at least once. Open that page once while online.
- **The Segments list is empty**: open Segments while online and wait for the analysis progress bar to finish. Auto-detected climbs need at least two rides through them.
- **Segments show numbers instead of place names** (e.g. on a new device): Cirmolo looks names up on OpenStreetMap about one segment every few seconds while it's open, and the Segments page shows how many are left. Names found by anyone appear for everyone the next time they open Cirmolo.
- **Saved segments differ between devices**: check that both are signed in to the same account (Settings → Account). Changes made offline go out when the device is back online.
- **The install option is missing on the phone**: the site must be opened over `https://`; a local `http://` address can't be installed.
- **Something else**: open an issue on [GitHub](https://github.com/filippo-lusvardi/Cycling_track/issues).
