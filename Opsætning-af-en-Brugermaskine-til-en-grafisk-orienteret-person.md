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
  * Vi kan ryde op på `/boot` med `sudo apt autoremove --purge`, og der efter køre `bleachbit` fra __Software Boutiqe__.
  * Vi kan også skaffe mere plads på boot`partitionen med `parted`
    Dette kræver at man booter op på et andet SD kort, end det som du bruger og skal ændre (spørg Søren)

