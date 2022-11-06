A Parser C++ nyelven íródott. Funkcionalitását tekintve két féleképpen használható. Egyrészt képes egy caff file-ból készíteni egy bmp formátumú előnézetet. A másik használati módja, hogy képes validálni a caff file-oket és kinyerni belőlük a hasznos adatokat preview generálása nélkül.

## Telepítés

A fordításhoz cpp20-as szabványú fordító szükséges.

CMake segítségével project generálása és fordítása.
Adjuk ki az alábbi parancsokat a root könyvtárban (ahol van a CMakeLists.txt):

```
mkdir build
cd build
cmake ..
cmake --build .
```

## Használat

A lefordított parser.exe futtatható parancssorból, az alábbi paraméterezéssel:
```
parser.exe input.caff preview output.bmp
parser.exe input.caff data
```

Az első beolvassa és feldolgozza a caff file-t és készít belőle egy előnézetet bmp formátumban. A másidok feldolgozza és validálja a caff file-t, ezek után visszaadja annak fontos tulajdonságait.

Az elsőt futtatva az 1.caff példa file-ra, az alábbi eredményt kapjuk:

<p align = "center">
  <img src = "https://github.com/rittakos/KreaTeam-ComputerSecurity/blob/main/ExampleFiles/out.bmp">
</p>

A második opciót futtatva pedig az alábbi adatokat nyerhetjük ki:

<p align = "center">
  <img src = "https://github.com/rittakos/KreaTeam-ComputerSecurity/blob/main/ExampleFiles/dataout.png">
</p>

## Megvalósítás

A megvalósítás szempontjából két féle biztonságra ügyeltem. Az egyik, hogy a felhasználók vagy támadók ellen legyen védelem. A másik a rossz továbbfejlesztés elleni védelem.

A megoldásban igyekeztem olyan szabvány beli eszközöket használni amik biztonságosabbá teszik a programot. Ezen kívül igyekeztem arra is figyelni, hogy minél pontosabban meg tudjuk mondani a felhasználónak mi is volt a probléma hiba esetén. A memóriaszivárgások és más erőforrások fel nem szabadítására okos pointer-eket és a [RAII](https://en.cppreference.com/w/cpp/language/raii) elvet igyekeztem használni.


## Tesztelés

### Valgrind
```
valgrind ./parser 1.caff data
valgrind ./parser 1.caff preview out.bmp
```
Valgrind futásának eredménye:
<p align = "center">
  <img src = "https://github.com/rittakos/KreaTeam-ComputerSecurity/blob/main/Images/valgrindresult.png">
</p>

Az eredmény alapján nincsen a programban memória szivárgás vagy más hiba. Lefuttattuk mind a három teszt file-lal, mindkét módon. Egyik eset sem hozott ki hibát.

### AFL

Az AFL letöltés után futtatható. Két féleképpen futtattuk, kipróválva a kétféle funkcionalitást.

A futtatáshoz [ezt a script-et](https://github.com/rittakos/KreaTeam-ComputerSecurity/blob/main/Parser/fuzz.sh) futtattuk. A programnak módosítani (lekötni) kellett a második két paraméterét a használathoz.

Preview kép generálása nélkül:
<p align = "center">
  <img src = "https://github.com/rittakos/KreaTeam-ComputerSecurity/blob/main/Images/afl1.png">
</p>

Preview kép generálásával:
<p align = "center">
  <img src = "https://github.com/rittakos/KreaTeam-ComputerSecurity/blob/main/Images/afl2.png">
</p>

A futás eredményeibőé látható, hogy nem történt crash.