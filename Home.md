Welcome to the gt7_cockpit_scripts wiki!

These Scripts are based on gt-telem and supposed to control a car dashboard (Opel Astra G) with data from GT7.
Since im a beginner and not really sure about what am doing here, this is more of a documentation for myself.


Hardware used: 
* Raspberry Pi 4B, 8GB (RaspberryPi OS Bookworm)
* Dashboard Opel Astra G Coupé/Convertible 


# Preparations (with a fresh installed RaspberryPi OS)

## 1. Disable some packet managing (i guess)

ℹTo prevent Errors installing gt-telem via pip i had to run this command:

`sudo rm /usr/lib/python3.11/EXTERNALLY-MANAGED`

ℹDont worry, theres already a Backup there, which can be restored by typing:

`sudo cp /usr/lib/python3.11/EXTERNALLY-MANAGED.orig /usr/lib/python3.11/EXTERNALLY-MANAGED`

## 2. Installing [gt-telem](https://github.com/RaceCrewAI/gt-telem):
`pip install gt-telem`




