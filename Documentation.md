SDN- verkon rakentaminen

SDN-verkossa erotellaan kontrolli sekä edelleenvälitystasot toisistaan. SDN-arkkitehtuuri on nouseva. Ominaisuuksiltaan SDN-verkko on dynaaminen, hallittava, kustannustehokas ja sopeutuva, joiden ansiosta se käy hyvin suurille laajakaistoille. Arkkitehtuuri kytkee yhteen verkon hallinnan sekä edelleenvälitystoiminnot aktivoiden verkon hallinnan suoraan ohjelmoitavaksi sekä allaolevan infrastruktuurin hajamieliseksi sovelluksille sekä verkkopalveluille. SDN:lle tärkeä protokolla on OpenFlow. (OPEN NETWORKING FOUNDATION n.d.)



OPEN NETWORKING FOUNDATION. N.d. Software-Defined Networking (SDN) Definition. Viitattu 26.5.2016. https://www.opennetworking.org/sdn-resources/sdn-definition


![OverFlow](https://github.com/OverFlowJAMK/General/wiki/Images/20160526_131656.jpg)  


OverFlow- yrityksen OpenStack- nodet. OpenStack koostuu kolmesta nodesta, joista yksi on Controller-node ja kaksi Compute-nodeja. Kaikki kolme nodea ovat eristetyssä Management- verkossa.

![OVS-mylly](https://github.com/OverFlowJAMK/General/wiki/Images/20160526_131715.jpg)  
Yrityksen OVS- mylly. Myllyssä toimii virtuaalinen kytkin sekä SDN-verkon kontrolleri.

![Reititin + NAT- kone](https://github.com/OverFlowJAMK/General/wiki/Images/20160530_124903.jpg)
Reititin + NAT- kone:

Uusi kone asennettiin toimimaan reitittimenä Labrannetin, ja sitä kautta Internetin sekä OVS- myllyn väliin. Samalle kone konfiguroidaan myös tekemään NAT- käännökset.

![Raspberry Pi](https://github.com/OverFlowJAMK/General/wiki/Images/20160526_131725.jpg)
Yrityksen Raspberry Pi sekä sen graafinen käyttöliittymä. Raspberry Pi-laitteen on tarkoitus kerätä tietoa IoT-cityn viemäreistä. Tässä vaiheessa Raspberry Pi on kuitenkin vasta yhteyksien testaamista varten.

Dummy-vaihe:

Plug-in:sta yksittäinen osa otettiin pois päältä, jotta floweja ei asetettaisi.


![Openswitch- agent](https://github.com/OverFlowJAMK/General/wiki/Images/jotain2.png)
Compute1- koneen /etc/neutron/plugins/ml2/openswitch_agent.ini- tiedostossa of_interface- kohtaan asetetaan native- arvo kontrollerin asennuksen ajaksi, muuten dummy- arvo on käytössä rajapintana. 

Komennolla sudo service neutron-openvswitch-agent stop pysäyttää neutron- ovs- agentin, joka päällä ollessaan pitäisi kontrollerin omissa asetuksissaan, mikä estäisi uuden kontrollerin asentamisen ja tulee siksi olla pois päältä.

Seuraava vaihe on kontrollerin asennus, joka tapahtuu komennolla sudo ovs-vsctl set-controller br-int tcp:192.168.142.40:6633 &&  sudo ovs-vsctl set-controller br-provider tcp:192.168.142.40:6633. Näin kontrolleri asennetaan molemmille kytkimille.


![Kontrollereiden toiminnan todennus](https://github.com/OverFlowJAMK/General/wiki/Images/jotain.png)
Komennolla sudo ovs-vsctl show todennetaan kontrollereiden toimivan. Kohdista Bridge br-int ja Bridge br-provider nähdään, että kontrollerit ovat ohjattu ja ne ovat yhdistetty, GRE- tunneli on luotu.

Tämän jälkeen neutron ovs-agentti laitetaan takaisin päälle.

Lopuksi asetetaan rajapinnaksi dummy- arvo, tiedostosta  /etc/neutron/plugins/ml2/openswitch_agent.ini.


Seuraava ongelma oli se, että käytössämme olevan kytkimen maksimi MTU- arvo on 1500, sekä GRE- tunnelin maksimiarvo on 1500-24=1476 Bytea. Tämä ratkaistiin siten, että meidän tapauksessa virtuaaliympäristön rajapinnan MTU-arvoksi asetettiin riittävän pieni arvo, mutta ratkaisuksi kelpaa myös se, että asetetaan lähettäjäpään MTU- arvoksi riittävän pieni arvo. MTU-arvon muuttaminen rajapinnalle onnistuu komennolla: ”sudo interface 'interface-nimi' mtu 'arvo'”, esim. sudo interface eth0 mtu 555.


GRE- tunneli luotiin komennoilla sudo ovs-vsctl add-port br0 gre1 – set interface gre1 type=gre options:”remote_ip=192.168.142.11 local_ip=192.168.142.40” OVS-myllyyn, sekä sudo ovs-vsctl add-port br-provider gre0 – set interface gre0 type=gre options:remote_ip=192.168.142.40 Open Stackiin.


![Pohjakuva](https://github.com/OverFlowJAMK/General/wiki/Images/pohjakuva.png)
Luokkien verkkojen välinen yhteys toteutettiin kytkemällä SDN- operaattorin (D406) tilassa 41.H01.21- verkkoportti KUMOS- yrityksen (D421) tilassa verkkoporttiin 41.H13.11. SDN- operaattorin ja yleisen työtilan (D407) välillä käytettävät verkkoportit ovat 41.H01.23 SDN- operaattorilla sekä 41.H03.05 yleisessä työtilassa.
Jos del-controller komennon jälkeen ajetaan set-controller, eikä synny yhteyttä (ei näy connection_is = true), niin pitää asentaa flow manuaalisesti komennolla, ovs-ofctl add-flow br0 action=normal.