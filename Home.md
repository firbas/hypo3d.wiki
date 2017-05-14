Notes on using HYPO3D will be written mainly in Czech. You can add notes in both English and Czech.

The HYPO3D program is used  in Institute of Physics of the Earth, Masaryk University in Brno.
The program has been in use for 30 years and continues to be maintained for documentation purposes.

***

Původní dokumentace programu je ve zprávě [Firbas P., Werl M.: HYPO3D, rev. 9.00. 
Lokalizace ve 3D blokovém prostředí. Etapová zpráva. Geofyzika n.p., Brno 1988]
(https://github.com/firbas/hypo3d/blob/master/doc/hypo3d_Werl.pdf)

Při úpravách programu, které provedl v roce 1997 Libor Vejmělek a Vladimír Dvořák, došlo ke změnám
ve způsobu spouštění programu a k úpravám formátu souboru, který definuje rychlostní model.

## Spouštění programu hypo3d ##
Program se spouští se třemi parametry:  
`-i`vstupní soubor (hypofile)
`-o`výstupní soubor (hyp3)
`-m`soubor s modelem (xxx_3d_a.mod)  
Všechny soubory se zadávají i s plnou cestou, případně s umístěním od aktuálního adresáře.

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
4. řádek: Xo [km] - počátek modelových souřadnic vůči mapovým
5. řádek: "model error" "reading error"
6. řádek: úhel k severu vůči modelovým souřadnicím (-azimut)
7. řádek: počet stanic

### Seznam stanic a jejich souřadnic
Následuji záznamy s údaji o stanicích. Každý záznam je na jednom řádku
a obsahuje tyto položky oddělené mezerou:
- Název stanice (musí být v apostrofech)
- Polohové souřadnice X, Y a nadmořskou výšku. Souřadnicový systém S-JTSK (Křovák) ale v jednotkách \[km\].
- Staniční korekce. Přičítá se k vypočtenému času průchodu.

### Soubor definice povrchu

Soubor modelu obsahuje pouze odkaz na soubor s definicí povrchu.
Řádek s názvem souboru s definicí povrchu následuje za seznamem stanic. Uvádí se název souboru se celou cestou, uzavřený v apostrofech.

Vlastní soubor s definicí povrchu má následijící strukturu:
Povrch je ovzorkovám v obdélníkové síti Nx x Ny bodů. Síť je rovnoběžná s mapovým souřadnicovým systémem, krok vzorkování nemusí být pravidelný. 
- na prvním řádku se uvede počet vzorkovacích uzlů Nx, Ny ve směru os X a Y.
- řádky s Nx souřadnicemi X, S-JTSK \[km\]
- řádky s Ny souřadnicemi Y, S-JTSK \[km\]
  Souřadnice se uvádějí ve tvaru 13F6.0. Tzn. na řádku je
  maximálně třináct reálných čísel na nula desetiných míst zabírající 6 znaků.
  Pokud číslo je kratší, musí se doplnit mezerami.
- následuje řádek s parametrem napjatosti spline plochy
- nadmořské výšky povrchu v jednotkách \[km\], Ny řádků, Nx hodnot na každém řádku. Výše uvedené souřadnice X se přiřazují zleva doprava a ! souřadnice Y od spodního řádku k hornímu řádku !
  
