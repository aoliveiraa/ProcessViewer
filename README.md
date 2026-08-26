# Network Process Viewer

Lightweight standalone tool for analyzing Network JSON files.

This application allows users to load a Network JSON file, visualize process information, search, sort data, and export results to CSV without requiring any additional installation or dependencies.

---

## Features

✅ JSON upload

✅ Process visualization

✅ Search and filtering

✅ Column sorting

✅ Instance and Process counters

✅ Running plugins visualization

✅ CSV export

✅ Responsive interface

✅ No installation required

---

## Screenshot

![Network Process Viewer

## How to Use

### 1. Open the application

Open:

```text
ProcessViewer.html
```

using any modern browser:

- Microsoft Edge
- Google Chrome
- Mozilla Firefox

---

### 2. Load a Network JSON

Click:

```text
Choose File
```

Select your Network JSON file.

Example:

```text
US02092GSC02-network-20260813000107660.json
```

---

### 3. Review Results

After loading the file the application automatically displays:

- Number of Instances
- Number of Processes
- Process Details

Available columns:

| Column | Description |
|----------|----------|
| Instance | Instance Name |
| PID | Process ID |
| Process | Process Name |
| Memory MB | Memory Usage |
| CPU | CPU Usage |
| Running | Running Components / Plugins |

---

### 4. Search

Use the search box to filter information.

Examples:

```text
NpSharp.App
```

```text
Raven.Server
```

```text
US02092POS02
```

---

### 5. Sort

Click any column header to sort data:

- Ascending
- Descending

Supported columns:

- Instance
- PID
- Process
- Memory MB
- CPU
- Running

---

### 6. Export CSV

Click:

```text
📥 Export CSV
```

The application generates:

```text
NetworkProcesses.csv
```

---

## Expected JSON Structure

```json
{
  "instances": [
    {
      "instanceName": "US02092POS02",
      "instanceData": {
        "systemStatus": {
          "processes": []
        }
      }
    }
  ]
}
```

---

## Project Structure

```text
NetworkProcessViewer/
│
├── ProcessViewer.html
├── README.md
└── docs/
    └── screenshot.png
```

---

## Technologies

- HTML5
- CSS3
- JavaScript (Vanilla)

---

## Purpose

This tool was created by extracting and simplifying the process analysis functionality originally developed for the Performance Analyzer project, providing a lightweight standalone utility focused on Network JSON analysis.

---

## Version

```text
Version 1.0
```

---

## Future Improvements

- Excel Export (XLSX)
- Plugins View
- Database View
- Memory Consumption Dashboard
- Drag & Drop Upload
- Dark Mode
