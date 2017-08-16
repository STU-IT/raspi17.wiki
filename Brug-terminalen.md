
#### Indhold  
[Piletaster og tab](#Piletaster)  
[ls](#ls)  
[cd](#cd)  
[mkdir](#mkdir)  
[rmdir](#rmdir)  
[rm](#rm)  
[mv](#mv)  
[man](#man)  
[sudo](#sudo)  
[chmod](#cdmod)  
[chown](#chown)  
[adduser](#adduser)  
[moduser](#moduser)  
[apt-get](#apt-get)  

<a name="Piletaster"/>

# Piletaster
## Kommando Historik
I terminalen kan du få dine seneste kommandoer frem igen ved at trykke på 
pil op ![pil op](http://iconbug.com/download/size/32/icon/3285/up-arrow-key/). Hvis du trykker flere gange, kan du bladre flere kommandoer tilbage.

Du kan bladre nedad igen, ved at trykke på pil ned ![pil ned](http://iconbug.com/download/size/32/icon/3282/down-arrow-key/).

Højre og venstre pil bevæger curseren frem og tilbage på linien, hvor du så kan slette eller taste nyt.

Du kan _søge_ i historikken ved at taste CTRL+R, og så taste nogen tegn fra den kommando du søger efter.

## Tab-completion
Generelt kan man mange steder færdiggøre (to complete) en del af en kommando, ved at taste TAB ![tab](https://vignette3.wikia.nocookie.net/uncyclopedia/images/d/d5/Tab_key.jpg/revision/latest?cb=20110507161424&format=original).

Hvis man mangler resten af en kommando, resten af et filnavn, eller en parameter til en kommando.
Hvis du f.eks. starter en kommando med `apt-get` og derefter taster tab to gange, vises en liste med alle de underkommandoer  der er til apt-get. `Install` er den vi bruger mest, så hvis du nu taster `i` og derefter tab, indsættes `nstall` automatisk så hele kommandoen nu er `apt-get install`. 

<a name="ls"/>

## `ls`
`ls`udskriver en liste af indholdet af en mappe.

Hvis du ikke skriver andet, så er det den mappe du står i.

Hvis du efterfølger `ls` med et navn på en mappe, en sti, f.eks. `ls /etc`, så udskrives indholdet af den mappe.

<a name="cd"/>

## `cd`
`cd`, _change directory_, skifter hvilket bibliotek du står i. 

Du kan både skrive relative stier, f.eks. `cd undermappe` og `cd ..`, eller absolutte stier f.eks. `cd /etc`.

<a name="mkdir"/>

## `mkdir`
Man laver nye mapper (på engelsk: directories), med `mkdir`.
```
mkdir mygames
```

<a name="rmdir"/>

## `rmdir`
Fjern en mappe med `rmdir`.
```
rmdir mygames
```

<a name="rm"/>

## `rm`
Fjern en, eller flere, filer med `rm`.
```
rm mitDokument.txt
```

<a name="mv"/>

## `mv`
Flyt eller omdøb en fil med `mv`.
```
mv mitDokument.txt undermappe/mitDokument.txt
```
flytter dokumentet til undermappen.
```
mv mitDokument.txt ugerapport.txt
```
omdøber `mitDokument.txt` til `ugerapport.txt`

<a name="man"/>

## `man`
Læs manualsider om kommandoer
```
man mkdir
```

<a name="nano"/>

# `nano`
`nano` er en lille editor til at bruge i konsolvinduet.
```
nano /etc/hostname
```
Åbner `/etc/hostname` i editoren.
Husk du skal have rettigheder til at skrive i filen, for at gemme den. Ellers brug `sudo`.

<a name="sudo"/>

## `sudo`
Tillader at man udfører kommandoer som `root`.
Man skriver `sudo ` foran kommandoen:
```
sudo adduser bent
```

For at bruge `sudo`, skal man være medlem af gruppen `sudo`.
Se moduser.

<a name="chmod"/>

## `chmod`

<a name="chown"/>

## `chown`

<a name="adduser"/>

## `adduser`
Nye brugere kan oprettes med `adduser svend`, som opretter brugeren svend.

Man promptes for svends password.

<a name="moduser"/>

## `moduser`
Med `moduser` kan man ændre bruger indstillinger. F.eks. til føje en brugeren til en gruppe:
```
sudo moduser -aG sudo soren
```
dette tilføjer (adder) brugeren `soren` til gruppen `sudo`


<a name="apt-get"/>

## apt-get
