# Lav et "share", som kun kan åbnes og bruges af eleven til højre for dig.
I resten af denne vejledning kalder jeg sidemanden <sidemand>, undtagen hvor han hedder gunni.

1. Sørg for at `samba` og `caja-share` er installeret på dit system.
  * brug enten `apt-get` eller _Software Butique_
    ```
    sudo apt-get install samba
    sudo apt-get install caja-share
    ```
2. Lav en mappe et velegnet sted, f.eks. på skrivebordet, til din sidemand, 

   kald den f.eks. `<sidemand>s mappe`
   
   ![højreklik på skrivebord](https://github.com/STU-IT/raspi17/raw/master/images/Sk%C3%A6rmbillede%20p%C3%A5%202017-08-24%2015-24-38b.png)
   ![gunni](https://github.com/STU-IT/raspi17/raw/master/images/Sk%C3%A6rmbillede%20p%C3%A5%202017-08-24%2015-27-07.png)

3. Højreklik på mappen, og vælg "Delingsindstillinger", og indstil mappen til at være delt.
   ![lokalmenu](https://github.com/STU-IT/raspi17/raw/master/images/Sk%C3%A6rmbillede%20p%C3%A5%202017-08-24%2015-44-31b.png)
   ![delingsskærm](https://github.com/STU-IT/raspi17/raw/master/images/Sk%C3%A6rmbillede%20p%C3%A5%202017-08-24%2015-46-09.png)
4. Opret en lokal linux-bruger til <sidemand>, på dit system. 
   ![menuen brugere og grupper](https://github.com/STU-IT/raspi17/raw/master/images/Sk%C3%A6rmbillede%20p%C3%A5%202017-08-24%2015-37-53b.png)
   ![opret bruger](https://github.com/STU-IT/raspi17/raw/master/images/Sk%C3%A6rmbillede%20p%C3%A5%202017-08-24%2015-39-12.png)

Enten aftaler du et password, som ikke er særlig hemligt, eller giv ham passwordet `kartoffel`.
   * brug enten programmet _"Brugere og grupper"_ / _"Users and groups"_ i menuen _System -> Administration_,  
   * eller brug `sudo adduser <sidemand>`  
     ![billede af sudo adduser gunni]()

5. Gør mappen til "ejet" af sidemandens gruppe

   Når du opretter en bruger får en automatisk en gruppe med samme navn. Det kan vi bruge til at give <sidemand> rettigheder, uden at du selv mister dit personlige ejerskab.

   ```
   sudo chown :<sidemand>
   ```
   ![chown i terminal]()

6. sudo chmod
   
   ![chmod i terminal]()

7. sudo smbpassword -a <sidemand>