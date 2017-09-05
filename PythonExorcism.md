# Python Exorcism
er en samling af små (og store) øvelser i programmering med python. (Faktisk har de øvelserne til mange sprog...)   
Hver øvelse har en test det kan afgøre om opgaven er løst rigtigt. Når opgaven er løst kan man `submit`te den til __exorcism__ og få kredit, og den næste opgave.
Exorcism kræver installation af en del tools, og det er en lidt besværlig procedure, men det kan løses :-)

Se mere på <http://exercism.io/languages/python/about>

## Installation på linux og raspberry pi

### Kommando-Linie-Interface (CLI)
<http://exercism.io/clients/cli>

Hent den her <https://github.com/exercism/cli/releases/download/v2.4.1/exercism-linux-arm-v7.tgz>  

Skift til mappen `Hentet`
```
cd ~/Hentet
```
(eller hedder den måske `~/Download` eller noget andet?)  

Udpak
```
tar -xzvf exercism-linux-32bit.tgz
```
Kopier på plads, og lav path til filerne:
```
mkdir ~/bin
mv exercism ~/bin/
export PATH=$HOME/bin:$PATH
```
Læg pathet ind i din `.bashrc` så den også indlæses næste gang du skal bruge __exorcism__:  
```
echo 'export PATH=$HOME/bin:$PATH' >> ~/.bashrc
```
Nu skal du oprette et login på __exorcism.io__ <http://exercism.io/account/key>
Kopier registreringsnøglen ind her hvor der står `YOUR_API_KEY`:   
```
exercism configure --key=YOUR_API_KEY
```
Det er nice at have tab completion i CLI'en, så vi henter definitionerne:
```
mkdir -p ~/.config/exercism/
curl http://cli.exercism.io/exercism_completion.bash > ~/.config/exercism/exercism_completion.bash
```
og indsæt i `~/.bashrc` følgende med `nano`:
```
if [ -f ~/.config/exercism/exercism_completion.bash ]; then
  . ~/.config/exercism/exercism_completion.bash
fi
```
med 
```
nano ~/.bashrc
```
 
## Opgaveløsning