# Knæk passwords
 
Du skal gætte password'et til en zip-fil, der er krypteret med password.
Metoden vi bruger er baseret på at gætte med forskellige passwords, indtil vi finder et der virker.

Se [Violent Python, Chapter 1](https://github.com/STU-IT/raspi17/raw/master/Python/Chapter%201%20-%20Violent%20Python%20-%20A%20Cookbook%20for%20Hackers%2C%20Forensic%20Analysts%2C%20Penetration%20Testers%20and%20Security%20Engineers.pdf), side 20 og frem.  
Du skal også bruge filen [CH1.zip](https://booksite.elsevier.com/9781597499576/content/CH1.zip), som indeholder filerne du skal bruge.

I teksten omtales nogle systemfiler på *nix systemer. Dem kan du finde i `/etc` på RaspberryPi'en.  
Prøv:
```
cat /etc/passwd
```
Bemærk at der ikke længere er nogen krypterede passwords i filen. Linux og Unix folkene har ændret praksis, pga. disse sårbarheder.  
Hvis vi kigger i `/etc/shadow` kan vi se at der _stadig er_ krypterede passwords der. Nu dog stærkere krypterede.
 

