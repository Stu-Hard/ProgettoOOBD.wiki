## Tramite Release
1. Recarsi nella sezione `release` e scaricare l'ultima versione.
2. Eseguire lo script `Creazione_Tabelle.sql` sul proprio DBMS **POSTGRESQL**
3. Aprire il file `config.ini` e impostare i vari parametri. Un esempio di corretta compilazione del file è

![](https://github.com/MatteoRichardGaudino/imgrepo/blob/main/configurazione/Immagine%202021-02-04%20121553.png)

4. Fare doppio click sul file `.jar` o eseguire tramite `java -jar ...`
#### Attenzione il progetto è pensato e compilato per java 15. Per usare un'altra versione di java bisogna ricompilare il progetto.

***

## Tramite git clone
1. eseguire da shell `git clone https://github.com/Stu-Hard/ProgettoOOBD.git` in una cartella vuota.
2. eseguire `cd ProgettoOOBD`
3. Eseguire lo script `Creazione_Tabelle.sql` sul proprio DBMS **POSTGRESQL**
4. Compilare il file `config.ini` con le credenziali del database
4. eseguire `gradlew run`


