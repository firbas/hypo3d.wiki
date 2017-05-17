Struktura souboru s modelem a seznamem stanic
--------------------------------------------
Soubor s modelem se označuje příponou \*.mod
a je složen ze čtyř částí:
1. Prvních 7 řádků obsahuje základní parametry modelu
2. Seznam seismických stanic a jejich souřadnic
3. Odkaz na soubor definice povrchu
4. Rychlostní model
### Základní parametry modelu ###
1. řádek: poměr Vp/Vs
2. řádek: úhel natočení modelových souřadnic vůči mapovým
3. řádek: Xo [km] - počátek modelových (lokálních) souřadnic vůči mapovým (Křovák)
4. řádek: Yo [km] - počátek modelových souřadnic vůči mapovým
5. řádek: "model error" "reading error"
6. řádek: úhel k severu vůči modelovým souřadnicím (-azimut)
7. řádek: počet stanic

### Seznam stanic a jejich souřadnic

Následuji záznamy s údaji o stanicích. Každý záznam je na jednom řádku
a obsahuje tyto položky oddělené mezerou:

* Název stanice (musí být v apostrofech)
* Polohové souřadnice X, Y a nadmořskou výšku. Souřadnicový systém S-JTSK (Křovák) ale v jednotkách \[km\].
* Staniční korekce. Přičítá se k vypočtenému času průchodu.

### Soubor definice povrchu

Soubor modelu obsahuje pouze odkaz na [soubor s definicí povrchu](file_surface).
Řádek s názvem souboru s definicí povrchu následuje za seznamem stanic. Uvádí se název souboru s celou cestou, uzavřený v apostrofech.

### Rychlostní model

Geometrie rychlostního modelu je popsaná v lokálních (modelových) souřadnicích, jejichž vztah k mapovým
souřadnicím je určený souřadnicemi počátku a úhlem natočení uvedenými na 2. až 4. řádku souboru s modelem 
(viz. výše [Základní parametry modelu](#základní-parametry-modelu) )

Prostor modelu je rozčleněn navzájem rovnoběžnými rovinami, kolmými k osám modelových souřadnic Xm, Ym, Zm.
Takto vzniklým kvádrům je přiřazena rychlost šíření podélných seismických vln v jednotkách \[km/s\].
V souboru s modelem jsou údaje:

* počet vrstev Nx, Ny, Nz ve směru Xm, Ym, Zm, ve smyslu počet řezných rovin k dané ose + 1
* Nx-1 souřadnic, ve kterých řezné roviny protínají osu Xm, jednotky \[km\]
* Ny-1 souřadnic, ve kterých řezné roviny protínají osu Ym
* Nz-1 souřadnic, ve kterých řezné roviny protínají osu Zm.
   Osa Zm je orientovaná vzhůru, tedy hloubky se udávají jako záporná čísla.
* Hodnoty rychlostí se uvádějí v jednotkách \[km/s\] ve vertikálních profilech,
   pro kvádry vymezené stejnými souřadnicemi Xm, Ym, v pořadí od nejhlubší vrstvy směrem k povrchu.
   Hodnoty rychlosti se vypisují po ose Zm (na řádku), následně po ose Xm (řádky za sebou), 
   nakonec po ose Ym (odstavce řádků). 
   Řádky jednotlivých vertikálních rychlostích profilů jsou proloženy komentářovými řádky,
   při změně souřadnice Xm jedním, při změně obou souřadnic Xm, Ym dvěma a komentářovými řádky.
   Formát zápisu je nejlépe patrný z [příkladu zápisu rychlostního modelu](webnet.mod)

