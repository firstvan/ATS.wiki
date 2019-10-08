## Adatbázis szerver telepítése/konfigurációja

Az alkalmazás fordítása és futtatása előtt szükség van egy felkonfigurált MySQL adatbázis szerverre, amit beszerezhetünk a [MySQL hivatalos weboldaláról](https://www.mysql.com/). A használt operációs rendszertől függően a telepítési folyamat során, vagy a konfigurációs állományok módosítása közben a következőket kell figyelembe venni:
* A felhasználónév: "mysql"
* A jelszó: "root"
* Az adatbázis szerver a 3306 portot használja

Ha sikeresen felkonfiguráltuk a szervert, akkor ezután indítsuk el és hozzunk létre egy "ats" nevű adatbázist. Fontos, hogy a felhasználónknak legyen hozzáférési joga a létrehozott adatbázishoz.

## Futtatás Mavennel

A legegyszerűbb módja, ha Mavennel szeretnénk futtatni, ha a spring-boot bővítmény run célját használjuk a POM-mal azonos szinten. Így rögtön elindul az alkalmazás szerver, és elérhetjük az oldalt a http://localhost:8080/ címen.

`
mvn spring-boot:run
`