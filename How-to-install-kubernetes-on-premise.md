# How to install kubernetes on premise (and nginx with HPA)

## First few things

### 1. Set Host Name and Update Hosts File
**Firstly define your hosts in /etc/hosts on all nodes**

`nano /etc/hosts`

```
10.100.0.143    k8s-master
10.100.0.29     k8s-worker01
10.100.0.39     k8s-worker02
```

**Disable swap on all nodes**

```
systemctl disable swap.target
systemctl stop swap.target
```

**Then check if service is stoped**

`systemctl status swap.target`

## Firewall

**If you want, follow [this guide](https://www.linuxtechi.com/install-kubernetes-cluster-on-debian/) to open the right ports on your firewall**

## Install Containerd

**Write those commands :**

```
cat <<EOF | sudo tee /etc/modules-load.d/containerd.conf 
overlay 
br_netfilter
EOF
```

`modprobe overlay `

`modprobe br_netfilter`

```
cat <<EOF | tee /etc/sysctl.d/99-kubernetes-k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1 
net.bridge.bridge-nf-call-ip6tables = 1 
EOF
```

`sysctl --system`

`apt update`

`apt -y install containerd`

`containerd config default | tee /etc/containerd/config.toml >/dev/null 2>&1`

**Edit the file '/etc/containerd/config.toml' and look for the section '[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]' and change 'SystemdCgroup = false' to 'SystemdCgroup = true'**

`nano /etc/containerd/config.toml`

![Enable-SystemCgroup-Containerd-Debain12](https://github.com/WMaksim10/Scripts/assets/91484236/3947e2fe-37f9-4f9d-9693-0b6193e964e9)

**Restart and enable containerd service on all the nodes**

`systemctl restart containerd`

`systemctl enable containerd`

**Add Kubernetes Apt Repository**

`echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /" | tee /etc/apt/sources.list.d/kubernetes.list`