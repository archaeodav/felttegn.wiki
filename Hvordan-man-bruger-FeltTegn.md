# Introduktion
Denne side vil have grundlæggende instruktioner til brug

## Sådan åbnes plugin
Du kan findes icon på værktøjslinje:
![](https://github.com/archaeodav/felttegn/blob/master/docs/screenshots/felt_tegn_icon.png?raw=true)

Eller findes FeltTegn i _Plugins_ menu:
![](https://github.com/archaeodav/felttegn/blob/master/docs/screenshots/felt_tegn_menu.png?raw=true)

# Brugergrænseflade
![](https://github.com/archaeodav/felttegn/blob/master/docs/screenshots/interface.png?raw=true)

## Input-fil
Her kan du vælge csv- eller tekstfiler til input (bemærk - du kan vælge flere filer).

## Koordinatsystem
Her kan du vælge koordinatsystem at du skal bruges. Standard er ETRS89 UTM zone 32N, der gælder for de fleste museer i Danmark, men hvis du arbejder i Bornholm, Østsjælland eller uden for Danmark kan du ændre dette.

## Destinationsmappe 
Her kan du vælge hvor data skal gemmes

## Opmålt af
Navn eller initialer af opmåler

## Dato
Her kan du indstille datoen opmålinger blev gennemført. Standard er dagens dato.

## Indstillinger 
### Eksportér til...
Her du kan vælg hvilken eksport filformat. Vi anbefeles GeoPackage eller Shapefile

### Tilføj til nuværende project?
Tilføj datoen til det åbne QGIS-projekt? 

### Opret kotefil med alle punkter
Generer en punktfil med alle mål?

## Eksempel 
![](https://github.com/archaeodav/felttegn/blob/master/docs/screenshots/example2.png?raw=true)

# Resultat 
![](https://github.com/archaeodav/felttegn/blob/master/docs/screenshots/example_data.png?raw=true)
Nu hver ompålings type i tekstfil har en lag i QGIS. Hvis de er fejl i denne lag det også generes en fejl lag

## Fejl lag
![](https://github.com/archaeodav/felttegn/blob/master/docs/screenshots/fejl.png?raw=true)
Denne fejl lag indeholder kun objekter at har fejl fra hver lag. Hvis de er ikke fejl de er intet fejl lag. De er tre forskellige fejl type:
1. Null identitet. Hvis Objecter her ikke en identifikator (f.eks anlægsnummer) sådan generes en fejl.
2. Dublet identifikator. Hvis identifikator er ikke unikt (igen, f.eks anlægsnummer) det er også en fejl
3. Geometri fejl. Problemer med anlægs geometri- 
![](https://github.com/archaeodav/felttegn/blob/master/docs/screenshots/fejl_geometry.png?raw=true)
![](https://github.com/archaeodav/felttegn/blob/master/docs/screenshots/fejl_amla%C3%A6g.png?raw=true)





