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

Struktura souboru s modelem
---------------------------
Soubor s modelm je složen ze čtyř částí:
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

### Soubor definice povrchu

Řádek s názvem souboru obsahující povrch (surface) obsahuje určení tohoto souboru s celou cestou.

Soubor s povrchem (surface) obsahuje tuto změnu:  
Souřadnice v Křovákovi se uvádějí ve tvaru 13F6.0. Tzn. na řádku je
maximálně třináct reálných čísel na nula desetiných míst zabírající 6 znaků.
Jedná se tedy o řádky s XY souřadnicemi (druhý až ...). Pokud číslo je
kratší musí se doplnit mezerami. V původním surface byla tato čísla ve
formátu 16F5.0.

Příklad zápisu souřadnic v surface souboru pro Kraslice  
` 993.  994.  995.  996.  997.  998.  999.  1000. 1001. 1002. 1003. 1004. 1005.`  
`1006. 1007. 1008. 1009. 1010. 1011. 1012. 1013. 1014. 1015. 1016.`  
` 865.  866.  867.  868.  869.  870.  871.  872.  873.  874.  875.  876.  877.`  
` 878.  879.  880.  881.  882.  883.  884.  885.  886.`  
