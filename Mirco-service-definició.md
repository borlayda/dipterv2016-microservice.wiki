### Definíció:

Nem találtam konkrét definicót, de a micro-service egy olyan architektúrális modellezési mód, amikor a tervezett rendszert/alkalmazást kisebb funkciókra bontjuk, és önálló szolgáltatásokként, önálló erőforrásokkal, valamilyen jól definiált interfészen keresztül tesszük elérhetővé.

### Technológiáról:

A Micro-service architektúra kiépítéséhez sokféle szétválasztási módot használnak, amik közül van olyan amit a tervezési folyamat közben felmerülő főneveket, vagy igéket használják fel, de abban megegyeznek, hogy a funkcionlaitást bontják fel. Ezzekkel az [integrációval foglalkozó részben](Integrációs-minták) olvashatunk bővebben.

### Előnyök-hátrányok:

A mirco-service architektúrák a monolitikus architektúra ellentetjei, melyben az erőforrások központilag vannak jezelve, és minden funkció egy nagy interfészen keresztül érhető el. A monolitikus architektúra egyszerűen kiépíthető, könnyű tervezni és fejleszteni, azonban nehezen lehet kicserélni, nem elég robosztus, és nehezen skálázható, mivel az erőforrásokat közösen kezelik a funkciók.

Ezzel ellenzétben a micro-service architektúrát ugyan nehezen lehet megtervezni, hiszen egy elosztott rendszert kell megtervezni, ahol az adatátviteltől kezdve az erőforrás megosztáson keresztül semmi sem egyértelmű, viszont a későbbi tovább fejlesztés sokkal egyszerűbb, mivel külön csapatokat lehet rendelni az egyes szolgáltatásokhoz, és könnyen integrálhatók kicserélhetők az alkotó elemek. Mivel sok kis egységből áll, könnyebben lehet úgy skálázni a rendszert, hogy ne pazaroljuk el az erőforrásainkat, és ugyanakkor a kis szolgáltatások erőforrásokban is el vannak különítve, így nem okoz gondot, hogy fel vagy le skálázzunk egy szolgáltatást. Ennek az a hátránya, hogy le kell kezelni a skálázáskor a közös erőforrásokat.(Például ha veszünk egy autentikációs szolgáltatást, akkor ha azt fel skálázzuk, meg kell tartanunk a felhasználók listáját, így duplikálni kell az adatbázist, és fenntartani a konzisztenciát) Ugyan csak előnye a mirco-service architektúrának, hogy különböző technológiákat lehet keverni vele, mivel az egyes szolgáltatások különböző technológiákkal különböző platformon is futhatnak.

### Kommunikáció:

A szolgáltatások közötti kommunikáció nincs lekötve de jellemző a REST-es API, vagy a webservice-re jellemző XML alapú kommunikáció. Minden szolgáltatához tartozik egy önálló interfész, amin keresztül a többi szolgáltatás kommunikálhat vele, és minden funkcióját el lehet érni. Ennek az interfésznek olyannak kell lennie, hogy az implementáció szabadon változtatható legyen, és ne kelljen más szolgáltatásokat megváltoztatni, ha a saját szolgáltatásunkat változtatjuk. Ez segíti a több csapattal való munkát, és lehetővé teszi hogy teljesen függetlenül létezzenek a szolgáltatások.

### Példák:

Amazon - minden Amazon-nal kommunikáló eszköz illetve az egyes funkciók implementációja is szolgáltatásokra van szedve, és ezeket hívják az egyes funkciók (vm indítás, törlés, mozgatás, stb.)

eBay - Különböző műveletek szerint van felbonva a a funkcionalitás, és ennek megfelelően külön szolgáltatásként érhető el a fizetés, megrendelés, szállítási információk, stb.

NetFlix - A nagy terhelést elkerülendő bizonyos streaming szolgáltatásokat átlalakítottak, hogy a mirco-service architektúra szerint működjön.

Mintapéldák: http://eventuate.io/exampleapps.html

### Hivatkozások:

[1] Peter Van Garderen: [*Archivematica: Using Micro-Services and open-source software to deliver a conprehensive digital curation solution*](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.384.7168&rep=rep1&type=pdf#page=145)

[2] Manfred Sneps-Sneppe, Dmitry Namiot: [*Micro-service Architecture for Emerging Telecom Applications*](http://injoit.ru/index.php/j1/article/view/161/119)

[3] Chris Richardson (Kong): [*Pattern: Microservices Architecture*](http://microservices.io/patterns/microservices.html)

[4] Jose Ignacio Fernández-Villamor, Carlos Á. Iglesias, Mercedes Garijo: [*Microservices: Lightwieght services descriptors for REST architectural style*](http://oa.upm.es/8128/1/INVE_MEM_2010_81293.pdf)

[5] Dimirty Namiot, Manfréd Sneps-Sneppe: [*On Mirco-services Architecture*](http://cyberleninka.ru/article/n/on-micro-services-architecture)

[6] Augusto Ciuffolettia: [*Automated deployment of a microservice-based monitoring infrastructure*](http://ac.els-cdn.com/S187705091503077X/1-s2.0-S187705091503077X-main.pdf?_tid=83f9a800-e3fa-11e5-9747-00000aacb35e&acdnat=1457310260_fa7b3e651c221cf0307fbb2d6c7f59a6)

[7] Reagan Moore: [*Towards a Theory of Digital Preservation*](http://ijdc.net/index.php/ijdc/article/view/63/42)

[8] Sebastián Peyrott: [An Introduction to Microservices, Part 1](https://auth0.com/blog/2015/09/04/an-introduction-to-microservices-part-1/)

[9] James Lewis, Martin Fowler: [Microservices a definition of this new architectural term](http://martinfowler.com/articles/microservices.html)