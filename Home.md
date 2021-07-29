```bash
sudo iptables -F && sudo iptables -X && sudo iptables -F -t nat && sudo iptables -X -t nat

cat <<EOF >  /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

modprobe br_netfilter
#sysctl -p /etc/sysctl.d/k8s.conf
#sysctl --system

# 查看SELinux状态
sestatus	
SELinux status: disabled
# 禁用SELINUX：
setenforce 0
vim /etc/selinux/config
SELINUX=disabled

# 禁用swap：
vim /etc/fstab 
#/dev/mapper/cl-swap     swap                    swap    defaults        0 0

# 修改hostname
vim /etc/hostname 
# 将本机IP指向hostname
vim /etc/hosts	
```

安装docker：
```bash
sudo apt-get update && sudo apt-get install -y apt-transport-https ca-certificates curl gnupg lsb-release \
 && curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg \
 && echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null \
 && sudo apt-get update && sudo apt-get install -y docker-ce docker-ce-cli containerd.io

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
docker pull coredns/coredns
docker tag coredns/coredns:1.8.0 registry.cn-hangzhou.aliyuncs.com/google_containers/coredns:v1.8.0


#kubeadm init --config kubeadm-init.yaml
kubeadm init --apiserver-advertise-address=172.10.100.116 --control-plane-endpoint=cluster-endpoint --pod-network-cidr=10.244.0.0/16 --image-repository=registry.cn-hangzhou.aliyuncs.com/google_containers

wget https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
kubectl apply -f  kube-flannel.yml

echo 'source <(kubectl completion bash)' >>~/.bashrc
export KUBECONFIG=/etc/kubernetes/admin.conf
```

如果忘记保存上面的 token 和 sha256 值的话：
```bash
kubeadm token list
openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der 2>/dev/null | openssl dgst -sha256 -hex | sed 's/^.* //'
```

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

You can now join any number of control-plane nodes by copying certificate authorities
and service account keys on each node and then running the following as root:

  kubeadm join cluster-endpoint:6443 --token xk9iw1.ydhk3mw9ss72wch8 \
        --discovery-token-ca-cert-hash sha256:2b7b713af0261b08490e7710db55f23a3c3016410c85d2dbfb1a607ee48b04d4 \
        --control-plane 

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join cluster-endpoint:6443 --token xk9iw1.ydhk3mw9ss72wch8 \
        --discovery-token-ca-cert-hash sha256:2b7b713af0261b08490e7710db55f23a3c3016410c85d2dbfb1a607ee48b04d4 


```bash
wget https://docs.projectcalico.org/v3.8/manifests/calico.yaml
cat kubeadm-init.yaml | grep serviceSubnet:
    serviceSubnet: 10.96.0.0/12
sed -i 's/192.168.0.0\/16/10.96.0.0\/12/g' calico.yaml
kubectl apply -f calico.yaml

kubectl completion bash >/etc/bash_completion.d/kubectl

kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.2.0/aio/deploy/recommended.yaml
```

