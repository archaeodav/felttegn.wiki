# Introduktion
På denne side findes de grundlæggende instruktioner til brug af FeltTegn

## Sådan åbner du plugin'et
Klik på FeltTegn-ikonet i værktøjslinjen:
![](https://github.com/archaeodav/felttegn/blob/master/docs/screenshots/felt_tegn_icon.png?raw=true)

Eller via dropdown i menuen Plugins:
![](https://github.com/archaeodav/felttegn/blob/master/docs/screenshots/felt_tegn_menu.png?raw=true)

# Brugergrænseflade
![](https://github.com/archaeodav/felttegn/blob/master/docs/screenshots/interface.png?raw=true)

## Input-fil
Her kan du vælge csv- eller tekstfiler til input (bemærk - du kan vælge flere filer).

## Koordinatsystem
Her kan du vælge hvilket koordinatsystem data er opmålt i. Standard er ETRS89 UTM zone 32N, der gælder for de fleste museer i Danmark, men hvis du arbejder på Bornholm, i Østsjælland eller uden for Danmark kan du ændre koordinatsystemet.

## Destinationsmappe 
Her kan du vælge hvor data (shp, tab, etc.) skal gemmes.

## Opmålt af
Navn eller initialer af opmåler

## Dato
Her kan du indstille datoen opmålinger blev gennemført. Standard er dagsdato.

## Indstillinger 
### Eksportér til...
Her du kan vælge hvilket filformat data skal eksporteres til. Vi anbefeler GeoPackage eller Shapefile

### Tilføj til nuværende projekt?
Tilføjer opmålingsdata i det aktuelle kortvindue  

### Opret kotefil med alle punkter
Generer en punktfil med alle atributter

## Eksempel 
![](https://github.com/archaeodav/felttegn/blob/master/docs/screenshots/example2.png?raw=true)

# Resultat 
![](https://github.com/archaeodav/felttegn/blob/master/docs/screenshots/example_data.png?raw=true)
Der er nu genereret et lag for hver opmålingstype (angivet i -KODE på controlleren). Hvis der er fejl i nogle af lagene, generes også et fejl lag.

## Fejl lag
![](https://github.com/archaeodav/felttegn/blob/master/docs/screenshots/fejl.png?raw=true)
Fejl lag indeholder objekter hvor der er fundet fejl fra de forskellige lag. Hvis der ikke er fundet fejl, vil der ikke blive oprettet et fejl lag. Der er pt. tre forskellige fejl typer:
1. Null identitet. Hvis Objecter her ikke en identifikator (f.eks anlægsnummer) sådan generes en fejl.
2. Dublet identifikator. Hvis identifikator er ikke unikt (igen, f.eks anlægsnummer) det er også en fejl
3. Geometri fejl. Problemer med anlægs geometri- 
![](https://github.com/archaeodav/felttegn/blob/master/docs/screenshots/fejl_geometry.png?raw=true)
![](https://github.com/archaeodav/felttegn/blob/master/docs/screenshots/fejl_amla%C3%A6g.png?raw=true)





