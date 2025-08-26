# Documentation : Installation du LP Autoscaler sur une plateforme à deux serveurs

## Introduction

Cette documentation fait suite aux travaux réalisés par Thomas Bagnariol dans le cadre du PoC *LP Autoscaler*. Elle détaille les étapes nécessaires pour installer cette solution sur une plateforme composée de deux serveurs.

## Prérequis

Le [LP Autoscaler](https://gitlab.tech.orange/romuald.corbel/lp-autoscaler) doit être installé sur l’un des deux serveurs. Le second serveur doit, quant à lui, être configuré avec [Kanod](https://orange-opensource.gitlab.io/kanod/reference/kiab/prerequisites.html#kiab-prerequisites).  

## Plateforme initiale

Dans la suite de cette documentation :
- Le serveur hébergeant le LP Autoscaler sera nommé **Bazinga2**  
- Le second serveur sera nommé **Bazinga3**

![image](images/Plateforme_initiale.png)

Par défaut, les adresses IP des différents composants sont identiques sur les deux serveurs :
* LCMs : `192.168.133.10` et `192.168.133.11`
* Services : `192.168.133.12`
* VMOKs : `192.168.133.1`

#
---
---

## Configuration de Bazinga3

Dans cette partie, nous allons :
- Changer les adresses IP et les numéros de port des VMs de Bazinga3
- Mettre en place un tunnel VxLAN via un bridge
- Activer le DHCP Relay
- Désactiver les VMs LCM et Service

### Étape 1 : Adresses IP et numéros de port des VMs

Pour permettre au LCM de Bazinga2 de distinguer les VMs présentes sur chacun des deux serveurs, il est nécessaire que les VMs de Bazinga3 possèdent des adresses IP et des numéros de port différents de celles de Bazinga2.

Tout d'abord, il faut modifier l'adresse IP interne de Bazinga3. Par défaut, il s'agit de la même que Bazinga2, soit `192.168.133.1`, elle va devenir `192.168.133.3`.
>```bash
>virsh net-edit oknet
>```

Modifier le `host` et l'`ip address` :
```yaml
#Reste du document inchangé
    <host ip='192.168.133.3'>
      <hostname>gateway</hostname>
    </host>
#Reste du document inchangé
  <ip address='192.168.133.3' netmask='255.255.255.0'>
  </ip>
#Reste du document inchangé
```

Puis détruire l'ancien réseau pour mettre en place le nouveau :
>```bash
>virsh net-destroy oknet && virsh net-start oknet
>```

Une fois la connexion rétablie, vérifier que l'adresse interne de Bazinga3 est bien `192.168.133.3` :
```sh
virbr1           UP             192.168.133.3/24
```

#
Puis il faut modifier les adresses IP des VMs dans la configuration de Kanod :
>```bash
>sudo nano ~/.kiab_conf
>```
Modifier la ligne `BMC_HOST`, en remplaçant `.1` par `.3` :
```sh
#Reste du document inchangé
BMC_HOST=192.168.133.3
#Reste du document inchangé
```
#
Ensuite, il faut exécuter à nouveau le script `05-bmc.sh` de Kanod sur le serveur Bazinga3, en modifiant les paramètres de port :
>```bash
>sudo nano ~/kanod-in-a-bottle/05-bmc.sh
>```
Étant donné qu’il y a déjà 3 VMs sur Bazinga2, on augmente le numéro de port par défaut de 3 (de 5000 à 5003) :
```sh
#Reste du document inchangé
    port=$((5003+i))
#Reste du document inchangé
```
Puis, on exécute le script :
>```bash
>~/kanod-in-a-bottle/05-bmc.sh
>```

```zsh
Launching Virtual Redfish BMC
Launching virtual redfish bmc on 192.168.133.3:5004 for vmok-1
Launching virtual redfish bmc on 192.168.133.3:5005 for vmok-2
Launching virtual redfish bmc on 192.168.133.3:5006 for vmok-3
Launching virtual redfish bmc on 192.168.133.3:5007 for vmok-4
Launching virtual redfish bmc on 192.168.133.3:5008 for vmok-5
Launching virtual redfish bmc on 192.168.133.3:5009 for vmok-6
Create default libvirt pool for ironic with redfish-virtualmedia
Pool default defined

Pool default started

Pool default marked as autostarted
```

### Étape 2 : Le Vxlan

#### **Mises à jour**

S'assurer de la présence des paquets nécessaires avant la mise en place du tunnel :
>```bash
>sudo apt update
>sudo apt install -y bridge-utils iproute2
>```

#
#### **Mise en place du tunnel Vxlan**

Créer l’interface VxLAN :
>```bash
>sudo ip link add vxlan0 type vxlan id 10 group 239.1.1.1 dev eno1 dstport 4789
>```
#
Associer le Vxlan à un bridge :
>```bash
>sudo brctl addbr br-vxlan
>sudo brctl addif br-vxlan vxlan0
>```
#
Configurer l'interface :
>```bash
>sudo ip addr add 192.168.133.7/24 dev br-vxlan
>sudo ip link set br-vxlan up
>sudo ip link set vxlan0 up
>```
#
Activer le routage IP :
>```bash
>sudo nano /etc/sysctl.conf
>```

Dans le fichier `sysctl.conf`, décommenter la ligne suivante :
```sh
net.ipv4.ip_forward=1
```
#
#### **Modifier les VMs**
Modifier ensuite la configuration de chaque VM de Bazinga3 à l’aide de la commande suivante :
>```bash
>virsh edit vmok-X
>```
L’interface doit être configurée en mode bridge :
```xml
<!-- Reste du document inchangé -->
    <interface type='bridge'>
      <mac address='52:54:00:01:00:0X+3'/>
      <source bridge='br-vxlan'/>
      <target dev='vnet0'/>
      <model type='virtio'/>
      <alias name='net0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x03' function='0x0'/>
    </interface>
<!-- Reste du document inchangé -->
```
NB : Remplacer *X* (dont *X+3*) par le numéro de la VMOK concernée (exemple : *X = 1* pour vmok-1 soit *X+3 = 4*), sur la ligne `mac address`

#
### Étape 3 : DHCP Relay
Mise en place d'un DHCP Relay pour transmettre les échanges entre le LCM de Bazinga2 et les VMs de Bazinga3

>```bash
>sudo nano /etc/default/isc-dhcp-relay
>```

```sh
# Defaults for isc-dhcp-relay initscript
# sourced by /etc/init.d/isc-dhcp-relay
# installed at /etc/default/isc-dhcp-relay by the maintainer scripts

#
# This is a POSIX shell fragment
#

# What servers should the DHCP relay forward requests to?
SERVERS="192.168.133.6"

# On what interfaces should the DHCP relay (dhrelay) serve DHCP requests?
INTERFACES="br-vxlan vxlan0"

# Additional options that are passed to the DHCP relay daemon?
OPTIONS=""
```

#
### Étape 4 : Désactiver les VMs LCM et Service
Les deux VMs étant déjà présentes sur Bazinga2, il est inutile de conserver ces VMs sur Bazinga3.

#### **Éteindre les VMs**
>```bash
>virsh shutdown lcm
>virsh shutdown service
>```

#
#### **Détruire les VMs (facultatif)**
>```bash
>virsh undefine lcm
>virsh undefine service
>```

#
### Étape 5 : Routage
Afin de rediriger chaque paquet au bon endroit, il est important de définir une table de routage correcte :
```sh
default via 10.10.10.1 dev eno1 proto static
10.10.10.0/24 dev eno1 proto kernel scope link src 10.10.10.3
192.168.133.0/24 dev br-vxlan proto kernel scope link src 192.168.133.7
```
Pour rappel, voici les différentes plages IP des éléments utilisés :
* Réseau `10.10.10.0/24` : Réseau externe à Bazinga3 (interface .3), route par défaut .1
* Réseau `192.168.133.0/24` : Réseau interne à Bazinga3 (interface .3 et .7), utilisé par le tunnel Vxlan

#
## Configuration de Bazinga2
Dans cette partie, nous allons :
- Installer l'autoscaler sur le Cluster2 (Non prioritaire)
- Mettre en place un tunnel Vxlan via un bridge
- Configurer le Routage
- Modifier le DNS

### Étape 1 : Installation du autoscaler sur le Cluster 2 (Non prioritaire)

#### **Création du Deployment**

>```bash
>sudo nano autoscaler-cluster2-deployment.yaml
>```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "6"
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"labels":{"app.kubernetes.io/instance":"cdef-cluster2"},"name":"autoscaler-cluster2","namespace":"capm3-cluster2"},"spec":{"replicas":1,"selector":{"matchLabels":{"autoscaler.kanod.io/scale":"cluster2"}},"template":{"metadata":{"labels":{"autoscaler.kanod.io/scale":"cluster2"}},"spec":{"containers":[{"args":["--kubeconfig=/mnt/kubeconfig","--clusterapi-cloud-config-authoritative","--cloud-provider=clusterapi","--node-group-auto-discovery=clusterapi:clusterName=cluster2,namespace=capm3-cluster2"],"command":["/cluster-autoscaler"],"image":"registry.k8s.io/autoscaling/cluster-autoscaler:v1.24.2","name":"autoscaler","volumeMounts":[{"mountPath":"/mnt","name":"kubeconfig"}]}],"serviceAccountName":"autoscaler-cluster2","volumes":[{"name":"kubeconfig","secret":{"items":[{"key":"value","path":"kubeconfig"}],"secretName":"cluster2-kubeconfig"}}]}}} #"
  creationTimestamp: "2025-01-08T09:16:38Z"
  generation: 5
  labels:
    app.kubernetes.io/instance: cdef-cluster2
  name: autoscaler-cluster2
  namespace: capm3-cluster2
  resourceVersion: "30731813"
  uid: 27831f45-284b-4493-9ac8-c0d33c1d5562
spec:
  progressDeadlineSeconds: 600
  replicas: 1
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      autoscaler.kanod.io/scale: cluster2
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template:
    metadata:
      creationTimestamp: null
      labels:
        autoscaler.kanod.io/scale: cluster2
    spec:
      containers:
      - args:
        - --kubeconfig=/mnt/kubeconfig
        - --clusterapi-cloud-config-authoritative
        - --cloud-provider=clusterapi
        - --node-group-auto-discovery=clusterapi:clusterName=cluster2,namespace=capm3-cluster2
        command:
        - /cluster-autoscaler
        image: registry.k8s.io/autoscaling/cluster-autoscaler:v1.24.2
        imagePullPolicy: IfNotPresent
        name: autoscaler
        resources: {}
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /mnt
          name: kubeconfig
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      serviceAccount: autoscaler-cluster2
      serviceAccountName: autoscaler-cluster2
      terminationGracePeriodSeconds: 30
      volumes:
      - name: kubeconfig
        secret:
          defaultMode: 420
          items:
          - key: value
            path: kubeconfig
          secretName: cluster2-kubeconfig
status:
  collisionCount: 2
  conditions:
  - lastTransitionTime: "2025-01-08T09:16:38Z"
    lastUpdateTime: "2025-02-11T15:02:59Z"
    message: ReplicaSet "autoscaler-cluster2-7cd5674b8d" has successfully progressed.
    reason: NewReplicaSetAvailable
    status: "True"
    type: Progressing
  - lastTransitionTime: "2025-02-18T09:23:30Z"
    lastUpdateTime: "2025-02-18T09:23:30Z"
    message: Deployment does not have minimum availability.
    reason: MinimumReplicasUnavailable
    status: "False"
    type: Available
  observedGeneration: 5
  replicas: 1
  unavailableReplicas: 1
  updatedReplicas: 1
```

>```bash
>kubectl apply -f autoscaler-cluster2-deployment.yaml --kubeconfig=~/kanod-in-a-bottle/lab/kubeconfig/lcm.kubeconfig
>```

#### **Création du ServiceAccount**

>```bash
>sudo nano autoscaler-cluster2-serviceaccount.yaml
>```

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","kind":"ServiceAccount","metadata":{"annotations":{},"labels":{"app.kubernetes.io/instance":"cdef-cluster2"},"name":"autoscaler-cluster2","namespace":"capm3-cluster2"}} #"
  creationTimestamp: "2025-01-08T09:16:38Z"
  labels:
    app.kubernetes.io/instance: cdef-cluster2
  name: autoscaler-cluster2
  namespace: capm3-cluster2
  resourceVersion: "4300"
  uid: 3b14ee96-a598-452a-a07c-9f87bc4e3ecf
```

>```bash
>kubectl apply -f autoscaler-cluster2-serviceaccount.yaml --kubeconfig=~/kanod-in-a-bottle/lab/kubeconfig/lcm.kubeconfig
>```

### Étape 2 : Le Vxlan

#### **Mises à jour**

Tout d'abord, il faut s'assurer que les paquets sont bien installés :
>```bash
>sudo apt update
>sudo apt install -y bridge-utils iproute2
>```

#
#### **Mise en place du tunnel Vxlan**

Créer l’interface VxLAN :
>```bash
>sudo ip link add vxlan0 type vxlan id 10 group 239.1.1.1 dev eno1 dstport 4789
>```
#
Associer le Vxlan à un bridge :
>```bash
>sudo brctl addbr br-vxlan
>sudo brctl addif br-vxlan vxlan0
>```
#
Configurer l'interface :
>```bash
>sudo ip addr add 192.168.133.6/24 dev br-vxlan
>sudo ip link set br-vxlan up
>sudo ip link set vxlan0 up
>```
#
Activer le routage IP :
>```bash
>sudo nano /etc/sysctl.conf
>```

Dans le fichier `sysctl.conf`, décommenter la ligne suivante :
```sh
net.ipv4.ip_forward=1
```
#
#### **Modifier les VMs**
Il faut ensuite modifier la configuration de toutes les VMOKs de Bazinga2, via la commande suivante (avec *X* le numéro de la VMOK, de 1 à 3) 
>```bash
>virsh edit vmok-X
>```
L’interface doit être configurée en mode bridge :
```xml
<!-- Reste du document inchangé -->
    <interface type='bridge'>
      <mac address='52:54:00:01:00:0X'/>
      <source bridge='br-vxlan'/>
      <target dev='vnet0'/>
      <model type='virtio'/>
      <alias name='net0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x03' function='0x0'/>
    </interface>
<!-- Reste du document inchangé -->
```
#
### Étape 3 : Routage
Bien que les VMOKs soient passées sur le réseau bridge, ce n'est pas le cas pour les VMs LCM et Service. Il faut donc définir une table de routage correcte, pour permettre la connectivité entre tous les éléments :
```sh
default via 10.10.10.1 dev eno1 proto static
10.10.10.0/24 dev eno1 proto kernel scope link src 10.10.10.2
192.168.133.0/24 dev br-vxlan proto kernel scope link src 192.168.133.6
192.168.133.10 dev virbr1 scope link
192.168.133.11 dev virbr1 scope link
192.168.133.12 dev virbr1 scope link
192.168.192.0/24 via 192.168.133.10 dev virbr1
192.168.210.0/26 via 192.168.133.200 dev br-vxlan
```
Pour rappel, voici les différents réseaux et adresses IP des éléments utilisés :
* Réseau `10.10.10.0/24` : Réseau externe à Bazinga2 (interface .2), route par défaut .1
* Réseau `192.168.133.0/24` : Réseau interne à Bazinga2 (interface .1 et .6), utilisé par le tunnel Vxlan
* `192.168.133.10` et `192.168.133.11` : Adresses IPs de la VM LCM
* `192.168.133.12` : Adresse IP de la VM Service
* Réseau `192.168.192.0/24` : Réseau utilisé par les composants Kubernetes de LCM


#
### Étape 4 : DNS

#### **Configurer le DNSmasq**
>```bash
>sudo nano /etc/dnsmasq.conf
>```

Ajouter, à la fin du document :
```sh
interface=br-vxlan
interface=vxlan0
interface=eno1

listen-address=192.168.133.6

address=/*.service.kanod.home.arpa/192.168.133.12
```

#
#### **Configurer les serveurs DNS**
>```bash
>sudo nano /etc/systemd/resolved.conf
>```
```sh
[Resolve]
DNS=192.168.133.1
DNS=192.168.133.6
Domains=~kanod.home.arpa
DNSStubListener=yes
DNSSEC=no
```
NB : Le DNS `192.168.133.1` est utilisé par les VMs LCM et Service, tandis que le DNS `192.168.133.6` est utilisé par les VMOKs.

#
#### **Tester le DNS**
>```bash
>sudo dnsmasq --test
>```
Si le message `dnsmasq: syntax check OK.` apparaît, la configuration est correcte et peut être appliquée.
#
#### **Appliquer le DNS**
>```bash
>sudo systemctl restart dnsmasq
>```
#
#
---
---

## Configuration du LP Autoscaler (Gitea)

### Renommer les VMs de Bazinga2
Afin de mieux différentier les VMs de Bazinga2 et celles de Bazinga3, il faut renommer les VMs dans le fichier `infra_admin/hosts/server-X.yaml` (avec X le numéro de VMOK). La ligne **name** doit être modifiée pour indiquer "Bazinga2" (ou une abréviation "bz2").
```yaml
#Reste du document inchangé
 name: vmok-bz2-X
#Reste du document inchangé
```
#
### Ajouter les VMs de Bazinga3 dans la liste des hosts
Sur Gitea, dans le répertoire `infra_admin/hosts/`, ajouter les *.YAML* pour les nouveaux serveurs (*server-4.yaml* à *server-9.yaml*) :
```yaml
apiVersion: metal3.io/v1alpha1
kind: BareMetalHost
metadata:
  name: vmok-bz3-X
  labels:
    kanod.io/mode: vm
    kanod.io/interface: ens3
    kanod.io/dhcp: pxe
    host.kanod.io/kind: baremetal
  annotations:
    foo: bar2
    kanod.io/ipam: pxe:pxe-ippool
    baremetalhost.metal3.io/paused: kanod.io/kanod-kea
spec:
  online: false
  bootMode: legacy
  bmc:
    address: redfish-virtualmedia://192.168.133.3:500X+3/redfish/v1/Systems/vmok-X
    credentialsName: bm-credentials-X+3
    disableCertificateVerification: true
  bootMACAddress: 52:54:00:01:00:0X+3
  rootDeviceHints:
    deviceName: /dev/vda
```
NB : Pour les VMs de Bazinga3, remplacer *X* (dont *X+3*) par le numéro de la VMOK concernée (exemple : *X = 1* pour vmok-1 soit *X+3 = 4*)

#
### Ajouter les ressources et credentials

Sur Gitea, dans le document `infra_admin/hosts/kustomization.yaml`, ajouter les resources "server-X.yaml" et les credentials pour chaque VMOK de Bazinga3.

*Ressources*
```yaml
resources:
#Anciennes ressources (1 à 3) concervées
  - server-4.yaml
  - server-5.yaml
  - server-6.yaml
  - server-7.yaml
  - server-8.yaml
  - server-9.yaml
  - namespace.yaml
```
#
*Credentials*
```yaml
secretGenerator:
#Anciens credentials (1 à 3) concervés
  - name: bm-credentials-4
    literals:
      - username=root
      - password=secret
  - name: bm-credentials-5
    literals:
      - username=root
      - password=secret
  - name: bm-credentials-6
    literals:
      - username=root
      - password=secret
  - name: bm-credentials-7
    literals:
      - username=root
      - password=secret
  - name: bm-credentials-8
    literals:
      - username=root
      - password=secret
  - name: bm-credentials-9
    literals:
      - username=root
      - password=secret
```

#
### DNS via DHCP
Les VMs doivent faire leurs requêtes DNS à l'interface VxLAN de Bazinga2. Pour cela, il faut éditer, toujours sur Gitea, le fichier `infra_admin/metaproject/dhcp.yaml` à la ligne **dnsServers**, pour passer le .1 en .6.
```yaml
#Reste du document inchangé
    dnsServers:
      - 192.168.133.6
```
#
De plus, dans le fichier `infra_admin/metaproject/infra.yaml`, il faut retrouver toutes les occurences de **no_proxy** et **nameservers**, pour les modifier

***no_proxy*** : ajouter ",192.168.133.6"
```yaml
        no_proxy: .svc.cluster.local,.svc.service.local,.kanod.home.arpa,192.168.133.0/24,192.168.133.1,192.168.133.10,192.168.133.100,192.168.133.101,192.168.133.102,192.168.133.0/24,.kanod.home.arpa,192.168.133.6
```
#
***nameservers*** : remplacer "192.168.133.1" par "192.168.133.6"
```yaml
            nameservers:
              addresses:
                - 192.168.133.6
```
#
#
---
---

## Plateforme finale  
Les éléments des deux serveurs, Bazinga2 et Bazinga3, peuvent communiquer entre eux grâce au tunnel VxLAN, qui transmet les paquets de l'un vers l'autre en multicast.  

![image](images/Plateforme_finale.png)

Désormais, les adresses IP des différents éléments ne sont plus identiques sur les deux serveurs :
* LCM (Bazinga2): `192.168.133.10` et `192.168.133.11`
* Service (Bazinga2) : `192.168.133.12`
* VMOKs de Bazinga2 : `192.168.133.1`
* VMOKs de Bazinga3 : `192.168.133.3`

#
Le VxLAN mis en place permet la communication entre les éléments de Bazinga2 et ceux de Bazinga3, comme s'ils se trouvaient sur le même serveur.

Toutes les VMs possèdent un DHCP et un DNS fonctionnels.

---

## Conclusion

En résumé, cette documentation a détaillé l'installation et la configuration du LP Autoscaler sur une plateforme composée de deux serveurs, en incluant la mise en place du VxLAN, la configuration du DHCP Relay, et l'activation du DNS. Nous avons également couvert la gestion des VMs et les étapes nécessaires pour assurer une communication fluide entre Bazinga2 et Bazinga3.

### Étapes suivantes

Mise en place d'une Intelligence Artificielle pour anticiper les besoins du LP Autoscaler.