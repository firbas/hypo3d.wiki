### Soubor s definicí povrchu ###
Soubor s definicí povrchu má následijící strukturu:
Povrch je ovzorkovám v obdélníkové síti Nx x Ny bodů. Síť je rovnoběžná s mapovým souřadnicovým systémem, krok vzorkování nemusí být pravidelný. 
- na prvním řádku se uvede počet vzorkovacích uzlů Nx, Ny ve směru os X a Y.
- řádky s Nx souřadnicemi X, S-JTSK \[km\]
- řádky s Ny souřadnicemi Y, S-JTSK \[km\]
  Souřadnice se uvádějí ve tvaru 13F6.0. Tzn. na řádku je
  maximálně třináct reálných čísel na nula desetiných míst zabírající 6 znaků.
  Pokud číslo je kratší, musí se doplnit mezerami.
- následuje řádek s parametrem napjatosti spline plochy
- nadmořské výšky povrchu v jednotkách \[km\], Ny řádků, Nx hodnot na každém řádku. Výše uvedené souřadnice X se přiřazují zleva doprava a **! souřadnice Y od spodního řádku k hornímu řádku !**. Přitom mapové souřadnice S-JTSK jsou orientovány X k jihu a Y k západu.

[Ukázka souboru s definicí povrchu](SURFACE_KRA.DAT)