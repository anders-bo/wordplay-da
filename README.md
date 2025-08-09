# wordplay-da
Dansk ordliste og bogstavsfordeling til brug i spillet [Word Play](https://store.steampowered.com/app/3586660/Word_Play/) baseret på [fuldformsordlisten fra Den Danske Ordbog](https://korpus.dsl.dk/resources/details/ddo-fullforms.html) udgivet af Det Danske Sprog- og Litteraturselskab dateret 2023-10-11 med følgende fjernet:

* Dubletter (vist nok)
* Ord med andre tegn end a-z, dvs. f.eks.
    * Ord med accenttegn, da de ikke har brikker i spillet
    * Ord med store bogstaver, da de typisk vil være egennavne
    * Ord med punktum, bindestreg, tal eller lignende
* Ord med ordklassen "fork." (forkortelse)
    * Bemærk at visse ord som pc, tv og edb er opgivet som substantiver (navneord), og dermed stadig er med, selvom de oprindeligt var forkortelser

I alt indeholder `customdictionary.txt` 626.955 ord, der har en længde mellem 1 og 35 bogstaver ("menneskerettighedsorganisationernes").

Filen `customletterbag.txt` indeholder point for og en fordeling af bogstaver lavet ud fra hvor mange gange bogstaverne bruges i ordene i ordlisten, vægtet efter ordenes længde. Den er ikke spiltestet eller balanceret grundigt.

Man kan også lave en selv efter forskrifterne i den officielle guide (linket herunder). Bemærk at eksemplet her i repoet også har Q- og W-brikker (én af hver) mens både Scrabble og Wordfeud udelader dem.

Den oprindelige engelske version bruger 96 brikker, men spillet fungerer også med andre antal. Versionen i repoet her bruger f.eks. 99.

## Installation
Følg [den officielle guide](https://store.steampowered.com/news/app/3586660/view/521970822705840562?l=english) og læg `customdictionary.txt` og `customletterbag.txt` her fra repoet ind i mappen.

Slet filerne fra mappen for at afinstallere og vende tilbage til den oprindelige engelske version.

Filerne er testet med version 1.082.

## Bemærk

Dette udskifter kun ordlisten og fordelingen af bogstavbrikkerne, og at de andre dele af spillet stadig er på engelsk. Desuden ændres _modifiers_ og _gifts_ heller ikke.
