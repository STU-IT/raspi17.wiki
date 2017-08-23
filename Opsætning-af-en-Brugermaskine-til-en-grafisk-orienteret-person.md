# Opdatering af systemet UbuntuMate
Vi har oplevet problemer med at opdatere systemet. 

Både med GUI programmet `Software Updater` og med kommandoerne
```
sudo apt-get update
sudo apt-get upgrade
```
giver problemer.

Der mangler plads på `/boot` partitionen, og opgraderingen til `firefox` virker ikke.

## Pladsmangel på `boot`partition
Dette kan løses på to måder:
  * Vi kan ryde op på `/boot` med 
    - `sudo apt autoremove --purge`, 
    - og derefter køre `bleachbit` fra __Software Boutiqe__.
  * Vi kan også skaffe mere plads på boot`partitionen med `parted`
    Dette kræver at man booter op på et andet SD kort, end det som du bruger og skal ændre (spørg Søren)

Nu kan vi køre disse:
```
sudo apt-get update
sudo apt-mark hold firefox
sudo apt-get upgrade
```
Kommandoen `apt-mark hold firefox` holder opdateringer af firefox tilbage, så den forbliver på den version der var installeret.

Hvis du allerede har upgraderet `firefox` kan du nedgradere til version 45-noget, med 
```
sudo apt-get remove firefox
sudo apt-get install firefox=45.0.2+build1-0ubuntu1
```

