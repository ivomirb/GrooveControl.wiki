While running Groove Control on Raspberry Pi is not officially supported, it has been confirmed to work on Pi 4.

Run the following command in bash

`
curl -sL https://raw.githubusercontent.com/ivomirb/GrooveControl/master/build/rpi/pi-install.sh | bash -
`

It will update the OS, then install git and node 24. Then it will download the repo from GitHub, build it locally, and create start menu and desktop icons.