# Your Data and Privacy

| What | Where |
|---|---|
| Rides, wellness, check-ins, manual workouts, ill or injured days | **intervals.icu**, the single source of truth. Cirmolo reads it, and writes check-ins, manual workouts and *Sick* / *Injured* calendar events there. Without intervals.icu, these live in your account instead. |
| Saved segments, gear, routes, page layouts, plan | **Your account** (Firestore, readable only by you), with a copy on each device for offline use |
| OpenStreetMap place names of climbs | **Shared by all Cirmolo users** (they're public map data), so each climb is looked up once |
| Segment analysis, downloaded rides, offline copy of recent data | The browser on each device (IndexedDB): about 15 MB per year of riding, plus about 20 MB of cache |
| intervals.icu API key | **Your account** (readable only by you) and the browser on each device. Sent only to intervals.icu. |
| What you share in a [[Forest]] | That forest's members, as set in its Members settings |

The hosting site only serves the app's files; it never sees your data. Route planning sends the checkpoints to the public BRouter server. Speed measurements (startup and screen times, no content) go to Firebase Performance, and you can turn them off in Settings → Account.

The full notice is the **Privacy** page, linked from the sign-in page and the footer.

## Losing and removing data

- If a browser's storage is wiped, sign in again and open Segments once. Everything comes back from intervals.icu and your account.
- **Several people** can use the same Cirmolo address, each with their own account. **Sign out** (Settings → Account) removes your data from the device, so the next person starts clean.
- **Delete account** removes your account and everything saved in it. Nothing on intervals.icu is touched.
