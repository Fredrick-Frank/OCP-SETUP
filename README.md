https://youtu.be/sS7bYfxSSP4?si=uG3WvfjL1EqUuWkI Openshift Setup

https://artifacthub.io/packages/helm/nfs-subdir-external-provisioner/nfs-subdir-external-provisioner — to setup helm


https://youtube.com/@anishrana2001ful?si=rLftcZn43s7uJbu7 — EX380 EXAM 

OPENSHIFT SETUP:
--- Don't use the same network if using DHCP setup, rather separate the network.


Set up a different network interface in ens224 — and assign it an ip (192.168.32.1)
Give the vm it’s own ip address. 


Ens 192 is the outer interface ** 

---  
==========================================================
OpenShift Installation on-prem using UPI Online Method
======================================================

HW Specs:
---------
haproxy 1GB RAM, 20GB Disk, 1 CPU, 2 NIC
master1 24GB RAM, 150GB Disk, 4 CPU and 1 NIC
master2 24GB RAM, 150GB Disk, 4 CPU and 1 NIC
master3 24GB RAM, 150GB Disk, 4 CPU and 1 NIC
worker1 32GB RAM, 200GB Disk, 4 CPU and 1 NIC
worker2 32GB RAM, 200GB Disk, 4 CPU and 1 NIC


For VM's on ESXi configure disk.EnableUUID:
------------------------------------------
Open the Host Client, and log in to the ESXi.
After power-off the VM's, right-click the virtual machine, and choose Edit Settings.
Click VM Options tab, and select Advanced.
Click Edit Configuration in Configuration Parameters.
Click Add parameter.
In the Key column, type disk.EnableUUID.
In the Value column, type TRUE.
Click OK and click Save.
Power on the virtual machine


redhat developer account login with 60 days trial:
-------------------------------------------------
https://console.redhat.com/openshift


OpenShift Admin, sshkey Share, Router, Loadbalancer, DHCP and DNS Setup:
Dnf install vim bash-completion telnet net-tools -y 
1. Install RHEL/CentOS 9
------------------------

2. Disable firewalld and selinux
Disabled
systemctl disable firewalld
--------------------------------

3. NAT for internet 
--------------------
dnf install nftables
systemctl enable nftables
systemctl start nftables
systemctl status nftables


iptables -t nat -A POSTROUTING -o ens192 -j MASQUERADE
iptables -t nat -L -v -n
iptables -t nat -F

vim /etc/sysctl.conf
net.ipv4.ip_forward = 1
sysctl -p

4. Install and configure BIND DNS:
----------------------------------

dnf install bind bind-utils -y  —----------- Bind DNS

Apply configuration files

cp dns/named.conf /etc/named.conf
cp -R dns/zones /etc/named/


** Enable and start the service

systemctl enable named
systemctl start named
systemctl status named

At the moment DNS will still be pointing to the LAN DNS server. You can see this by testing with dig cluster1.local.

Change the LAN nic (ens192) to use 127.0.0.1 for DNS AND ensure 

** “Ignore automatically Obtained DNS parameters is ticked”

Restart Network Manager

systemctl restart NetworkManager

Confirm dig now sees the correct DNS results by using the DNS Server running locally

dig cluster1.local
# The following should return the answer ocp-bootstrap.lab.ocp.lan from the local server
dig -x 192.168.32.1

5. Install & configure DHCP:
----------------------------

Install the DHCP Server

dnf install dhcp-server -y

Edit dhcpd.conf from the cloned git repo to have the correct mac address for each host and copy the conf file to the correct location for the DHCP service to use

cp dhcpd.conf /etc/dhcp/dhcpd.conf

Enable and start the service

systemctl enable dhcpd
systemctl start dhcpd
systemctl status dhcpd

6. Install & configure HAProxy:
------------------------------

dnf install haproxy -y

Copy HAProxy config

cp haproxy.cfg /etc/haproxy/haproxy.cfg
haproxy -c -f /etc/haproxy/haproxy.cfg —----- verify the haproxy file




>> Enable and start the service

systemctl enable haproxy
systemctl start haproxy
systemctl status haproxy




7. Install NFS Server:
----------------------

Install and configure NFS for the OpenShift Registry. It is a requirement to provide storage for the Registry, emptyDir can be specified if necessary.

dnf install nfs-utils -y

Create the Share

Check available disk space and its location df -h

mkdir -p /shares/registry
chown -R nobody:nobody /shares/registry
chmod -R 777 /shares/registry

Export the Share

echo "/shares/registry  192.168.22.0/24(rw,sync,root_squash,no_subtree_check,no_wdelay)" > /etc/exports
exportfs -rv

Enable and start the NFS related services

systemctl enable nfs-server rpcbind
systemctl start nfs-server rpcbind nfs-mountd
=======================================================================
NFS setup using helm: 
  helm repo add nfs-subdir-external-provisioner https://kubernetes-sigs.github.io/nfs-subdir-external-provisioner
helm repo list
helm search repo nfs-subdir-external-provisioner
helm inspect values nfs-subdir-external-provisioner/nfs-subdir-external-provisioner
helm inspect values nfs-subdir-external-provisioner/nfs-subdir-external-provisioner > /tmp/nfs-chartvalues
 oc new-project nfs-storage-class
oc adm policy add-scc-to-user hostmount-anyuid system:serviceaccount:nfs-storage-class:nfs-client-provisioner
helm install nfs-storage-class nfs-subdir-external-provisioner/nfs-subdir-external-provisioner --values /tmp/nfs-chartvalues -n nfs-storage-class
[root@haproxy ~]# vi /tmp/nfs-chartvalues

# Deployment pod annotations
podAnnotations: {}

## Set pod priorityClassName
# priorityClassName: ""

podSecurityContext: {}

securityContext: {}

serviceAccount:
  # Specifies whether a ServiceAccount should be created
  create: true

  # Annotations to add to the service account
  annotations: {}

  # The name of the ServiceAccount to use.
  # If not set and create is true, a name is generated using the fullname template
  name: nfs-client-provisioner

resources:
  limits:
    cpu: 500m
    memory: 100Mi
  requests:
    cpu: 100m
    memory: 100Mi

nodeSelector: {}

tolerations: []

affinity: {}

# Additional labels for any resource created
labels: {}

podDisruptionBudget:
  enabled: false
  maxUnavailable: 1
=======================================================================
C:\Windows\System32\drivers\etc
====================================================================
Next: 
Add the URL  to the /etc/hosts —------------ to have access to the openshift GUI

192.168.6.39 api.devopupi.cluster1.local oauth-openshift.apps.devopupi.cluster1.local console-openshift-console.apps.devopupi.cluster1.local grafana-openshift-monitoring.apps.devopupi.cluster1.local thanos-querier-openshift-monitoring.apps.devopupi.cluster1.local prometheus-k8s-openshift-monitoring.apps.devopupi.cluster1.local alertmanager-main-openshift-monitoring.apps.devopupi.cluster1.local

========================================================================

Setting up auto complete: 
—----------------------------------------------------------------------------------------------------------------------------
# Install the helper package if you don't have it
sudo dnf install bash-completion -y  # For RHEL/CentOS/Fedora
# OR
sudo apt install bash-completion -y  # For Ubuntu/Debian

echo 'source <(oc completion bash)' >> ~/.bashrc
source ~/.bashrc

Add to the .bashrc
alias k='oc'
# For Bash:
complete -F __start_oc k
================================================================
[root@haproxy ocpsetup]# cat haproxy.cfg
#Global settings
#---------------------------------------------------------------------
global
    maxconn     20000
    log         /dev/log local0 info
    chroot      /var/lib/haproxy
    pidfile     /var/run/haproxy.pid
    user        haproxy
    group       haproxy
    daemon

    # turn on stats unix socket
    stats socket /var/lib/haproxy/stats

#---------------------------------------------------------------------
# common defaults that all the 'listen' and 'backend' sections will
# use if not designated in their block
#---------------------------------------------------------------------
defaults
    log                     global
    mode                    tcp
    option                  tcplog
    option                  dontlognull
    option http-server-close
    option redispatch
    option forwardfor       except 127.0.0.0/8
    retries                 3
    maxconn                 20000
    timeout http-request    10000ms
    timeout http-keep-alive 10000ms
    timeout check           10000ms
    timeout connect         40000ms
    timeout client          300000ms
    timeout server          300000ms
    timeout queue           50000ms

# Enable HAProxy stats
listen stats
    bind *:9000
    mode http
    stats enable
    stats uri /stats
    stats refresh 10000ms

# Kube API Server
frontend k8s_api_frontend
    bind :6443
    default_backend k8s_api_backend
    mode tcp

backend k8s_api_backend
    mode tcp
    balance source
    server      master-1 192.168.32.5:6443 check
    server      master-2 192.168.32.6:6443 check
    server      master-3 192.168.32.7:6443 check

# OCP Machine Config Server
frontend ocp_machine_config_server_frontend
    mode tcp
    bind :22623
    default_backend ocp_machine_config_server_backend

backend ocp_machine_config_server_backend
    mode tcp
    balance source
    server      master-1 192.168.32.5:22623 check
    server      master-2 192.168.32.6:22623 check
    server      master-3 192.168.32.7:22623 check

# Ingress - layer 4 tcp mode for each. Ingress Controller will handle layer 7.
frontend http_ingress_frontend
    bind :80
    default_backend http_ingress_backend
    mode tcp

backend http_ingress_backend
    balance source
    mode tcp
    server      master-1 192.168.32.5:80 check
    server      master-2 192.168.32.6:80 check
    server      master-3 192.168.32.7:80 check
    server      worker-1 192.168.32.8:80 check
    server      worker-2 192.168.32.9:80 check

frontend https_ingress_frontend
    bind *:443
    default_backend https_ingress_backend
    mode tcp

backend https_ingress_backend
    mode tcp
    balance source
    server      master-1 192.168.32.5:443 check
    server      master-2 192.168.32.6:443 check
    server      master-3 192.168.32.7:443 check
    server      worker-1 192.168.32.8:443 check
    server      worker-2 192.168.32.9:443 check

======================================================
[root@haproxy ocpsetup]# cat dhcpd.conf
authoritative;
ddns-update-style interim;
allow booting;
allow bootp;
allow unknown-clients;
ignore client-updates;
default-lease-time 14400;
max-lease-time 14400;

subnet 192.168.32.0 netmask 255.255.255.128 {
 option routers                  192.168.32.1; # lan
 option subnet-mask              255.255.255.128;
 option domain-name              "cluster1.local";
 option domain-name-servers       192.168.32.1;
 range 192.168.32.10 192.168.32.126;
}

host cp-1 {
 hardware ethernet 00:0c:29:49:00:ab;
 fixed-address 192.168.32.5;
}

host cp-2 {
 hardware ethernet 00:0c:29:6a:5c:ca;
 fixed-address 192.168.32.6;
}

host cp-3 {
 hardware ethernet 00:0c:29:ab:51:52;
 fixed-address 192.168.32.7;
}

host w-1 {
 hardware ethernet 00:0c:29:34:76:6d;
 fixed-address 192.168.32.8;
}

host w-2 {
 hardware ethernet 00:0c:29:98:29:c6;
 fixed-address 192.168.32.9;
}

=========================================================
[root@haproxy dns]# cat named.conf
//
// named.conf
//
// Provided by Red Hat bind package to configure the ISC BIND named(8) DNS
// server as a caching only nameserver (as a localhost DNS resolver only).
//
// See /usr/share/doc/bind*/sample/ for example named configuration files.
//
// See the BIND Administrator's Reference Manual (ARM) for details about the
// configuration located in /usr/share/doc/bind-{version}/Bv9ARM.html

options {
        listen-on port 53 { 127.0.0.1; 192.168.32.1; };
#       listen-on-v6 port 53 { ::1; };
        directory       "/var/named";
        dump-file       "/var/named/data/cache_dump.db";
        statistics-file "/var/named/data/named_stats.txt";
        memstatistics-file "/var/named/data/named_mem_stats.txt";
        recursing-file  "/var/named/data/named.recursing";
        secroots-file   "/var/named/data/named.secroots";
        allow-query     { localhost; 192.168.32.0/25; };

        /*
         - If you are building an AUTHORITATIVE DNS server, do NOT enable recursion.
         - If you are building a RECURSIVE (caching) DNS server, you need to enable
           recursion.
         - If your recursive DNS server has a public IP address, you MUST enable access
           control to limit queries to your legitimate users. Failing to do so will
           cause your server to become part of large scale DNS amplification
           attacks. Implementing BCP38 within your network would greatly
           reduce such attack surface
        */
        recursion yes;

        dnssec-validation no;

        # Using Google DNS
        forwarders {
                8.8.8.8;
                1.1.1.1;
        };

        /* Path to ISC DLV key */
        bindkeys-file "/etc/named.root.key";

        managed-keys-directory "/var/named/dynamic";

        pid-file "/run/named/named.pid";
        session-keyfile "/run/named/session.key";
};

logging {
        channel default_debug {
                file "data/named.run";
                severity dynamic;
        };
};

zone "." IN {
        type hint;
        file "named.ca";
};

# Include ocp zones

zone "cluster1.local" {
    type master;
    file "/etc/named/zones/db.cluster1.local"; # zone file path
};

zone "192.168.32.in-addr.arpa" {
    type master;
    file "/etc/named/zones/db.reverse";  # 192.168.32.0/25 subnet
};

include "/etc/named.rfc1912.zones";
include "/etc/named.root.key";
==============================
Mkdir zones
cd zones:

vi db.reserve:
[root@haproxy zones]# cat db.reverse
$TTL    604800
@       IN      SOA     haproxy.cluster1.local. contact.cluster1.local (
                  1     ; Serial
             604800     ; Refresh
              86400     ; Retry
            2419200     ; Expire
             604800     ; Minimum
)

  IN      NS      haproxy.cluster1.local.

1      IN    PTR    haproxy.cluster1.local.
1      IN    PTR    api.devopupi.cluster1.local.
1      IN    PTR    api-int.devopupi.cluster1.local.
;
5    IN    PTR    cp-1.devopupi.cluster1.local.
6    IN    PTR    cp-2.devopupi.cluster1.local.
7    IN    PTR    cp-3.devopupi.cluster1.local.
;
8    IN    PTR    w-1.devopupi.cluster1.local.
9    IN    PTR    w-2.devopupi.cluster1.local.

==========================
vi db.cluster
[root@haproxy zones]# cat db.cluster1.local
$TTL    604800
@       IN      SOA     haproxy.cluster1.local. contact.cluster1.local (
                  1     ; Serial
             604800     ; Refresh
              86400     ; Retry
            2419200     ; Expire
             604800     ; Minimum
)
        IN      NS      haproxy.cluster1.local.

haproxy.cluster1.local.          IN      A       192.168.32.1

devopupi.cluster1.local.         IN      A       192.168.32.1

; Control Plane Nodes
cp-1.devopupi.cluster1.local.         IN      A      192.168.32.5
cp-2.devopupi.cluster1.local.         IN      A      192.168.32.6
cp-3.devopupi.cluster1.local.         IN      A      192.168.32.7

; Worker Nodes
w-1.devopupi.cluster1.local.        IN      A      192.168.32.8
w-2.devopupi.cluster1.local.        IN      A      192.168.32.9

; OpenShift Internal - Load balancer
api.devopupi.cluster1.local.        IN    A    192.168.32.1
api-int.devopupi.cluster1.local.    IN    A    192.168.32.1
*.apps.devopupi.cluster1.local.     IN    A    192.168.32.1

; ETCD Cluster
etcd-0.devopupi.cluster1.local.    IN    A     192.168.32.5
etcd-1.devopupi.cluster1.local.    IN    A     192.168.32.6
etcd-2.devopupi.cluster1.local.    IN    A     192.168.32.7

; OpenShift Internal SRV records (cluster name = devopupi)
_etcd-server-ssl._tcp.devopupi.cluster1.local.    86400     IN    SRV     0    10    2380    etcd-0.devopupi
_etcd-server-ssl._tcp.devopupi.cluster1.local.    86400     IN    SRV     0    10    2380    etcd-1.devopupi
_etcd-server-ssl._tcp.devopupi.cluster1.local.    86400     IN    SRV     0    10    2380    etcd-2.devopupi

oauth-openshift.apps.devopupi.cluster1.local.     IN     A     192.168.32.1
console-openshift-console.apps.devopupi.cluster1.local.     IN     A     192.168.32.1
========================================================================

Download the oc & kubectl binary to the host server to enable running oc commands.
** 
cp /usr/local/bin/kubectl /usr/sbin/kubectl
cp /usr/local/bin/oc /usr/sbin/oc
chown root:root /usr/sbin/oc



2. cd /root   —----------------------- download the kubeconfig file!
mkdir .kube
cd .kube
vi kubeconfig —- paste the kubeconfig script 
3. oc login -u kubeadmin -p LaIa4-YgCC4-rSnHr-BsAPM https://api.devopupi.cluster1.local:6443  – login as at 08-03-2026


>> oc login -u fredrick -p Chiemeka93  https://api.devopupi.cluster1.local:6443

Authentication:
>> htpasswd -c -B -b /tmp/htpasswd fredrick Chiemeka93
oc create secret generic htpasswd-secret --from-file htpasswd=/tmp/htpasswd -n openshift-config
oc get pods -n openshift-authentication

** Add the htpasswd on the GUI
** Add the LDAP:

Building and Installing OpenLDAP Software - https://www.openldap.org/doc/admin26/install.html

Build and Configure LDAP server - https://www.openldap.org/doc/admin26/quickstart.html

LDAP Software Repository - https://www.openldap.org/software/download/OpenLDAP/openldap-release/
 - https://www.openldap.org/software/download/OpenLDAP/
						 - https://git.openldap.org/openldap/openldap



>>> oc adm groups new cluster-admin
>> oc adm policy add-cluster-role-to-group cluster-admin cluster-admin
>> oc adm groups add-users cluster-admin fredrick
>>  oc get users
 >> oc get groups


Deployment Process: 
Get the image from docker hub 
Add the image to the deployment manifest file
Create a service to enable  internal ip
Create the route to have internet access.
Note: Add the route link to the /etc/hosts path.


ArgoCD Setup:

oc get pods -n openshift-gitops
You should see pods for the server, repo-server, application-controller, and dex.
Get the URL: oc get route openshift-gitops-server -n openshift-gitops -o jsonpath='{.spec.host}'
GET THE PASSWORD: oc extract secret/openshift-gitops-cluster -n openshift-gitops --to=-

Add the url to this location on windows: C:\Windows\System32\drivers\etc\hosts

Grant Permissions (The "Cluster-Admin" Step):
By default, the openshift-gitops-argocd-application-controller service account has significant power, but if you want it to manage the entire cluster (creating Namespaces, RBAC, etc.), it's often easiest in a lab setting to give it cluster-admin rights:
oc adm policy add-cluster-role-to-user cluster-admin -z openshift-gitops-argocd-application-controller -n openshift-gitops


















K8S:
=====================================================================

DEVOPS: Development + Operations (Site Realibility)  
>> CALMS: culture, automation, lean, measurement and sharing.

https://www.linuxtechi.com/install-kubernetes-k8s-on-ubuntu-20-04/
Lab setup
1) Set hostname of Each Node
2) Disable swap and Add Kernel Modules
3) Install Containerd Runtime on All Nodes
4) Install Kubectl, kubelet and kubeadm on all nodes
5) Install Kubernetes Cluster using kubeadm
6) Add Worker Nodes to Kubernetes Cluster
7) Deploy Calico Pod Network Add-on
8) Test and Verify Kubernetes Cluster Installation

k8s:
Installation Steps: 

sudo hostnamectl set-hostname "k8s-master"     // Run this command on master node
sudo hostnamectl set-hostname "k8s-node-0"     // Run this command on node-0
sudo hostnamectl set-hostname "k8s-node-1"    // On node1


192.168.6.34    k8s-master
192.168.6.35    k8s-node-0
192.168.6.36    k8s-node-1

>> Disable swap: Run: swapoff -a 
or edit /etc/fstab --- uncomment the swap line

>> setup the kubernetes repository:
Forwarding IPv4 and letting iptables see bridged traffic: 
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# sysctl params required by setup, params persist across reboots
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

# Apply sysctl params without reboot
sudo sysctl --system

>> Verify that the br_netfilter, overlay modules are loaded by running the following commands:
lsmod | grep br_netfilter
lsmod | grep overlay

>> Verify that the net.bridge.bridge-nf-call-iptables, net.bridge.bridge-nf-call-ip6tables,
 and net.ipv4.ip_forward system variables are set to 1 in your sysctl config by running the following command:
 Run: sysctl net.bridge.bridge-nf-call-iptables net.bridge.bridge-nf-call-ip6tables net.ipv4.ip_forward
 
>> Configure the container runtime: 
- Add docker repository ---- https://github.com/containerd/containerd/blob/main/docs/getting-started.md
- sudo apt-get install docker-ce docker-ce-cli containerd.io
- sudo docker run hello-world
 
>> Configure the systmd cgroup driver: 
 sudo vi /etc/containerd/config.toml:
 [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
  [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
    SystemdCgroup = true
	
Run: sudo systemctl restart containerd
Run: sudo systemctl status containerd : To verify it is running

>> Setup the environs for installing kubeadm, kubelet and kubectl:
-- add the apt/yum repository: 
sudo apt-get update
# apt-transport-https may be a dummy package; if so, you can skip that package
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

>> The signing key:
# If the directory `/etc/apt/keyrings` does not exist, it should be created before the curl command, read the note below.
#sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

>> Add kubernetes repository:
# This overwrites any existing configuration in /etc/apt/sources.list.d/kubernetes.list
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

>> Install the kubeadm>>>
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable --now kubelet 

>> sudo systemctl enable --now kubelet --- Enable kubelet


>> Initiate the KUBEINIT --- sudo kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=192.168.6.34

Note: It gives a join command to add the worker nodes;

Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

Then you can join any number of worker nodes by running the following on each as root:
kubeadm join 192.168.6.34:6443 --token ypcxq9.sf6zukxrf1g68iv9 \
        --discovery-token-ca-cert-hash sha256:b9d62ee7a5cd4385a63e71f11e1171ae1329367aaa80ec2d8c885faedcf96c04


>> Install the weave network: 
https://github.com/weaveworks/weave/blob/master/site/kubernetes/kube-addon.md#-installation
https://github.com/weaveworks/weave/blob/master/site/kubernetes/kube-addon.md#-installation
 
Edit the weave daemonset: 
>> kubectl get ds -A
>> kubectl edit ds weave-net -n kube-system --- to add to the environs of the container

>> kubectl edit ds weave-net -n kube-system
spec: 
 container:
 env:
 - name: IPALLOC_RANGE
   value: 10.244.0.0/16
   
   
Troubleshooting Ports: 
To remove all the packages => sudo apt-get remove --purge $(dpkg --get-selections | grep -v deinstall | grep -v 'ubuntu-minimal\|ubuntu-standard\|grub\|bash\|dpkg\|libc6\|login\|zlib1g\|debconf\|apt' | awk '{print $1}')


>>
sudo lsof -i :10259
sudo lsof -i :10257
sudo lsof -i :10250

- sudo kill <pid>
sudo systemctl stop service_name
 
--------------------------------------------------
kubeadm reset
 
 
 
mkdir -p $HOME/.kube
 sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
 sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 192.168.6.34:6443 --token xobpz4.tj3gkwla2un0z6b5 \
        --discovery-token-ca-cert-hash sha256:e99cba9b877419f79ca63ce28eb7749b1795971f8e198f8615c8dc18067d9288
===============================================================================================================================================
K8S-Commands: 
- kubectl run redis --image=redis --dry-run=client -o yaml > pod-redis.yaml
- kubectl create deployment deployment-definition --image-nginx --dry-run=client -o yaml > deployment-definition.yaml
- kubectl create namespace dev-ns --- to create a namespace called dev-ns
- kubectl create deployment deployment-namespace --image=redis:alpine -n dev-ns --dry-run=client -o yaml > deployment-namespace.yaml
>> k apply -f deployment-namespace.yaml --- to create the deployment
- k create deployment <deploy-name> --image=httpd --replicas=4 -n dev-ns --- A deployment with replicas & namespace
- k create service nodeport -h ---- to get doc help
- k create service nodeport --port=80 --target-port=30080
- k create service clusterip --port:80 --target-port=6379
- k run httpd --image=httpd:alpine --port=80 --expose=true
- kubectl get pods -n kube-system | grep kube-scheduler
- kubectl describe pod kube-scheduler-minikube -n kube-system
- kubectl get pods --all-namespaces
- kubectl logs <pod-name> -c <container-name> -n <namespace> ---- to check logs of a specific container
- kubectl logs <pod-name> -n <namespace> --- To check logs 
- kubectl get events -n <namespace> ---- check events

========================================================================

Installing Docker into a Jenkins Server: 

docker pull jenkins/jenkins:lts

vim Dockerfile: 
FROM jenkins/jenkins:lts
USER root
RUN curl -sSL https://get.docker.com/ | sh
# Add Jenkins user to Docker group
RUN usermod -aG docker jenkins
USER jenkins


RUN: docker build --tag jenkins-in-docker . ----- to build the images

RUN: docker run --name jenkins-lts -d -p 8080:8080 -  p 50000:50000 --group-add 0 -v jenkins_home:/var/jenkins_home
 -v /var/run/docker.sock:/var/run/docker.sock jenkins-in-docker ------to make the jenkins server persistent

RUN: docker run --name jenkins-lts -d -p 8080:8080 -p 50000:50000 --group-add 0 -v jenkins_home:/var/jenkins_home 
-v ~/.kube:/var/jenkins_home/.kube -v /var/run/docker.sock:/var/run/docker.sock jenkins-in-docker  ------------ Adding the kubectl .kube config file path

>>> docker exec -it -u root <container-id> /bin/bash --------- to exec into the jenkins container-image
>>> apt-get update -y 
>>> apt-get install sudo
>>> install any packages needed

Adding docker daemon to a jenkins server so the the pipeline can deploy from github: 
Step 1: 
- docker exec -it -u root <id> /bin/bash
- usermod -aG docker jenkins
- groups jenkins
- docker exec -ti <70303305c1ef>/bin/bash
- docker info
- sudo chmod 666 /var/run/docker.sock

>>>Check the ownership and permissions of the Docker socket:
- ls -l /var/run/docker.sock  ---------- docker should be the group
- 

Adding the kubectl in the pipeline:
- docker exec -it -u root <id> /bin/bash
- install the kubectl repositories: from kubernetes documentation
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl" \
    && chmod +x ./kubectl \
    && mv ./kubectl /usr/local/bin/kubectl
	
-- Copy the .kube/config configurations to the jenkins servers:
Masternode: 
- ls -lah ----------list hidden files/directory
- cd .kube/config
- ls -lrt
- cat config -------------- to see the configurations


Jenkins Server:
- docker exec -it -u root <id> /bin/bash
- cd /var/jenkins_home ---- to locate the .kube {-v ~/.kube:/var/jenkins_home/.kube}
- paste the configurations into the jenkins server
>> echo "configurations-content" >> cd ./kube/config
- docker restart <container-id> 



