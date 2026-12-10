# isdt_air8_local

Image to simulate isdt update server with updated firmware for ISDT air8

## Steps:

1. add hosts record `127.0.0.1 www.isdt.co` to hosts files (osx: `/etc/hosts`, windows: `C:\Windows\System32\drivers\etc\hosts`)
2. start docker container that will serve firmware `docker compose build && docker compose up`
3. command above will create a directory `ssl` in current directory with self-signed certificate that 
you must add as trusted (usually just double click on crt file and accept to install)
4. Then just run ISD GO tool and it will use your local server (sometimes i have to click twice: first to restart charger into update mode and then again to initiate update)

## Changes

- **Reduced ENTER sensitivity** — prevents accidental activation when touching adjacent buttons.
- **Improved DOWN hysteresis** — makes long-press and fast scrolling more stable.
- **Improved dynamic calibration** — prevents sudden baseline changes and disables recalibration while a button is pressed.
- **Gradual baseline adjustment** — compensates for slow environmental changes.