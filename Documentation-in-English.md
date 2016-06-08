# Building Software Defined Network

SDN-verkossa erotellaan kontrolli sekä edelleenvälitystasot toisistaan. SDN-arkkitehtuuri on nouseva. Ominaisuuksiltaan SDN-verkko on dynaaminen, hallittava, kustannustehokas ja sopeutuva, joiden ansiosta se käy hyvin suurille laajakaistoille. Arkkitehtuuri kytkee yhteen verkon hallinnan sekä edelleenvälitystoiminnot aktivoiden verkon hallinnan suoraan ohjelmoitavaksi sekä allaolevan infrastruktuurin hajamieliseksi sovelluksille sekä verkkopalveluille. SDN:lle tärkeä protokolla on OpenFlow. (OPEN NETWORKING FOUNDATION n.d.)



OPEN NETWORKING FOUNDATION. N.d. Software-Defined Networking (SDN) Definition. Viitattu 26.5.2016. https://www.opennetworking.org/sdn-resources/sdn-definition

## Some devices from operator's room:

![OverFlow](https://github.com/OverFlowJAMK/General/wiki/Images/20160526_131656.jpg)  


OpenStack- nodes of OverFlow- company. The OpenStack consists by three different nodes including one Controller-node and two Compute-nodes. Those nodes are in isolated management- network.

![OVS-mylly](https://github.com/OverFlowJAMK/General/wiki/Images/20160526_131715.jpg)  
OVS-device of the company. There are a virtual switch and a controller of the Software Defined Network running in the OVS-device.

![Reititin + NAT- kone](https://github.com/OverFlowJAMK/General/wiki/Images/20160530_124903.jpg)
Router-device with NAT:

A new device were installed as a router between a Labranet (and through that to Internet) and OVS-device. The device is also configured for making NAT-translations.

![Raspberry Pi](https://github.com/OverFlowJAMK/General/wiki/Images/20160526_131725.jpg)
A Raspberry Pi-device and it's graphical user interface. A purpose of the Raspberry Pi is to collect data about sewers of IoT-city. At the moment Raspberry Pi only works to test network connections.

## Dummy:

From plug-in a individual part was disabled so that no flows is going to be created.


![Openswitch- agent](https://github.com/OverFlowJAMK/General/wiki/Images/jotain2.png)
In /etc/neutron/plugins/ml2/openswitch_agent.ini- file in compute1, A native value were set to "of_interface"- spot during an installation of a controller, because otherwise dummy-value is going to be used as an interface.

With command "sudo service neutron-openvswitch-agent stop" a ovs-agent of neutron is going to be stopped. If the agent would not be stopped, the controller would keep it's own settings, and that would prevent an installation of new controller, and that's why it needs to be disabled. 

## Installation of the controller:
A next step is to install a controller. That is done with command "sudo ovs-vsctl set-controller br-int tcp:192.168.142.40:6633 &&  sudo ovs-vsctl set-controller br-provider tcp:192.168.142.40:6633". That's how controller is installed to both switches.

![Authentication of working controllers](https://github.com/OverFlowJAMK/General/wiki/Images/jotain.png)
With command "sudo ovs-vsctl show" It's authenticates that the controllers are working. The spots Bridge br-int and Bridge br-provider it's shown that the controllers are supervised and that they are connected. A GRE-tunnel has been created.

After that the ovs-agent of the neutron is going to be enabled again.

Finally the dummy-value is going to be set as an interface from the file /etc/neutron/plugins/ml2/openswitch_agent.ini.

## MTU- value: 

The next problem was that our switch had maximum MTU-value of 1500, and that GRE-tunnel only had 1500-24=1476 bytes. That was solved in a way that small enough value were set as MTU-value for an interface of virtual environment. The solution can also be that sender's MTU-value is set to small enough. The MTU-value can be changed with command ”sudo interface 'interface-name' mtu 'value'”, for example sudo interface eth0 mtu 555.

## GRE- tunnel:

GRE- tunnel was created with commands "sudo ovs-vsctl add-port br0 gre1 – set interface gre1 type=gre options:”remote_ip=192.168.142.11 local_ip=192.168.142.40”", which were set to the OVS-device, and "sudo ovs-vsctl add-port br-provider gre0 – set interface gre0 type=gre options:remote_ip=192.168.142.40", which were set to the Open Stack.

## Yhteys muihin luokkiin:

![Pohjakuva](https://github.com/OverFlowJAMK/General/wiki/Images/pohjakuva.png)
![Verkkoportti 407-luokassa](https://github.com/OverFlowJAMK/General/blob/master/20160608_104129.jpg)
Luokkien verkkojen välinen yhteys toteutettiin kytkemällä SDN- operaattorin (D406) tilassa 41.H01.21- verkkoportti KUMOS- yrityksen (D421) tilassa verkkoporttiin 41.H13.11. SDN- operaattorin ja yleisen työtilan (D407) välillä käytettävät verkkoportit ovat 41.H01.23 SDN- operaattorilla sekä 41.H03.05 yleisessä työtilassa.
Jos del-controller komennon jälkeen ajetaan set-controller, eikä synny yhteyttä (ei näy connection_is = true), niin pitää asentaa flow manuaalisesti komennolla, ovs-ofctl add-flow br0 action=normal.

## ONOS:in asentaminen:

Alussa vaihdetaan käyttäjä rootiksi, jonka jälkeen mennään root- käyttäjän home-kansioon.

sudo su
cd /root

ONOS asennettiin admin1- koneelle. Asennuksen ensimmäisessä vaiheessa asennettiin Java komenno(i)lla:
 apt-get update && \
 echo debconf shared/accepted-oracle-license-v1-1 select true | debconf-set-selections && \
    echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" | tee /etc/apt/sources.list.d/webupd8team-java.list && \
    echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" | tee -a /etc/apt/sources.list.d/webupd8team-java.list && \
    apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886 && \
    apt-get update && \
    apt-get install -y oracle-java8-installer oracle-java8-set-default && \
    apt-get clean && apt-get purge

Toisessa vaiheessa ladataan ONOS sekä puretaan se.

wget http://downloads.onosproject.org/release/onos-1.5.1.tar.gz && \
   tar -xf onos-1.5.1.tar.gz && \
   mv onos-1.5.1 onos

viimeisellä komennolla nimetään purettu ONOS kansio onos-nimiseksi.

Kolmannessa vaiheessa suoritetaan exportit:

export HOME=/root
export JAVA_HOME=/usr/lib/jvm/java-8-oracle
export ONOS_ROOT=/root/onos
export KARAF_VERSION=3.0.5
export KARAF_ROOT=/root/onos/apache-karaf-3.0.5
export KARAF_LOG=/root/onos/apache-karaf-3.0.5/data/log/karaf.log
export PATH=$PATH:$KARAF_ROOT/bin 
export ONOS_IP=rajapinnan_ip_osoite(esim 10.0.0.8)

Neljännessä vaiheessa siirrytään seuraavaan kansioon: 
cd /root/onos/bin
Jonka jälkeen laitetaan ONOS tulille:
./onos

