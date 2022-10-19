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

![Adatfolyam ábra](https://user-images.githubusercontent.com/61637827/196777683-f55ee0c3-1d9b-4b1b-add5-0bf8e501a982.png)

A rendszer üzemeltetéséhez szükségünk lesz fizikai assetekre. Egyrészt kelleni fognak a szerverek, fizikai gépek saját szerverteremben, vagy valamilyen cloud szolgáltatótól bérelve, amin a szoftvert futtathatjuk (a szerverek pontos száma méretezési kérdés, aminél a felhasználók számát figyelembe kell vennünk, cloud környezetben ez könnyen módosítható). A távoli elérést biztosítandó, hálózati eszközökre is szükségünk lesz.

A use case-k alapján kétféle emberi assetet tudunk meghatározni: felhasználó és admin.

A rendszer logikai assetekből fog még állni, ami a felhasználók és feltöltött fájlok tárolását, kezelését foglalja magában, valamint a parsert, ami feldolgozza a fájlokat.

A rendszert el kell érniük távolról a felhasználóknak, ezért a rendszer felületét böngészőben fogjuk megjeleníteni a felhasználók számára. Mivel minden tevékenység bejelentkezéshez között (a regisztrációt leszámítva), ezért szükségünk lesz egy autentikációt megvalósító komponensre. Ennek a komponensnek szüksége van a felhasználók adataira, amiket egy adatbázisban fogunk tárolni. A felhasználók számára biztosítani kell, hogy kilistázzák és megnézzék az előnézetét a fájloknak, újakat töltsenek fel, töröljenek, hozzászólást írhassanak.

A fájlok kezeléséhez 4 assetre lesz szükségünk, egy adatbázisra, ahol a metaadatok tárolódnak, egy külön logikai komponensre, ami kezeli a fájlokat és az adataikat, egy parserre ami feldolgozza és validálja a fájlokat, illetve a szerver fájlrendszerére, ahol eltároljuk azokat.

Felhasználók számára funkcionális követelmények a következők: regisztráció, bejelentkezés, fájlok listázása, fel és letöltése, előnézet megtekintése, saját fájlok törlése.

Az admin funkcionális követelményei ugyanazok, mint a felhasználók esetében, plusz ezen felül tudja bármelyik felhasználó fájlját törölni, illetve felhasználók adatait módosítani.

### Támadói modell:

* A támadói modell kidolgozásához figyelembe vesszük a következőket:
* Megszemélyesítés (spoofing)
* Hamisítás (tampering)
* Tevékenységek letagadása (repudiation)
* Információ szivárgás (information disclosure)
* Szolgáltatás-megtagadás (denial of service)
* Jogosultsági szint emelése (elevation of privilege)

**Megszemélyesítés:**

A felhasználó megpróbálhatja más felhasználónak vagy adminnak kiadni magát, így megpróbálhat törölni nem hozzá tartozó fájlokat, módosítani más felhasználók adatait és törölni más felhasználókat. A megszemélyesítés kiküszöbölésére json web token segítségével fogjuk a felhasználókat azonosítani, ami egy digitálisan aláírt token, ha a felhasználó megpróbálja módosítani a tartalmát, hogy másnak adja ki magát, akkor a token érvénytelen lesz és a rendszer megtagadja a hozzáférést.

**Hamisítás**

A felhasználók megpróbálhatják meghamisítani a rendszer elkülönülő részei közti kommunikációt, például az adatbázis szerver és a webszerver közötti kommunikációt. Ennek a védelme érdekében a rendszer egy belső hálózaton fog üzemelni és kívülről csak az általunk megengedett api-k lesznek elérhetőek a kliensnek.

**Tevékenységek letagadása**

A rendszer minden fontos eseményt naplózni fog, így látható lesz, hogy ki mikor mit csinált.

**Információ szivárgás**

Információ úgy szivároghat a rendszerből, ha valaki hozzáférést szerez az adatbázisunkhoz. Ez ellen több lépésben is védekezünk. Ahogy korábban említésre került, az adatbázis is egy belső hálózaton fog futni, amihez elméletileg nem szabadna illetékteleneknek hozzáférnie. Ha mégis hozzáférne valaki, az adatbázis elérés is autentikációhoz kötött, hogy belső hálózaton is csak a megfelelő jogosultságú ember (például rendszergazda) férhessen hozzá. Ha valaki még így is hozzáfér és lementi a tartalmát, akkor sem jut hozzá hasznos adatokhoz, mert az érzékeny információk például jelszavak hash-elve lesznek tárolva, így nem lehet visszafejteni.

**Szolgáltatás-megtagadás**

Szolgáltatás megtagadás például DDoS támadás ellen kevésbé védett a rendszer, itt nem az implementációnkon múlik, hanem a szerverek kapacitásán. A szerver üzemeltetője dinamikusan skálázhatja a futó szerver példányokat, mert a token alapú autentikációnál a szerveren nem tárolódik session, több példány esetén mindegy mikor melyikhez megy be a kérés. Továbbá tűzfalon is tilthatják a gyanús IP címeket.

**Jogosultsági szint emelése**

A felhasználók jogosultságai is az access token-ben tárolódnak, amiknek a módosítása érvényteleníti azokat a digitális aláírás miatt. Az érvénytelen tokennel érkező kéréseknél a hozzáférés meg lesz tagadva.

**Szükséges biztonsági funkcionalitások**

Először is, a webshop használatához autentikációt kell megvalósítanunk. Mivel a tervezett rendszerrel böngészőn keresztül léphetnek interakcióba a felhasználók, jelszó alapú autentikációt választottunk.

A felhasználókhoz 2 szerepkört tudunk meghatározni: felhasználó és adminisztrátor. Az egyes tevékenységek csak bizonyos szerepkörbe tartozó felhasználók számára elérhetőek, ezért a tevékenységek elvégzése előtt ellenőriznünk kell, hogy az adott felhasználó jogosult-e egy adott művelet végrehajtására. Ehhez szerep alapú autorizációs mechanizmust implementálunk.

Az adminisztrátorok tevékenységét nem igazán korlátozzák a biztonsági követelmények: hozzáférhetnek a felhasználók adataihoz, törölhetik őket és a feltöltött fájljaikat is törölhetik. Az ő (és a többi felhasználó) elszámoltathatóságához fontos a tevékenységek naplózása.
A felhasználók személyes adatait és az autentikációhoz szükséges jelszót védenünk kell szivárgás és illetéktelen hozzáférés ellen. Azért a személyes adatokat titkosítanunk kell tárolás és átvitel során, a jelszavakat pedig biztonságosan kell tárolnunk (hashelés és sózás). A felhasználói fiókok biztonságához a következő jelszó policy-t használjuk: minimum 8 karakter, minimum 1 kis- és 1 nagybetű továbbá 1 szám szükséges.

