
# Smart Medicine Box

An intelligent healthcare device designed to detect counterfeit medicines, identify expired drugs, monitor storage conditions, and manage medicine inventory using AI, cloud technology, computer vision, and IoT.

## Why this project?
- Improves patient safety
- Reduces medical errors
- Helps hospital pharmacies ensure that only genuine medicines reach patients

## How it works
1. **Data collection:** Sensors and a camera collect data from the box.
2. **AI analysis:** An AI / rule engine detects counterfeit medicines, checks expiry dates, monitors storage conditions and tracks inventory.
3. **Actions:** The system alerts the user, controls the environment, and updates the dashboard.

![How it works](how-it-works.jpg)

## Components
- Camera (image / QR / barcode scan)
- Temperature sensor
- Humidity sensor
- Weight sensor (remaining quantity)
- Door / lid sensor
- Medicine tray (organized storage)
- Cooling fan and temperature control
- ESP32 / Raspberry Pi (processes all data)

## Smart Actions
- Counterfeit detected: block / isolate medicine and alert user or pharmacist
- Expiry date near: send reminder, suggest replacement
- Temperature / humidity out of range: activate cooling fan, adjust environment
- Low stock: send notification, update dashboard
- Box opened: log access, send alert if unusual
- System error: log issue, inform for maintenance

## Final Outcome
Safe medicines, right storage, accurate inventory, timely reminders, and a connected dashboard for better health.

## Status
(Idea / Design / Prototype: edhu nu ezhudhunga)

## Author
Mathika Malik, CSE student
