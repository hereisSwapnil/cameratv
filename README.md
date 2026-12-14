<div align="center">
  <img src="assets/logo.png" alt="CameraTV" width="112" />

  # CameraTV

  **Watch local RTSP security cameras on Android TV.**

  A simple multi-camera viewer with remote navigation and automatic reconnects.
</div>

## Screenshots

These are illustrative mockups with fictional camera names and visuals, not live camera feeds.

<p align="center">
  <img src="assets/screenshots/camera-grid.svg" alt="Illustrative CameraTV four-camera grid" width="720" />
</p>

<p align="center">
  <img src="assets/screenshots/camera-focus.svg" alt="Illustrative CameraTV focused camera view" width="720" />
</p>

## Configure cameras

Copy the sample file and add your camera details:

```sh
cp cameras.sample.json cameras.json
```

Each camera can use a full RTSP `url`, or separate connection fields:

```json
{
  "cameras": [
    {
      "id": "cam1",
      "name": "Front Gate",
      "ip": "192.168.1.20",
      "port": 554,
      "username": "your_username",
      "password": "your_password",
      "path": "/stream1",
      "audio": false
    }
  ]
}
```

Keep `cameras.json` private; it is ignored by Git. Connect the TV with ADB, then install and load the config:

```sh
./scripts/connect.sh <tv-ip>
./scripts/deploy.sh
```

To apply later config edits without restarting the app, run `./scripts/push_cameras.sh`.

## Remote controls

- **D-pad:** move between cameras
- **OK / Enter:** toggle audio for the selected camera
- **Back:** exit

Requires Android TV / Google TV running Android 8.0 or newer.
