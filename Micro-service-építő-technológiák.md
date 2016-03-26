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

* Jenkins:

* ElasticBox:

Egyéb lehetőség, hogy a fejlesztő készít magának egy olyan szkriptet, ami elkészíti számára a micro-service architektúrát, és lehetővé teszi az elemek dinamikus kicserélését. (ad-hoc megoldás)

### Környezet felderítés:

* Consul:

### Integrációs keretrendszer:

* Puppet:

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