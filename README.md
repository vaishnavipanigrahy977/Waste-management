# Waste Detective 2.0

A responsive browser-based prototype with ten interactive sections.

## Run
Open `index.html` in a modern browser. No build tools or external libraries are required.

## Sections
1. Command Centre
2. WasteVision Scanner
3. Smart Disposal Guide
4. WastePredict
5. Community Waste Map
6. SmartBin Monitor
7. EcoImpact
8. EcoAI Assistant
9. Green Challenge
10. Research & Reports

## Prototype limitations
- WasteVision shows an image preview but uses a material selected by the user; no computer-vision model is connected.
- Dashboard values, charts and map locations are illustrative sample data.
- WastePredict is a simple scenario calculator, not a trained forecasting model.
- SmartBin uses a slider to simulate a sensor reading; no ESP32 is connected.
- EcoAI uses predefined educational responses, not a connected language model.
- Scan reports are stored in browser localStorage and can be exported to CSV.

## Next production steps
Add a backend/API, persistent database and authentication; train and evaluate image and forecasting models; verify local disposal instructions; connect verified map coordinates and a map provider; connect ESP32 sensor firmware; and complete privacy/security testing.

Replace all sample dashboard metrics with actual measurements before using results in a competition or research report. Record methods, dates, sample sizes, uncertainty and limitations.
