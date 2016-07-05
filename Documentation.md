# SDN- verkon rakentaminen

SDN-verkossa erotellaan kontrolli sekä edelleenvälitystasot toisistaan. SDN-arkkitehtuuri on nouseva. Ominaisuuksiltaan SDN-verkko on dynaaminen, hallittava, kustannustehokas ja sopeutuva, joiden ansiosta se käy hyvin suurille laajakaistoille. Arkkitehtuuri kytkee yhteen verkon hallinnan sekä edelleenvälitystoiminnot aktivoiden verkon hallinnan suoraan ohjelmoitavaksi sekä allaolevan infrastruktuurin hajamieliseksi sovelluksille sekä verkkopalveluille. SDN:lle tärkeä protokolla on OpenFlow. (OPEN NETWORKING FOUNDATION n.d.)



OPEN NETWORKING FOUNDATION. N.d. Software-Defined Networking (SDN) Definition. Viitattu 26.5.2016. https://www.opennetworking.org/sdn-resources/sdn-definition

## Operaattori- huoneen koneita:

![OverFlow](https://github.com/OverFlowJAMK/General/wiki/Images/20160526_131656.jpg)  


OverFlow- yrityksen OpenStack- nodet. OpenStack koostuu kolmesta nodesta, joista yksi on Controller-node ja kaksi Compute-nodeja. Kaikki kolme nodea ovat eristetyssä Management- verkossa.

![OVS-mylly](https://github.com/OverFlowJAMK/General/wiki/Images/20160526_131715.jpg)  
Yrityksen OVS- mylly. Myllyssä toimii virtuaalinen kytkin sekä SDN-verkon kontrolleri.

![Reititin + NAT- kone](https://github.com/OverFlowJAMK/General/wiki/Images/20160530_124903.jpg)
Reititin + NAT- kone:

Uusi kone asennettiin toimimaan reitittimenä Labrannetin, ja sitä kautta Internetin sekä OVS- myllyn väliin. Samalle kone konfiguroidaan myös tekemään NAT- käännökset.

![Raspberry Pi](https://github.com/OverFlowJAMK/General/wiki/Images/20160526_131725.jpg)
Yrityksen Raspberry Pi sekä sen graafinen käyttöliittymä. Raspberry Pi-laitteen on tarkoitus kerätä tietoa IoT-cityn viemäreistä. Tässä vaiheessa Raspberry Pi on kuitenkin vasta yhteyksien testaamista varten.

## Dummy-vaihe:

Plug-in:sta yksittäinen osa otettiin pois päältä, jotta floweja ei asetettaisi.


![Openswitch- agent](https://github.com/OverFlowJAMK/General/wiki/Images/jotain2.png)
Compute1- koneen /etc/neutron/plugins/ml2/openswitch_agent.ini- tiedostossa of_interface- kohtaan asetetaan native- arvo kontrollerin asennuksen ajaksi, muuten dummy- arvo on käytössä rajapintana. 

```Komennolla sudo service neutron-openvswitch-agent stop``` pysäytetään neutron- ovs- agentti, joka päällä ollessaan pitäisi kontrollerin omissa asetuksissaan, mikä estäisi uuden kontrollerin asentamisen ja tulee siksi olla pois päältä.

## Kontrollerin asennus:
Seuraava vaihe on kontrollerin asennus, joka tapahtuu komennolla ```sudo ovs-vsctl set-controller br-int tcp:192.168.142.40:6633 &&  sudo ovs-vsctl set-controller br-provider tcp:192.168.142.40:6633```. Näin kontrolleri asennetaan molemmille kytkimille.


![Kontrollereiden toiminnan todennus](https://github.com/OverFlowJAMK/General/wiki/Images/jotain.png)
Komennolla ```sudo ovs-vsctl show``` todennetaan kontrollereiden toimivan. Kohdista Bridge br-int ja Bridge br-provider nähdään, että kontrollerit ovat ohjattu ja ne ovat yhdistetty, GRE- tunneli on luotu.

Tämän jälkeen neutron ovs-agentti laitetaan takaisin päälle.

Lopuksi asetetaan rajapinnaksi dummy- arvo, tiedostosta  /etc/neutron/plugins/ml2/openswitch_agent.ini.

## MTU- arvo: 

Seuraava ongelma oli se, että käytössämme olevan kytkimen maksimi MTU- arvo on 1500, sekä GRE- tunnelin maksimiarvo on 1500-24=1476 Bytea. Tämä ratkaistiin siten, että meidän tapauksessa virtuaaliympäristön rajapinnan MTU-arvoksi asetettiin riittävän pieni arvo, mutta ratkaisuksi kelpaa myös se, että asetetaan lähettäjäpään MTU- arvoksi riittävän pieni arvo. MTU-arvon muuttaminen rajapinnalle onnistuu komennolla: ```sudo interface 'interface-nimi' mtu 'arvo'```, esim. ```sudo interface eth0 mtu 555```.

## GRE- tunneli:

GRE- tunneli luotiin komennoilla ```sudo ovs-vsctl add-port br0 gre1 – set interface gre1 type=gre options:”remote_ip=20.0.0.1 local_ip=20.0.0.2"``` Open Stackin Controlleriin, sekä ```sudo ovs-vsctl add-port br-provider gre0 – set interface gre0 type=gre options:remote_ip=20.0.0.3``` Open Stackin Compute1- koneelle.

## Yhteys muihin luokkiin:

OverFlow on palveluntarjoaja, joka tarjoaa SDN- verkon Kumos- nimiselle yritykselle, sekä yleiseen työskentelytilaan.

![Pohjakuva](https://github.com/OverFlowJAMK/General/blob/master/Pohjakuva.png)
![Verkkoportti 407-luokassa](https://github.com/OverFlowJAMK/General/blob/master/20160608_104129.jpg)
Luokkien verkkojen välinen yhteys toteutettiin kytkemällä SDN- operaattorin (D406) tilassa 41.H01.21- verkkoportti KUMOS- yrityksen (D421) tilassa verkkoporttiin 41.H13.11. SDN- operaattorin ja yleisen työtilan (D407) välillä käytettävät verkkoportit ovat 41.H01.23 SDN- operaattorilla sekä 41.H03.06 yleisessä työtilassa, sekä myöhemmin lisätty toinen yhteys kyseisten luokkien välillä 41.H01.13 operaattorin tiloissa sekä 41.H04.12 yleisessä luokkatilassa.

Jos del-controller komennon jälkeen ajetaan set-controller, eikä synny yhteyttä (ei näy connection_is = true), niin pitää asentaa flow manuaalisesti komennolla ```ovs-ofctl add-flow br0 action=normal```.

## ONOS:in asentaminen:

Alussa vaihdetaan käyttäjä rootiksi, jonka jälkeen mennään root- käyttäjän home-kansioon.

```sudo su```
```cd /root```

ONOS asennettiin admin1- koneelle. Asennuksen ensimmäisessä vaiheessa asennettiin Java komenno(i)lla:
----------------------------------------------------------------------------------------------------------------------
```apt-get update && \```

 ```echo debconf shared/accepted-oracle-license-v1-1 select true | debconf-set-selections && \```

 ```echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" | tee /etc/apt/sources.list.d/webupd8team/java.list && \```

 ```echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" | tee -a /etc/apt/sources.list.d/webupd8team-java.list && \```

 ```apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886 && \```

 ```apt-get update && \```

 ```apt-get install -y oracle-java8-installer oracle-java8-set-default && \```

 ```apt-get clean && apt-get purge```

------------------------------------------------------------------------------------------------------------------

Toisessa vaiheessa ladataan ONOS sekä puretaan se.

```wget http://downloads.onosproject.org/release/onos-1.5.1.tar.gz && \```

```tar -xf onos-1.5.1.tar.gz && \```

```mv onos-1.5.1 onos```

viimeisellä komennolla nimetään purettu ONOS kansio onos-nimiseksi.

Kolmannessa vaiheessa suoritetaan exportit:

```export HOME=/root```

```export JAVA_HOME=/usr/lib/jvm/java-8-oracle```

```export ONOS_ROOT=/root/onos```

```export KARAF_VERSION=3.0.5```

```export KARAF_ROOT=/root/onos/apache-karaf-3.0.5```

```export KARAF_LOG=/root/onos/apache-karaf-3.0.5/data/log/karaf.log```

```export PATH=$PATH:$KARAF_ROOT/bin```
 
```export ONOS_IP=rajapinnan_ip_osoite(esim 10.0.0.8)```

Neljännessä vaiheessa siirrytään seuraavaan kansioon:
 
```cd /root/onos/bin```

Jonka jälkeen laitetaan ONOS tulille:

./onos-service


