# How to install kubernetes on premise (and nginx with HPA)

## Install kubernetes

### 1. Set Host Name and Update Hosts File
**Firstly define your hosts in /etc/hosts on all nodes**

`nano /etc/hosts`

```
10.100.0.143    k8s-master
10.100.0.29     k8s-worker01
10.100.0.39     k8s-worker02
```

### 2. Disable swap on all nodes

**Simply disable swap.target :**

```
systemctl disable swap.target
systemctl stop swap.target
```

**Then check if service is stoped**

`systemctl status swap.target`

### 3. Firewall

**If you want, follow [this guide](https://www.linuxtechi.com/install-kubernetes-cluster-on-debian/) to open the right ports on your firewall**

### 4. Install Containerd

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

**To make above changes into the effect, run**

`sysctl --system`

**Now, install conatinerd by running following apt command on all the nodes.**

`apt update`

`apt -y install containerd`

**Next, configure containerd so that it works with Kubernetes, run beneath command on all the nodes**

`containerd config default | tee /etc/containerd/config.toml >/dev/null 2>&1`

**Edit the file '/etc/containerd/config.toml' and look for the section '[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]' and change 'SystemdCgroup = false' to 'SystemdCgroup = true'**

`nano /etc/containerd/config.toml`

![Enable-SystemCgroup-Containerd-Debain12](https://github.com/WMaksim10/Scripts/assets/91484236/3947e2fe-37f9-4f9d-9693-0b6193e964e9)

**Restart and enable containerd service on all the nodes**

`systemctl restart containerd`

`systemctl enable containerd`

### 5. Add Kubernetes Apt Repository

**In Debian 12/11, Kubernetes related packages are not available in the default package repositories. We have to add additional Kubernetes apt repository on all the nodes, run**

`echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /" | tee /etc/apt/sources.list.d/kubernetes.list`

`curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg`

### 6. Install Kubernetes Tools

**Next, install the Kubernetes tools, including kubeadm, kubelet, and kubectl on all the nodes.**

`apt update`

`apt install kubelet kubeadm kubectl -y`

`apt-mark hold kubelet kubeadm kubectl`

### 7. Install Kubernetes Cluster with Kubeadm

**Create a configuration file**

`nano kubelet.yaml`

```
apiVersion: kubeadm.k8s.io/v1beta3
kind: InitConfiguration
---
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
kubernetesVersion: "1.28.0" # Replace with your desired version
controlPlaneEndpoint: "k8s-master"
---
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
```

`kubeadm init --config kubelet.yaml`

**Output :**

![Install-Kubernetes-Cluster-Debian12-Kubeadm-Output-1024x557](https://github.com/WMaksim10/Scripts/assets/91484236/52b180b2-f6bd-474c-86a5-33c67846caf1)

_**Above output confirms that control plane has been initialized successfully. In the output, we have commands for regular user for interacting with the cluster and also the command to join any worker node to this cluster.**_

**To start interacting with cluster, run following commands on master node,**

`mkdir -p $HOME/.kube`

`cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`

`chown $(id -u):$(id -g) $HOME/.kube/config`

**Run following kubectl command to get nodes and cluster information,**

`kubectl get nodes`

`kubectl cluster-info`

**Output of above commands,**

![Kubernetes-Cluster-information-Debian12-1024x233](https://github.com/WMaksim10/Scripts/assets/91484236/2c2c4620-5395-4156-ba1d-30954ccaf863)

**On your worker nodes, join them to the cluster by running the command that was displayed when you initialized the master node. It will look something like this 'Kubeadm join'**

_**Note: Copy the exact command from the output of ‘kubeadm init’ command. In my case, following is the command**_

`sudo kubeadm join k8s-master:6443 --token 21nm87.x1lgd4jf0lqiiiau \
--discovery-token-ca-cert-hash sha256:28b503f1f2a2592678724c482776f04b445c5f99d76915552f14e68a24b78009`

**Output from Worker Node 1,**

![Worker01-Join-Kubernetes-Cluster-Debain12-1024x318](https://github.com/WMaksim10/Scripts/assets/91484236/0eb1b010-22a7-40ef-b7bf-07caa87b5039)

**Output from Worker Nod 2 ,**

![Worker02-Join-Kubernetes-Cluster-Debain12-1024x298](https://github.com/WMaksim10/Scripts/assets/91484236/7b60d757-f858-4416-a825-520c88623433)

**Check the nodes status by running following command from master node,**

`kubectl get nodes`

![Kubectl-Get-Nodes-Debian12](https://github.com/WMaksim10/Scripts/assets/91484236/bd8a7d8c-bd23-4419-9136-876b6cb50796)

**To make nodes status ready, we must install POD network addons like Calico or flannel.**

### 8. Setup Pod Network Using Calico

**On the master node, run beneath command to install calico,**

`kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml`

**Output,**

![Install-Calico-Pod-Network-Addon-K8s-Debian12-1024x544](https://github.com/WMaksim10/Scripts/assets/91484236/7c7bd005-0632-4aa5-bb07-5d954ab20686)

**Verify the status of Calico pods, run**

`kubectl get pods -n kube-system`

![Calico-Pods-Status-Kubernetes-Debian12](https://github.com/WMaksim10/Scripts/assets/91484236/4957cec2-799a-4db4-9c0d-5e3afee0b183)

**Perfect, now check nodes status again,**

![Nodes-Status-Post-Calico-Installation-K8s-Debian12-768x123](https://github.com/WMaksim10/Scripts/assets/91484236/9f53a7f1-e4f4-41ab-8aeb-d5001d9bc583)

**Great, above confirms that master and worker nodes are in ready state.**

## Install and configure nginx with HPA (HorizontalPodAutoscaling)

### 1. Install metrics-server

**The first step is to download the latest Metrics Server manifest file from the Kubernetes GitHub repository.**

`wget https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml`

### 2. Modify Metrics Server Yaml File

**Now, go into the file and add this to it**

`- --kubelet-insecure-tls`

**It should look like this :**

```
spec:
  selector:
    matchLabels:
      k8s-app: metrics-server
  strategy:
    rollingUpdate:
      maxUnavailable: 0
  template:
    metadata:
      labels:
        k8s-app: metrics-server
    spec:
      containers:
      - args:
        - --cert-dir=/tmp
        - --secure-port=10250
        - --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname
        - --kubelet-use-node-status-port
        - --metric-resolution=15s
        - --kubelet-insecure-tls
```

### 3. Deploy Metrics Server

`kubectl apply -f components.yaml`

**After deploying the Metrics Server, verify it’s status by checking the pods status which is running in the kube-system namespace,**

`kubectl get pods -n kube-system`

![Metrics-Server-Pods-Status-Kube-System-768x280](https://github.com/WMaksim10/Scripts/assets/91484236/a5694511-e2ec-4494-977c-9ea18ce063db)

**Finally, you can test the metrics server by running following kubectl command,**

`kubectl top nodes`

### 4. Deploy Nginx with HPA

**Only on master**

**Create the configuration file for nginx**

`touch nginx.yaml`

`nano nginx.yaml`

```
apiVersion: v1
kind: Service
metadata:
  name: nginx-svc
  labels:
    app: nginx
spec:
  ports:
  - port: 80
  selector:
    app: nginx
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "200m"
```

**Apply the configuration file to kubernetes**

`kubectl apply -f nginx.yaml`

**Add an external IP (the masters IP in my case) to your service**

`kubectl patch svc nginx-svc -p '{"spec":{"externalIPs":["<external_IP>"]}}'`

**Finally configure HPA (You can change the min an max variables if you want, this is the maximum and minimum number of pods that you can have for nginx)**

`kubectl autoscale deployment nginx-deployment --cpu-percent=50 --min=1 --max=20`

## 5. Tests

**Now you can test if your HPA works**

**First you need to install apache2 (this is what I used, but I'm sure there are a lot of other ways to do it)**

`apt install apache2 -y`

**With apache2 comes ApacheBench, and it is a great way to stress test. I used the following command to test mine**

`ab -n 10000000 -c 10 http://<External_IP>/`











Source : https://www.linuxtechi.com/install-kubernetes-cluster-on-debian/