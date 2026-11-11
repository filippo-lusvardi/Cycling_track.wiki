# Courses

**Routes** (type *routes* or *percorsi*) draws bike routes that stick to the roads you already ride, shows their climbs, and sends them to your Garmin.

## Draw a route

1. Tap **New** (or type *new route*). The map opens on your area, with **My roads** on: the roads you've ridden, from blue (rarely) to red (every day).
2. **Tap the map where you start**, then where you want to pass. Each tap is a checkpoint; the route follows real roads between them, preferring yours.
3. **Back to the start** closes the loop. **Undo** takes back the last change. **Cycle paths** prefers cycle paths.

<img src="images/route-planner.png" width="300" alt="Drawing a route">

4. Under the map: **distance**, **climbing**, the **estimated** time (from your FTP and your recent rides) and how much is on **your roads**.
5. **Altimetry** shows the gradient profile. Below, every **climb** with its category, length and grade: tap one to zoom onto it.
6. **Checkpoints** lists your stops. Drag the ⋮⋮ handle to reorder them, or ✕ to remove one.

<img src="images/route-climbs.png" width="300" alt="Climbs and checkpoints">

7. Tap **Save**, give it a name, and it's in your routes on every device.

## Let Cirmolo suggest one

1. Tap **Suggest a ride**.
2. Choose **how long** (30 min to 3 h, or a distance), the kind of **climbs** (short, long, steep, gentle, flat, or a total elevation), where **from** (here, home, or a place), and the **roads** (mine, new ones too, cycle paths).
3. Tap **Suggest three rides**. You get three different loops, each with its time, climbs and share on your roads. Tap **Open it** to see one on the planner.

<img src="images/route-wish.png" width="280" alt="The wish"> <img src="images/route-proposals.png" width="280" alt="Three suggestions">

You can also type the wish (in Italian for now): *giro di 1h con salite corte e ripide da qui*, *percorso di 60 km in piano da casa*.

## Send it to your Garmin

Tap **Send to Garmin** on a route:

<img src="images/route-garmin.png" width="300" alt="Send to Garmin">

- **On a phone**: open the FIT course in the **Garmin Connect** app, which syncs it to your Edge or watch.
- **On a computer**: **Download .fit**, then import it on connect.garmin.com → Courses, or copy it by USB into `GARMIN/NewFiles`.
- **Download .gpx** for any other device or app.

Checkpoints and each climb's foot and summit go into the file, so ClimbPro and the turn prompts work on the device.

Routing uses the public [BRouter](https://brouter.de) server, with OpenStreetMap data.
