# Headless mode
For at køre en Raspberry Pi helt uden andet end netværks adgang, skal man sørge for at, 
* den er tilsluttet nettet
  - enten WIFI
  - eller Ethernet
* den svarer på fjernstyringsprotikoller
  - ssh
  - rdp

Fra Raspberry Pi's dokumentation: (https://www.raspberrypi.org/documentation/remote-access/)

## Google er din ven
Søg f.eks [how to enable ssh on raspberry pi without keyboard](https://www.google.dk/search?q=how+to+enable+ssh+on+raspberry+pi+without+keyboard&oq=how+to+enable+ssh+on+raspberry+pi+&aqs=chrome.3.69i57j0l5.20796j0j1&sourceid=chrome&ie=UTF-8)

Jeg er synes godt om disse svar:
+ ssh (https://hackernoon.com/raspberry-pi-headless-install-462ccabd75d0)
+ wifi og ssh (https://caffinc.github.io/2016/12/raspberry-pi-3-headless/)
+ rdp? Any one?

# På din bærbare
For at koble op på din Raspberry Pi, fra en windows computer eller andet, skal du bruge nogen programmer der kan snakke med de to protokoller nævnt her over, ssh og vnc.
+ til ssh: 
  - [putty](http://www.putty.org/)
  - eller noget andet (se google)
+ til vnc, 
  - enten [realVNC](https://www.realvnc.com/)
  - eller [realVNC som chrome extension](https://chrome.google.com/webstore/detail/vnc%C2%AE-viewer-for-google-ch/iabmpiboiopbgfabjmgeedhcmjenhbla/related)
  - eller en anden vnc'er (se google)

