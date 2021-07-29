```bash
sudo iptables -F && sudo iptables -X && sudo iptables -F -t nat && sudo iptables -X -t nat

cat <<EOF >  /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

modprobe br_netfilter
sysctl -p /etc/sysctl.d/k8s.conf
sysctl --system
```

```bash
# 修改hostname
vim /etc/hostname 
# 将本机IP指向hostname
vim /etc/hosts	
```

禁用SELINUX：
```bash
$ setenforce 0
$ cat /etc/selinux/config
SELINUX=disabled

# 查看SELinux状态
sestatus	
SELinux status: disabled
```

禁用swap：
```bash
vim /etc/fstab 
#/dev/mapper/cl-swap     swap                    swap    defaults        0 0
```

安装docker：
```bash
cat <<EOF | sudo tee /etc/docker/daemon.json
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
  },
  "storage-driver": "overlay2"
}
EOF
```

安装kubeadm：
```bash
echo "deb https://mirrors.aliyun.com/kubernetes/apt kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list
# 下载 https://packages.cloud.google.com/apt/doc/apt-key.gpg
cat apt-key.gpg | sudo apt-key add -
sudo apt-get update && sudo apt-get install -y kubelet kubeadm kubectl && sudo apt-mark hold kubelet kubeadm kubectl
```

master init kubeadm：
```bash
kubeadm config print init-defaults > kubeadm-init.yaml
# 将advertiseAddress: 1.2.3.4修改为本机地址
# 将imageRepository: k8s.gcr.io修改为imageRepository: registry.cn-hangzhou.aliyuncs.com/google_containers

kubeadm config images pull --config kubeadm-init.yaml 
docker pull coredns/coredns:1.8.0
docker tag coredns/coredns:1.8.0 registry.cn-hangzhou.aliyuncs.com/google_containers/coredns:v1.8.0


kubeadm init --config kubeadm-init.yaml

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

kubeadm join 172.10.100.116:6443 --token abcdef.0123456789abcdef \
        --discovery-token-ca-cert-hash sha256:7ff4ce77beb00ffa827e8e0b42f27172ddee8c6480d4953ec542aca8576b1d00 
```

如果忘记保存上面的 token 和 sha256 值的话：
```bash
kubeadm token list
openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der 2>/dev/null | openssl dgst -sha256 -hex | sed 's/^.* //'
```


wget https://docs.projectcalico.org/v3.8/manifests/calico.yaml
cat kubeadm-init.yaml | grep serviceSubnet:
    serviceSubnet: 10.96.0.0/12
sed -i 's/192.168.0.0\/16/10.96.0.0\/12/g' calico.yaml
kubectl apply -f calico.yaml

kubectl completion bash >/etc/bash_completion.d/kubectl

kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.2.0/aio/deploy/recommended.yaml