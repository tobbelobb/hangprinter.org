# hangprinter.org

Plain static HTML/CSS/JS source and deployment repo for https://hangprinter.org (GitLab Pages on `master`).

## Editing the website

Edit HTML, CSS, JS, images, and videos directly in this repository, preview locally with any static HTTP server (e.g. `python3 -m http.server`), then `git commit` and `git push` to `master`.

## Updating the embedded 3D simulator (`/hp-sim-3d/`)

The simulator iframe at `/hp-sim-3d/` and its runtime assets (`wasm/`, `usd_scenes/`, `gcode/`, `RRF_CAN_commands/`, `mcu_commands/`, `klipper/`, `RRF/`) are built and synced from the sibling `../hp-sim5` repository:

```sh
cd ../hp-sim5
./deploy-hangprinter-org.sh
```

That script updates only the simulator directories and leaves all website pages, CSS, JS, images, and videos untouched.
