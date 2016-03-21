##Elkészítési metrikák

A Micro-service-ek tervezése során a következő szempontok szerint szokták megtervezni a rendszert:

* Milyen szolgáltatásokat tud nyújtani a rendszer
  * Lehetséges műveletek felsorolása (igék amik a rendszerrel kapcsolatosak)
  * Lehetséges erőforrások vagy entitások felsorolása (főnevek alapján szétválasztás)
  * Lehetséges use-case-ek szétválasztása (felhasználási módszerek elválasztása)
* A felbontott rendszert hogyan kapcsoljuk össze
  * Pipeline-ként egy hosszú folyamatot összeépítve és az információt áramoltatva
  * Elosztottan, igény szerint meghívva az egyes szolgáltatásokat
  * Egyes funkciókat összekapcsolva nagyobb szolgáltatások kialakítása (kötegelés)
* A kommunikáció a felhasználóval
  * Egy központi szolgáltatáson keresztül, ami a többivel kommunikál
  * Add-hoc minden szolgáltatás külön hívható

Ezekkel a lépéssekkel meg lehet alapozni, hogy az álltalunk készítendő rendszer hogyan is lesz kialakítva, és milyen paraméterek mentén lesz felvágva. A választást segíti a témában elterjedt fogalom, a scaling cude[\[1\]](http://microservices.io/articles/scalecube.html), ami azt mutatja, hogy az architektúrális terveket milyen szempontok mentén lehet felosztani.

![Scaling Cube](http://microservices.io/i/DecomposingApplications.021.jpg)

Ahogy a képen is látható a meghatározó felbontási fogalmak, az adat menti felbontás, a tetszőleges fogalom menti felbontás, illetve a klónozás.

Az adat menti felbontás annyit tesz, hogy a szolgáltatásokat annak megfelelően bontjuk fel, hogy az egyes szolgáltatások csak adatbázissal, vagy csak web kiszolgálással foglalkozzanak, vagy csak a felhasználói adatok esetleg a tanulók jegyeit felügyelik. Ez a mérce a mirco-service architektúrák esetén nem annyira fontos, mivel a szolgáltatásoknak erőforrásaikat tekintve is el kell különülniük, így nem éri meg erőforrások vagy adat mentén vágni.

A tetszőleges fogalom menti felbontás annyit tesz hogy elosztott rendszert hozunk létre tetszőleges funkcionalitás szerint. Erre épít a micro-service architektúra is, mivel a lényege pont az egyes funkciók atomi felbontása.

A harmadik módszer arra tér ki, hogy hogyan lehet egy architektúrát felosztani, hogy skálázható legyen. Itt a klónozhatóság, avagy az egymás melleti kiszálgálás motivál. Ez a mircro-service-eknél kell, hogy teljesüljön, mivel adott esetben a load balancer alatt tudnunk kell definiálni több példányt is egy szolgáltatásból.

##Architektúrális minták

Mint korábban láthattuk vannak bizonyos telepítési módszerek, amik mentén szokás a mirco-service-eket felépíteni. Van aki az architektúrális tervezési minták közé sorolja a micro-service architektúrát, azonban nem lehet élesen elkülöníteni, mivel valamilyen csatolási módszerre szükség van, ami nem specifikus a micro-service-ek esetén, viszont más architektúrális mintákra jellemző.

Ilyen a Pipes and fileter architektúrális minta [\[2\]](https://msdn.microsoft.com/en-us/library/dn568100.aspx), aminek a lényege, hogy a funkciókra bontott architektúrát az elérni kívánt végeredmény érdekében különböző módokon összekötünk. Ebben a módszerben az adat folyamatosan áramlik az egyes alkotó elemek között, és lépésről lépésre alakul ki a végeredmény. Elég olcsón kivitelezhető architektúrális minta, mivel csupán sorba kell kötni hozzá az egyes szolgáltatásokat, azonban nehezen lehet optimalizálni, és könnyen lehet, hogy olyan részek lesznek a feldolgozás közben, amik hátráltatják a teljes folyamatot.

Egy másik elosztott rendszerekhez kitallált minta a subscriber/publisher[\[3\]](https://msdn.microsoft.com/en-us/library/ff649664.aspx), amely arra alapszik, hogy egy szolgáltatásnak szüksége van valamilyan adatra vagy funkcióra, és ezért feliratkozik egy másik szolgáltatásra. Ennek az lesz az eredménye, hogy bizonyos szolgáltatások bizonyos más szolgáltatásokhoz fognak kötődni, és annak megfelelően fognak egymással kommunikálni, hogy milyen feladatot kell végrehajtaniuk.

[1] Chris Richardson: [The Scale Cude](http://microservices.io/articles/scalecube.html)

[2] Microsoft: [Pipes and Filters Pattern] (https://msdn.microsoft.com/en-us/library/dn568100.aspx)

[3] Microsoft: [Publish/Subscribe](https://msdn.microsoft.com/en-us/library/ff649664.aspx)