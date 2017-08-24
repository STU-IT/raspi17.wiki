# Lav et "share", som kun kan åbnes og bruges af eleven til højre for dig.
1. Sørg for at `samba` og `caja-share` er installeret på dit system.
  * brug enten `apt-get` eller _Software Butique_
    ```
    sudo apt-get install samba
    sudo apt-get install caja-share
    ```
2. Lav en mappe et velegnet sted, f.eks. på skrivebordet, til din sidemand t.h.
3. Højreklik på mappen, og vælg "Delingsindstillinger", og indstil mappen til at være delt.
4. Opret en lokal linux bruger til din sidemand, på dit system. Enten aftaler du et password, som ikke er særlig hemligt, eller giv ham passwordet `kartoffel`.
   * brug enten programmet _"Brugere og grupper"_ / _"Users and groups"_ i menuen _System -> Administration_,  
   * eller brug `sudo adduser <sidemand>`
5. Gør mappen til "eget" af sidemandens gruppe
   Når du opretter en bruger får en automatisk en gruppe med samme navn
   ```
   sudo ...
   ```
6. sudo chmod
7. sudo smbpassword -a <sidemand>