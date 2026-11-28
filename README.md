# PREVENT: Low-Cost Earthquake Early Warning System

**1st Place, PREVENT Hackathon (UCLan Cyprus, Oct-Nov 2025)**. Team concept project.

Schools in earthquake zones need early warning, but today's systems rely on dense networks of expensive sensors. We designed a low-cost alternative for schools that pairs cheap seismic sensors with AI, plus a smart evacuation system that guides people out safely.

## The idea

### 1. Earthquake detection
- Low-cost seismic sensors (seismometers and accelerometers) installed in schools
- AI model trained on historical and real-time data from the **Cyprus Geological Survey Department (CGSD)** and the **IRIS Data Management Center**
- Goal: accuracy close to national systems, at a fraction of the cost
- Data sent securely over the network to a cloud platform (AWS), with local servers for fast processing and offline backup

### 2. Smart evacuation
When people get an earthquake alert, they often panic and rush to the nearest exit, which leads to crowding and stampedes. To prevent this:
- **BLE beacons** in every room (about every 10 m) act as indoor GPS
- The system works out how many people are in each area and where the exits are
- Each person's phone or smartwatch gets directions to the **nearest, least crowded exit**
- Regular drills and mock scenarios keep everyone prepared

### 3. The app
| Page | What it does |
|---|---|
| Login | Secure access per organisation |
| Dashboard | Live seismic data and sensor connectivity status |
| 3D Map & Drills | 3D floor maps to practise evacuation routes; Evacuate button shows the shortest, least crowded route |
| Live Alerts | Timeline of tremors with severity levels and custom alert settings |
| Auto Evacuation | Opens automatically in a moderate or severe quake, with a 3D route to the exit and spoken directions for accessibility |
| Billing | Subscription and invoices |

## Business model
- **Customers:** schools, colleges and universities, school boards, specialised facilities (labs, boarding houses)
- **Partners:** CGSD (data and expertise), UCLan Cyprus (labs, testing, research), GeoSIG (sensor supplier), Cyta (connectivity and cloud)
- **Revenue:** $40 per sensor per month subscription, $300 installation for up to 5 sensors, optional $4 per BLE beacon, custom pricing for large campuses
- **Channels:** social media, free trials, bulk discounts, webinars and workshops

## Security considerations
A life-safety system has to be trustworthy:
- Sensor data must be **authenticated and encrypted** in transit, so attackers can't inject fake alerts or suppress real ones
- Role-based access with unique organisation logins
- Redundancy (local servers plus cloud) so alerts still work if the internet goes down
- Manual override and a fallback Evacuate button if automatic guidance fails

## Status
This is a **concept and business design** from a hackathon, not a built product. Possible next steps: a prototype sensor (e.g. ESP32 + accelerometer), a simple detection model, and a BLE indoor-positioning test.

## Team
Team project by UCLan Cyprus students for the PREVENT Hackathon.

## Files
- [PREVENT_Project.docx](PREVENT_Project.docx): full project report (business model canvas, partners, app UI design, pricing)
