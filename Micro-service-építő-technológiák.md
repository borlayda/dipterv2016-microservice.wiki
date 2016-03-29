Az integrációhoz olyan technológiákat lehet használni, melyek lehetővé teszik az egyes szolgáltatások elkülönült működését.

A következő feladatokre kellenek technológiák:
* Hogyan lehet feltelepíteni egy önálló szolgáltatást? (telepítés)
* Hogyan lehet összekötni ezeket a szolgáltatásokat? (automatikus környezet felderítés)
* Hogyan lehet fenntartani, változtatni a szolgáltatások környezetét? (integrációs keretrendszer)
* Hogyan lehet skálázni a szolgáltatást? (skálázás)
* Hogyan lehet egységesen használni a skálázott szolgáltatásokat? (load balance, konzisztencia fenntartás)
* Hogyan lehet virtualizáltan ezt kivitelezni? (virtualizálás)
* A meglévő szolgáltatásokat hogyan tartsuk nyilván? (service registy)
* Hogyan figyeljük meg a rendszert működés közben (monitorozás, loggolás)

### Telepítés:

A microservice-eket valamilyen módon létre kell hozni, egy hosthoz kell rendelni, és az egyes elemeket össze kell kötni. A szolgáltatások telepítéséhez olyan technológiára van szükség amivel könnyen elérhetünk egy távoli gépet, és könnyen kezelhetsük az ottani erőforrásokat. Ehhez a legkézenfekvőbb megoldás a Linux rendszerek esetén az SSH kapcsolaton keresztül végrehajtott Bash parancs, de vannak eszközök, amikkel ezt egyszerűbben és elosztottabban is megtehetjük.

* Jenkins: A Jenkins egy olyan folytonos integráláshoz kifejlesztett eszköz, mellyel képesek vagyunk különböző funkciókat automatizálni, vagy időzítetten futtani. A Jenkins egy Java alapú webes felülettel rendelkező alkalmazás, amely képes bash parancsokat futtatni, Docker konténereket kezelni, build-eket futtatni, illetve a hozzá fejlesztett plugin-eken keresztül, szinte bármire képes. Támogatja a fürtözést is, így képesek vagyunk Jenkins slave-eket létrehozni, amik a mester szerverrel kommunikálva végzik el a dolgukat. A microservice architektúrák esetén alkalmas a szolgáltatások telepítésére, és tesztelésére.

* ElasticBox: Egy olyan alkalmazás, melyben nyilvántarthatjuk az alkalmazásainkat, és könnyen egyszerűen telepíthetjük őket. Támogatja a konfigurációk változását, illetve számos technológiát, amivel karban tarthatjuk a környezetünket. (Docker, Puppet, Ansible, Chef, stb) Együtt működik különböző cloud megoldásokkal, mint az AWS, vSphere, Azure, és más környezetek. Hasonlít a Jenkins-re, csupán ki van élezve a microservice architektúrák vezérlésére. (Illetve fizetős a Jenkins-el ellentétben) Mindent végre tud hajtani ami egy microservice alkalmazáshoz szükséges, teljes körű felügyeletet biztosít.

Egyéb lehetőség, hogy a fejlesztő készít magának egy olyan szkriptet, ami elkészíti számára a micro-service architektúrát, és lehetővé teszi az elemek dinamikus kicserélését. (ad-hoc megoldás)

### Környezet felderítés:

Az egyes szolgáltatásoknak meg kell találniuk egymást, hogy megfelelően működhessen a rendszer, azonban ez nem mindig triviális, így szükség van egy olyan alkalmazásra, amivel felderíthetjük az aktív szolgáltatásokat.

* Consul: A Hashicorp szolgáltatás felderítő alkalmazása, amely egy kliens-szerver architektúrának megfelelően megtalálja a környezetében lévő szolgáltatásokat, és figyeli az állapotukat (ha inaktívvá válik egy szolgáltatás a Consul észreveszi). Ez az alkalmazás egy folyamatosan választott mester node-ból és a többi slave node-ból áll. A mester figyeli az alárendelteket, és kezeli a kommunikációt. Egy új slave-et úgy tudunk felvenni, hogy a consul klienssel kapcsolódunk a mesterre. Ha automatizáltan tudjuk vezényelni a feliratkozást, egy nagyon erős eszköz kerül a kezünkbe, mivel eseményeket küldhetünk a szervereknek, és ezekre különböző feladatokat hajthatunk végre.

### Integrációs keretrendszer:

A telepítéshez és a rendszer állapotának a fenntartásához egy olyan eszköz kell, amivel gyorsan egyszerűen végrehajthatjuk a változtatásainkat, és ha valamit változtatunk egy szolgáltatásban, akkor az összes hozzá hasonló szolgáltatás értesüljön a változtatáról, vagy hajtson végre ő maga is változtatást.

* Puppet: Olyan nyilt forrású megoldás, amellyel leírhatjuk objektum orientáltan, hogy milyen változtatásokat akarunk elérni, és a Puppet elvégzi a változtatásokat. Automatizálja a szolgáltatás változtatásának minden lépését, és egyszerű gyors megoldást szolgáltatat a komplex rendszerbe integráláshoz.

* Chef: 

* Ansible:

* SaltStack:

### Skálázás:

* Elastic Load Balancer:

### Load balancing:

* HAProxy:

* ngnix:

### Virtualizálás:

* Docker:

* libvirt:

* kvm:

* Akármilyen cloud:

### Service registy:

* Euraka:

* Consul:

* Apache Zookeeper:

### Monitorozás, loggolás:

* Zabbix:

* Kibana + LogStash:

* Sensu:

* Cronitor:

* Ruxit:

### Hivatkozások:

[1] Sebastián Peyrott: [An Introduction to Microservices, Part 3: The Service Registry](https://auth0.com/blog/2015/10/02/an-introduction-to-microservices-part-3-the-service-registry/)

[2] Mrina Natarajan: [3 golden rules of microservices deployments](http://devops.com/2015/05/07/3-golden-rules-microservices-deployments/)

[3] ElasticBox: [ElasticBox](https://elasticbox.com/how-it-works)

[4] ElasticBox: [Kubernetes](https://elasticbox.com/kubernetes)

[5] Jenkins: [ElasticBox CI](https://wiki.jenkins-ci.org/display/JENKINS/ElasticBox+CI)

[6] Chris Richardson: [Choosing a Microservices Deployment Strategy](https://www.nginx.com/blog/deploying-microservices/)

[7] Zohar Arad: [Effectively Monitor Your Micro-Service Architectures](http://zohararad.github.io/presentations/micro-services-monitoring/)

[8] Nemeth Gergely: [Monitoring Microservices](https://www.loggly.com/blog/monitoring-microservices-three-ways-to-overcome-the-biggest-challenges/)

[9] Cronitor: [Monitoring Microservices](https://cronitor.io/help/micro-service-monitoring)

[10] Ruxit: [Microservice monitoring](https://ruxit.com/microservices/#microservices_start)

[11] Chris Richardson: [Service registry pattern](http://microservices.io/patterns/service-registry.html)

[12] David Liu: [Euraka at glance](https://github.com/Netflix/eureka/wiki/Eureka-at-a-glance)

[13] Hashicorp: [Consul](https://www.consul.io/)

[14] Apache: [Zookeeper](http://zookeeper.apache.org/)

[15] Jenkins: [Jenkins](https://jenkins.io/index.html)

[16] Netflix: [Eureka](https://github.com/Netflix/eureka/wiki)

[17] Chef Software Inc.: [Chef](https://www.chef.io/chef/)