# Hub System - Operations Sorting & Bagging

A modern, responsive web application designed for high-efficiency hub operations, featuring real-time logging to Google Sheets.

## Key Features

- **Real-time Logging**: All primary and secondary scans are logged instantly to a Google Sheet (OJT tab).
- **Secondary Bin Tracking**: Integrated workflow for suggested bin assignment and scan confirmation.
- **Refresh Protection**: Built-in safeguard prevents accidental page refreshes during active operations.
- **Mobile Optimized**: Clean, high-contrast UI tailored for handheld scanner devices.
- **Zero Login Friction**: Credentials managed via local authentication for rapid station handover.

## Setup & Configuration

1. **Google Sheets Integration**: 
   - Update the `GOOGLE_SCRIPT_URL` in `index.html` with your deployed Google Apps Script Web App URL.
   - Follow the instructions in the `google_sheets_setup.md` for sheet structure and script code.

2. **Deployment**:
   - This is a standalone HTML application. You can host it on GitHub Pages, Vercel, or simply open `index.html` in any modern browser.

## Technologies Used

- Vanilla HTML5/CSS3
- Modern JavaScript (ES6+)
- Google Apps Script (Backend Logging)
- Google Sheets (Data Storage)
