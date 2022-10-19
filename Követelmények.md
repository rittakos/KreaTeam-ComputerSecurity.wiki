## Funkcionális követelmények

A tervezett rendszer egy online áruház, amelynek két féle felhasználója lehet: általános felhasználó és adminisztrátor. Az online áruház egyedi formátumú animált képek böngészését teszi lehetővé, így a funkcionális követelményeket ezek az interakciók határozzák meg. A felhasználók és az adminisztrátorok által végrehajtható legfontosabb interakciókat az 1.0 ábrán látható Use Case diagram ábrázolja. Az adminisztrátorok minden olyan művelet végrehajtására képesek, amelyre az általános felhasználók. 

<p align = "center">
  <img src = "https://github.com/rittakos/KreaTeam-ComputerSecurity/blob/main/Diagrams/use_case.png">
</p>
<p align = "center">
  1.0 Use case diagram
</p>

### Regisztráció:
A felhasználóknak szükséges regisztrálniuk a rendszerbe. Erre egy regisztrációs oldal nyújt lehetőséget, ahol a személyes adataik megadásával tudnak regisztrálni. Ezt követően már be tudnak lépni a rendszerbe. 
A rendszer első regisztrálója adminisztrátor szerepkört kap. A későbbiekben a már meglévő adminisztrátorok tudnak ilyen szerepkört adni a felhasználóknak. 

### Bejelentkezés:
A regisztrált felhasználóknak lehetőségük van belépni az oldalra, ahol elérhetővé válnak a felhasználói szintjüknek megfelelő műveletek.

### Fájl feltöltés:
Az általános felhasználóknak a belépést követően lehetőségük van CAFF fájlokat feltölteni az oldalra. Ehhez egy feltöltési felület áll rendelkezésükre, ahol meg kell adni a feltölteni kívánt fájl nevét és magát a fájlt.  

### Megjegyzés hozzáadása:
Minden feltöltött fájlhoz a felhasználóknak lehetőségük van megjegyzést hozzáfűzni. Erre kizárólag a fájlok feltöltése után van lehetőség. 

### Fájl letöltés
A rendszerbe feltöltött fájlokat lehetőségük van a felhasználóknak letölteni. A fájlok letöltéséhez a felhasználóknak meg kell vásárolniuk az adott fájlt. 

### Fájlok listázása:
A felhasználóknak lehetőségük van a fájlok böngészésére. Egy külön oldalon lehet kilistázni a feltöltött fájlokat. Ezen az oldalon lehetőségük van a fájlok közötti keresésre a fájlok neve alapján. 

### Törlés:
A rendszerbe feltöltött fájlokat lehetőségük van a felhasználóknak törölni. A felhasználók csak az általuk feltöltött fájlok törlésére képesek, míg az adminisztrátori jogosultsággal rendelkező felhasználók bármelyik fájl törlésére képesek. 

### Felhasználói adatok módosítása:
Az adminisztrátori jogosultsággal rendelkezőknek lehetőségük van a rendszerbe regisztrált felhasználók adatainak a módosítására. Ehhez ki kell választani az adott felhasználót, és ennek hatására megjelennek a felhasználónak az adatai. Az adminisztrátorok ekkor tudnak admin jogosultságot adni a felhasználóknak. 

### Fájlok metaadatainak megjelenítése:
A feltöltött fájloknak különböző adataik vannak (pl. név, kitől származik stb.), amelyeket meg lehet tekinteni. Ehhez ki kell választani kattintással a fájlt. 

### Preview kép megjelenítése
A feltöltött fájlok lista nézetében megjelenik mindegyikhez egy előnézeti kép. Ez a kép a fájlból generált egyik képkocka. 


## Biztonsági követelmények

Minden rendszernek meg kell felelnie bizonyos biztonsági követelményeknek. Egy ilyen rendszernél, aminek a fejlesztéséről szól ez a dokumentum, különösen fontosak lehetnek a biztonsági követelmények. Mivel egy feltöltési és letöltési folyamatról van szó, így ha a rendszer nem elég biztonságos, akkor így könnyedén lehet vírust juttatni a felhasználók számítógépére. Illetve mivel a felhasználók adatait eltárolja a rendszer, így ezeknek a védelme is kiemelt fontosságú cél. Az alábbiakban olvashatóak a rendszerrel szemben felállított biztonsági követelmények. Ezek a követelmények megfelelnek az igen népszerű CIA és AAA kategóriáknak. 

### Bizalmasság (confidentiality): 
A felhasználók személyes adatait védeni kell az illetéktelen hozzáféréstől, így ezeket az adatokat csak ők láthatják, illetve a rendszer adminisztrátorai. 

### Integritás (integrity): 
A felhasználók nem módosíthatják más felhasználónak a személyes adatait. Erre egyedül az adminisztrátoroknak van lehetőségük. Továbbá a felhasználók nem törölhetik más felhasználó által feltöltött fájlokat. Erre szintén csak az adminisztrátoroknak van lehetőségük. 

### Elérhetőség (availability): 
A rendszerbe való fájl feltöltésnek és letöltésnek bármikor elérhetőnek kell lennie, hiszen manapság minden webshoppal szemben alap követelmény, hogy a nap bármely órájában lehessen vásárolni. 

### Autentikáció (authentication): 
A felhasználók és az adminisztrátorok is csak a bejelentkezést követően tudják használni a rendszer adta funkcionalitást.

### Autorizáció (authorization): 
A fájlok módosítása és törlése is felhasználói fiókhoz kötött tevékenységek. 

### Auditálás (auditing): 
A rendszerben történő tevékenységeket naplózni kell a felhasználókhoz köthetően. 

## Parser követelményei

A rendszerben van egy Parser, ami a CAFF fájlformátum feldolgozásáért felel. 
A CAFF fájlformátum egy tömörítés nélküli animáció formátum. Ez a formátum tárolja a rendszerbe fel- és letölthető animációkhoz tartozó metaadatokat és CIFF képeket. A CIFF fájlformátum tartalmazza a pixel információkat és az adott képhez tartozó metaadatokat. 
A Parsernek fel kell ismernie a CAFF formátumot és ebből elő kell tudnia állítani egy előnézet képet, amely megjelenik a webshop felületén. 

## Threat assessment
