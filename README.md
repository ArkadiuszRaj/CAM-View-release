# CAM View

Shows the live image of an industrial camera in the browser and the numbers to judge it by:
a histogram and statistics of the whole frame, saturated pixels marked, the value under the
pointer; the camera's GenICam features (exposure, gain, the region of the sensor…) are set
in the window. One of the View family of programs (Start View starts them).

![The CAM View window](img/okno.png)

**State:** the window, the server and the grabber work through VantaStack RT (`u3v-sdk`, a
submodule in `grabber/vanta`). Everything is tested against the SDK's virtual test-pattern
camera (`--demo`: 1920 × 1200, Mono8/12/16, a sensor-like test scene or exact digital
ramps). USB3 Vision cameras are listed when found, but nothing here has been run against a
real camera yet, and GigE Vision cameras are not listed. The plan:
docs/plan.md (in Polish).

- **Grabber**: a C++ process (`grabber/`) owns the camera, counts every frame, measures the
  frames it previews and sends the window only the part and the size it draws, at most 30
  previews a second.
- **Image**: fit, 1:1, zoom about the pointer by wheel or two fingers; zoomed in, the
  visible part comes at full resolution and a sensor pixel is a block.
- **Features**: the camera's settings by category, each with the control of its kind;
  bounds that move with other features are followed.
- **Histogram and statistics** of the whole frame at the camera's own depth.
- **Recording**: every frame of the stream to one file by a writer thread of its own, with
  lost frames and free space shown; a recording is played back as a camera.
- **Region of interest** drawn on the image; **settings files**: every settable feature
  saved to JSON and loaded back with a report of what the camera did with each.
- **Measure**: a region drawn on the image gives mean, deviation, signal to noise and a
  sharpness trace for focusing; a line gives the profile along it. From the frame itself.
- **Capture**: the whole frame at the camera's depth to TIFF, FITS, DNG, PNG or PGM with the camera's
  settings in the file; a snapshot, a series (every frame or one an interval, lost frames
  counted), and a ladder that steps a feature through its values and writes at each.
- English and Polish; a mouse or a finger.

## Installing

The packages are in the releases of
[CAM-View-release](https://github.com/ArkadiuszRaj/CAM-View-release/releases), for Linux
(x86_64), each with a bundled Node.js and the grabber; Start View installs and updates CAM View
from there by itself, and the program offers its own updates (the box at the bottom right).

- `cam-view_<version>_amd64.deb`: `sudo apt install ./cam-view_…deb` (/opt/cam-view, the
  command `cam-view`, the menu entry);
- `cam-view-<version>-x86_64.AppImage`: no installation, `chmod +x` and run it.

The manual as PDF:
[CAM-View-manual.pdf](https://github.com/ArkadiuszRaj/CAM-View-release/releases/latest/download/CAM-View-manual.pdf),
[CAM-View-podrecznik.pdf](https://github.com/ArkadiuszRaj/CAM-View-release/releases/latest/download/CAM-View-podrecznik.pdf).

Built on Ubuntu 24.04: glibc 2.38 or newer (Ubuntu 24.04, Debian 13, Fedora 39 and later).
The `.deb` installs a udev rule (`/lib/udev/rules.d/70-cam-view-usb3-vision.rules`) that gives
every USB3 Vision camera to the user at the computer and to the group `plugdev`; with the
AppImage the rule is put in by hand, as the manual (chapter 3) and the program say. There are no Windows and macOS packages yet: the grabber is C++ on libusb and
libzip, built here for Linux only. The packages are built by `make packages` (`make deb`,
`make appimage`).

## Running it

The SDK submodule (`grabber/vanta`, VantaStack) is a private repository: without access to
it the grabber is not built, and the tests that need it are skipped. The family's shared code
(the window, the update, the interface manifest) is the submodule `src/view-shell`, the public
View-Shell repository.

```sh
git submodule update --init   # or let make do it
make                          # src/view-shell, npm ci, the build, the grabber (g++ 13 or newer,
                              # libusb-1.0 and libzip development files)
node bin/cam-view.js --demo   # opens the browser, with the test-pattern camera
```

Node.js 22.13 or newer. The manual, also in the program (**Help**, F1):
docs/manual.md, in Polish docs/podrecznik.md.

```sh
make test    # the type check, vitest, the grabber's own checks
make e2e     # the window in Chromium, a mouse and a tablet's touch
```

The browser of `make e2e` is found by View-Shell's `chromiumPath`
(`src/view-shell/tools/chromium.mjs`): the one of `VIEW_CHROMIUM` (the family's variable),
`CAM_VIEW_CHROMIUM` or `START_VIEW_CHROMIUM`, else playwright-core's own, else the newest
installed in `~/.cache/ms-playwright`.

The manual test plan (in Polish): docs/testy-manualne.md, use cases in
the order one works, each marked for an agent (Linux, Playwright on Xvfb, the test-pattern
camera) or a person (a real USB3 Vision camera, unplugging it, real touch); the cases shared by
the View family are in View-Shell's `docs/testy-manualne-wspolne.md`, the checklist on the
hardware in docs/sprzet.md.

## Licence

Copyright © 2024–2026 Arkadiusz Raj. Freeware: free to use, also commercially, and to pass on
unmodified; no warranty. The full text: [LICENSE](LICENSE); the components of other authors in
a package and their licences (Node.js, fastify, React; the grabber's libusb-1.0, LGPL-2.1+, a
separate library beside it, and libzip, BSD-3-Clause): its THIRD-PARTY-NOTICES.
