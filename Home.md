Notes on using HYPO3D will be written mainly in Czech. You can add notes in both English and Czech.

The HYPO3D program is used  in Institute of Physics of the Earth, Masaryk University in Brno.
The program has been in use for 30 years and continues to be maintained for documentation purposes.

***

Původní dokumentace programu je ve zprávě 
[Firbas P., Werl M.: HYPO3D, rev. 9.00. Lokalizace ve 3D blokovém prostředí. Etapová zpráva. Geofyzika n.p., Brno 1988](https://github.com/firbas/hypo3d/blob/master/doc/hypo3d_Werl.pdf)

Při úpravách programu, které provedl v roce 1997 Libor Vejmělek a Vladimír Dvořák, došlo ke změnám
ve způsobu spouštění programu a k úpravám formátu souboru, který definuje rychlostní model.

## Spouštění programu hypo3d ##
Program se spouští se třemi parametry:  
`-i`vstupní soubor (hypofile)
`-o`výstupní soubor (hy3)
`-m`soubor s modelem (xxx_3d_a.mod)  
Všechny soubory se zadávají i s plnou cestou, případně s umístěním od aktuálního adresáře.

[Soubor s modelem](file_model) se označuje příponou \*.mod.
Obsahuje základní parametry modelu, seznam seismických stanic a jejich souřadnic,
odkaz na soubor definice povrchu a rychlostní model.

Vstupní soubor ([hypofile](file_hy3)) obsahuje odečty časů nasazení a amplitud
jednotlivých fází seismických vln, zjištěných při vyhodnocování seismického záznamu.

Výstupní soubor představuje přehledný výpis vstupních hodnot a výsledků lokalizace.










