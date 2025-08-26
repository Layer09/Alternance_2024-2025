# Documentation: Installing LP Autoscaler on a two-server platform

## Introduction

This documentation follows on from the work carried out by Thomas Bagnariol as part of the *LP Autoscaler* PoC. It details the steps required to install this solution on a two-server platform.

## Prerequisites

[LP Autoscaler](https://gitlab.tech.orange/romuald.corbel/lp-autoscaler) must be installed on one of the two servers. The second server must be configured with [Kanod](https://orange-opensource.gitlab.io/kanod/reference/kiab/prerequisites.html#kiab-prerequisites).  

## Initial platform

For the rest of this documentation:
- The server hosting the LP Autoscaler will be named **Bazinga2**
- The second server will be named **Bazinga3**

![image](images/Plateforme_initiale.png)

By default, the IP addresses of the different components are identical on both servers:
* LCMs : `192.168.133.10` et `192.168.133.11`
* Services : `192.168.133.12`
* VMOKs : `192.168.133.1`

#
---
---

## Bazinga3 Configuration

In this section, we will:
- Change the IP addresses and port numbers of the Bazinga3 VMs
- Set up a VxLAN tunnel via a bridge
- Enable DHCP Relay
- Disable the LCM and Service VMs
- Configure the IP Routing

### Step 1: VM IP Addresses and Port Numbers

To allow the Bazinga2 LCM to distinguish the VMs present on each of the two servers, the Bazinga3 VMs must have IP addresses and port numbers different from those of Bazinga2.

First of all, you need to change the internal IP address of Bazinga3. By default, it is the same as Bazinga2, i.e. `192.168.133.1`, it will become `192.168.133.3`.

>```bash
>virsh net-edit oknet
>```

Edit the `host` and  the `ip address` :
```yaml
#Rest of the document unchanged
    <host ip='192.168.133.3'>
      <hostname>gateway</hostname>
    </host>
#Rest of the document unchanged
  <ip address='192.168.133.3' netmask='255.255.255.0'>
  </ip>
#Rest of the document unchanged
```

Then destroy the old network to install the new one:
>```bash
>virsh net-destroy oknet && virsh net-start oknet
>```

Once the connection is back, check that the internal address of Bazinga3 is indeed `192.168.133.3`:
```sh
virbr1           UP             192.168.133.3/24
```

#
To do this, you must modify the IP addresses in the Kanod configuration:
>```bash
>sudo nano ~/.kiab_conf
>```
Edit the `BMC_HOST` line, replacing `.1` with `.3`:
```sh
#Rest of the document unchanged
BMC_HOST=192.168.133.3
#Rest of the document unchanged
```
#
Then, you must run the Kanod `05-bmc.sh` script again on the Bazinga3 server, after modifying the port parameters:
>```bash
>sudo nano ~/kanod-in-a-bottle/05-bmc.sh
>```
Since there are already 3 VMs on Bazinga2, we increase the default port number by 3 (from 5000 to 5003):
```sh
#Rest of the document unchanged
    port=$((5003+i))
#Rest of the document unchanged
```
Then, we run the script:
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

### Step 2: VxLAN

#### **Updates**

Before setting up the tunnel, ensure that the necessary packages are installed:
>```bash
>sudo apt update
>sudo apt install -y bridge-utils iproute2
>```

#
#### **Setting up the VxLAN tunnel**

Create the VxLAN interface:
>```bash
>sudo ip link add vxlan0 type vxlan id 10 group 239.1.1.1 dev eno1 dstport 4789
>```
#
Associate the Vxlan with a bridge:
>```bash
>sudo brctl addbr br-vxlan
>sudo brctl addif br-vxlan vxlan0
>```
#
Configure the interface:
>```bash
>sudo ip addr add 192.168.133.7/24 dev br-vxlan
>sudo ip link set br-vxlan up
>sudo ip link set vxlan0 up
>```
#
Enable IP routing:
>```bash
>sudo nano /etc/sysctl.conf
>```

In the `sysctl.conf` file, uncomment the following line:
```sh
net.ipv4.ip_forward=1
```
#
#### **Edit the VMs**
Then edit the configuration of each Bazinga3 VM using the following command (replacing *X* with the VMOK number, from 1 to 6):
>```bash
>virsh edit vmok-X
>```
The interface must be configured in bridge mode:
```xml
<!-- Rest of the document unchanged -->
    <interface type='bridge'>
      <mac address='52:54:00:01:00:0X+3'/>
      <source bridge='br-vxlan'/>
      <target dev='vnet0'/>
      <model type='virtio'/>
      <alias name='net0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x03' function='0x0'/>
    </interface>
<!-- Rest of the document unchanged -->
```
NB: Replace *X* (including *X+3*) with the number of the VMOK concerned (example: *X = 1* for vmok-1 or *X+3 = 4*), for the line `mac address`

#
### Step 3: DHCP Relay
Set up a DHCP Relay to forward communications between the Bazinga2 LCM and the Bazinga3 VMs.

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
### Step 4: Disable the LCM and Service VMs
Since both VMs are already present on Bazinga2, there's no need to keep them on Bazinga3.

#### **Shut down the VMs**
>```bash
>virsh shutdown lcm
>virsh shutdown service
>```

#
#### **Destroy the VMs (optional)**
>```bash
>virsh undefine lcm
>virsh undefine service
>```

#
### Step 5: IP Routing
In order to redirect each packet to the correct location, it is important to define a correct routing table:
```sh
default via 10.10.10.1 dev eno1 proto static
10.10.10.0/24 dev eno1 proto kernel scope link src 10.10.10.3
192.168.133.0/24 dev br-vxlan proto kernel scope link src 192.168.133.7
```
As a reminder, here are the different IP ranges of the elements used:
* Network `10.10.10.0/24`: External network to Bazinga3 (interface .3), default route .1
* Network `192.168.133.0/24`: Internal network to Bazinga3 (interfaces .3 and .7), used by the Vxlan tunnel

#
## Configuring Bazinga2
In this section, we will:
- Install the autoscaler on Cluster 2 (Non-priority)
- Set up a VxLAN tunnel via a bridge
- Configure the IP Routing
- Modify the DNS

### Step 1: Installing the autoscaler on Cluster 2 (Non-priority)

#### **Creating the Deployment**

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

#### **Creating the ServiceAccount**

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

### Step 2: VxLAN

#### **Updates**

First, make sure the following packages are installed:
>```bash
>sudo apt update
>sudo apt install -y bridge-utils iproute2
>```

#
#### **Setting up the Vxlan tunnel**

Create the VxLAN interface:
>```bash
>sudo ip link add vxlan0 type vxlan id 10 group 239.1.1.1 dev eno1 dstport 4789
>```
#
Associate the Vxlan with a bridge:
>```bash
>sudo brctl addbr br-vxlan
>sudo brctl addif br-vxlan vxlan0
>```
#
Configure the interface:
>```bash
>sudo ip addr add 192.168.133.6/24 dev br-vxlan
>sudo ip link set br-vxlan up
>sudo ip link set vxlan0 up
>```
#
Enable IP routing:
>```bash
>sudo nano /etc/sysctl.conf
>```

In the `sysctl.conf` file, uncomment the following line:
```sh
net.ipv4.ip_forward=1
```
#
#### **Modify the VMs**
Next, you need to modify the configuration of all Bazinga2 VMOKs using the following command (where *X* is the VMOK number, from 1 to 3):
>```bash
>virsh edit vmok-X
>```
The interface must be configured in bridge mode:
```xml
<!-- Rest of the document unchanged -->
    <interface type='bridge'>
      <mac address='52:54:00:01:00:0X'/>
      <source bridge='br-vxlan'/>
      <target dev='vnet0'/>
      <model type='virtio'/>
      <alias name='net0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x03' function='0x0'/>
    </interface>
<!-- Rest of the document unchanged -->
```
#
### Step 3: IP Routing
Although the VMOKs are bridged, this is not the case for the LCM and Service VMs. Therefore, a correct routing table must be defined to enable connectivity between all elements:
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
As a reminder, here are the different networks and IP addresses of the components used:
* Network `10.10.10.0/24`: External network to Bazinga2 (interface .2), default route .1
* Network `192.168.133.0/24`: Internal network to Bazinga2 (interfaces .1 and .6), used by the VxLAN tunnel
* `192.168.133.10` and `192.168.133.11`: IP addresses of the LCM VM
* `192.168.133.12`: IP address of the Service VM
* Network `192.168.192.0/24`: Network used by the LCM Kubernetes components

#
### Step 4: DNS

#### **Configure the DNSmasq**
>```bash
>sudo nano /etc/dnsmasq.conf
>```

Add, at the end of the document:
```sh
interface=br-vxlan
interface=vxlan0
interface=eno1

listen-address=192.168.133.6

address=/*.service.kanod.home.arpa/192.168.133.12
```

#
#### **Configure the DNS Servers**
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
NB: DNS `192.168.133.1` is used by LCM and Service VMs, while DNS `192.168.133.6` is used by VMOKs.

#
#### **Test the DNS**
>```bash
>sudo dnsmasq --test
>```
If the message `dnsmasq: syntax check OK.` appears, the configuration is correct and can be applied.
#
#### **Apply DNS**
>```bash
>sudo systemctl restart dnsmasq
>```
#
#
---
---

## LP Autoscaler Configuration (Gitea)

### Renaming Bazinga2 VMs
To better differentiate Bazinga2 and Bazinga3 VMs, you need to rename the VMs in the `infra_admin/hosts/server-X.yaml` file (where X is the VMOK number). The **name** line must be modified to read "Bazinga2" (or an abbreviation "bz2").
```yaml
#Rest of the document unchanged
 name: vmok-bz2-X
#Rest of the document unchanged
```
#
### Add the Bazinga3 VMs to the hosts list
On Gitea, in the `infra_admin/hosts/` directory, add the *.YAML* files for the new servers (*server-4.yaml* to *server-9.yaml*):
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
NB: For Bazinga3 VMs, replace *X* (including *X+3*) with the number of the VMOK concerned (example: *X = 1* for vmok-1 or *X+3 = 4*)

#
### Add resources and credentials

On Gitea, in the `infra_admin/hosts/kustomization.yaml` document, add the "server-X.yaml" resources and credentials for each Bazinga3 VMOK.

*Resources*
```yaml
resources:
#Old resources (1 to 3) kept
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
#Old credentials (1 to 3) kept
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
VMs must make their DNS requests to the Bazinga2 VxLAN interface. To do this, you must edit the `infra_admin/metaproject/dhcp.yaml` file, still on Gitea, on the **dnsServers** line, to change the .1 to .6.
```yaml
#Rest of the document unchanged
    dnsServers:
      - 192.168.133.6
```
#
Additionally, in the `infra_admin/metaproject/infra.yaml` file, you must modify all occurrences of **no_proxy** and **nameservers**.

***no_proxy***: add ",192.168.133.6"
```yaml
        no_proxy: .svc.cluster.local,.svc.service.local,.kanod.home.arpa,192.168.133.0/24,192.168.133.1,192.168.133.10,192.168.133.100,192.168.133.101,192.168.133.102,192.168.133.0/24,.kanod.home.arpa,192.168.133.6
```
#
***nameservers*** : replace "192.168.133.1" with "192.168.133.6"
```yaml
            nameservers:
              addresses:
                - 192.168.133.6
```
#
#
---
---

## Final Platform
The elements of the two servers, Bazinga2 and Bazinga3, can communicate with each other using the VxLAN tunnel, which transmits packets from one to the other via multicast. 

![image](images/Plateforme_finale.png)

From now on, the IP addresses of the different elements are no longer identical on the two servers:
* LCM (Bazinga2): `192.168.133.10` and `192.168.133.11`
* Service (Bazinga2): `192.168.133.12`
* Bazinga2 VMOKs: `192.168.133.1`
* Bazinga3 VMOKs: `192.168.133.3`

#
The VxLAN implemented allows communication between the Bazinga2 and Bazinga3 elements, as if they were on the same server.

All VMs have working DHCP and DNS.

---

## Conclusion

In summary, this documentation has detailed the installation and configuration of the LP Autoscaler on a two-server platform, including setting up VxLAN, configuring DHCP Relay, and enabling DNS. We have also covered VM management and the steps required to ensure smooth communication between Bazinga2 and Bazinga3.

### Next Steps

Implementation of Artificial Intelligence to anticipate the needs of the LP Autoscaler.