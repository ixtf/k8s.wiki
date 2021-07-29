```bash
cat <<EOF >  /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sysctl --system
```

vim /etc/hostname # 修改hostname
vim /etc/hosts	# 将本机IP指向hostname
reboot -h 		# 重启(可以做完全部前期准备后再重启)

sestatus	# 查看SELinux状态
SELinux status: disabled

vim /etc/fstab 
#/dev/mapper/cl-swap     swap                    swap    defaults        0 0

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

echo "deb https://mirrors.aliyun.com/kubernetes/apt kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list

下载 https://packages.cloud.google.com/apt/doc/apt-key.gpg
cat apt-key.gpg | sudo apt-key add -

sudo apt-get update && sudo apt-get install -y kubelet kubeadm kubectl && sudo apt-mark hold kubelet kubeadm kubectl




kubeadm config print init-defaults > kubeadm-init.yaml
将advertiseAddress: 1.2.3.4修改为本机地址
将imageRepository: k8s.gcr.io修改为imageRepository: registry.cn-hangzhou.aliyuncs.com/google_containers


kubeadm config images pull --config kubeadm-init.yaml
docker pull coredns/coredns:1.8.0
docker tag coredns/coredns:1.8.0 registry.cn-hangzhou.aliyuncs.com/google_containers/coredns:v1.8.0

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
        --discovery-token-ca-cert-hash sha256:095429cbfb52d8ffa4c713febbadd5435a7f6eb53e9a6c728dda0129ae632b02 


wget https://docs.projectcalico.org/v3.8/manifests/calico.yaml
cat kubeadm-init.yaml | grep serviceSubnet:
    serviceSubnet: 10.96.0.0/12
sed -i 's/192.168.0.0\/16/10.96.0.0\/12/g' calico.yaml
kubectl apply -f calico.yaml

kubectl completion bash >/etc/bash_completion.d/kubectl

kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.2.0/aio/deploy/recommended.yaml