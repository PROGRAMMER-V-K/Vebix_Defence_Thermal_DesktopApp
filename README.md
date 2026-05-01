# SensorDesk

SensorDesk is a Windows desktop application for loading, inspecting, and exporting thermal sensor CSV data. It is built with Python, PySide6, pandas, and pyqtgraph, with a packaging path for PyInstaller.

## Features

- Load CSV files with six temperature sensors.
- Drag and drop CSV files into the window.
- Select sensors, switch between combined and separate views, and export charts.
- Configure sub-system profile, sample rate, sample period, smoothing window, and alarm limit.
- Resample the displayed/exported data from the configured sample period so operators can see the acquisition profile immediately.
- Remember last window size, folder, file, and acquisition settings.

## Folder Structure

```text
SensorDesk/
|-- main.py
|-- requirements.txt
|-- ui/
|   |-- __init__.py
|   `-- main_window.py
|-- services/
|   |-- __init__.py
|   `-- csv_loader.py
|-- widgets/
|   |-- __init__.py
|   `-- chart_widget.py
|-- utils/
|   |-- __init__.py
|   `-- settings.py
`-- assets/
```

## Demo Data

`sample_sensor_data.csv` contains 103 one-second samples. Load it and change the sample period from `1000 ms` to `5000 ms` or `10000 ms` to see the displayed sample count and chart update.

## Install

Python 3.12+ is recommended.

```powershell
python -m pip install -r requirements.txt
```

## Run Locally

```powershell
python main.py
```

## CSV Format

The first column should contain timestamps and the next six columns should contain sensor temperature values.

```csv
timestamp,sensor1,sensor2,sensor3,sensor4,sensor5,sensor6
2026-04-29 10:00:00,25,26,24,27,28,25
2026-04-29 10:01:00,25.1,26.2,24.4,27.1,28.1,25.2
```

Header variants such as `temp1`, `Sensor_1`, `S1`, `T1`, `channel1`, and `probe1` are normalized automatically.

## Build EXE

Recommended Windows command:

```powershell
python -m PyInstaller --onefile --windowed --name SensorDesk --collect-all pyqtgraph --collect-all pandas --hidden-import pyqtgraph.exporters main.py
```

Short form, if `pyinstaller` is already on PATH:

```powershell
pyinstaller --onefile --windowed --name SensorDesk --collect-all pyqtgraph --collect-all pandas --hidden-import pyqtgraph.exporters main.py
```

The generated executable will be in `dist\SensorDesk.exe`.
