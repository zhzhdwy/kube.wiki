[toc]
## 测试环境说明
本测试环境将曲master、node01、node02和node03三个独立的主机组成，它们分别拥有4核心的CPU及46的内存资源,操作系统环境均为centos751804.
## 各主机需要预设的系统环境

### 借助于NTP服务设定各节点时词精确同步

```shell
yum install -y epel-release vim wget
systemctl start chronyd.service
systemctl enable chronyd.service
```

### 通过DNS完成各节点的主机名称解析,测试环堤主机数量较少时也可以使用 hosts文件进行;
```shell
cat >> /etc/hosts << EOF
192.168.0.10 master 
192.168.0.11 node1  
192.168.0.12 node2  
192.168.0.13 node3
EOF
```


### 闭各节点的 Iptables或read服务,并确保它们被禁止随系统引导过程启动
```shell
systemctl stop firewalld && systemctl disable firewalld
systemctl disable iptables && systemctl stop iptables
```

### 各节点禁用 SELinux

```shell
setenforce 0
sed -i "s#SELINUX=enforcing#SELINUX=disabled#g" /etc/selinux/config
```

### 各带点禁用所有的Swap设备
> 去掉/etc/fstab中swap类型的文件，**一定要关。不然会有奇奇怪怪的现象，特别烦人**
```shell
swapoff -a
#检查swaps
cat /proc/swaps
```
注释掉vi /etc/fstab中的
/dev/mapper/centos-swap swap swap default 0 0

```shell
# 关闭Swap，机器重启后不生效
swapoff -a

# 修改/etc/fstab永久关闭Swap
cp -p /etc/fstab /etc/fstab.bak$(date '+%Y%m%d%H%M%S')
# Redhat
sed -i "s/\/dev\/mapper\/rhel-swap/\#\/dev\/mapper\/rhel-swap/g" /etc/fstab
# CentOS
sed -i "s/\/dev\/mapper\/centos-swap/\#\/dev\/mapper\/centos-swap/g" /etc/fstab
# 修改后重新挂载全部挂载点
mount -a

# 查看Swap
free -m
cat /proc/swaps

systemctl daemon-reload 
systemctl restart kubelet
```

### 若要使用ipvs模型的proxy
```shell
cat >>  /etc/sysconfig/modules/ipvs.modules << EOF
#!/bin/bash
ipvs_mods_dir="/usr/lib/modules/$(uname -r)/kernel/net/netfilter/ipvs"
for mod in $(ls $ipvs_mods_dir | grep -o "^[^.]*"); do
    /usr/sbin/modinfo -F filename $mod &> /dev/null
    if [ $? -eq 0 ]; then
        /sbin/modprobe $mod
    fi
done
EOF
chmod +x  /etc/sysconfig/modules/ipvs.modules
bash /etc/sysconfig/modules/ipvs.modules

```

```yaml

```
> 以下命令应该是初始化命令，可以参见初始化部分后执行下面命令

将以上配置保存在kubeadm-config.yaml，后执行相应命令：
```shell
kubeadm init --config kubeadm-config.yaml --ignore-preflight-errors=Swap
```

###  docker安装
> 阿里源地址 https://opsx.alibaba.com/mirror
```shell
wget -O /etc/yum.repos.d/docker-ce.repo https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
yum install -y docker-ce
```

- https代理服务，由于国内环境无法直接下载k8s官方镜像，所以可以使用代理访问。如果没有代理该项可不写。官方镜像可以去docker hub上下载改名使用。
- 在/usr/lib/systemd/system/docker.service中配置如下：
    >Environment="HTTPS_PROXY=PROTOCOL://HOST:PORT"
    >Environment="NO_PROXY=192.168.0.0/16,127.0.0.0/8"
```shell
Environment="HTTPS_PROXY=http://127.0.0.1:1080"
Environment="NO_PROXY=192.168.0.0/16,127.0.0.0/8,172.18.0.0/16"
```

- ss 代理方式
```shell
# 给docker安装代理
mkdir -p /etc/systemd/system/docker.service.d
cat > /etc/systemd/system/docker.service.d/http-proxy.conf << EOF
[Service]
Environment=HTTP_PROXY=socks5://192.168.8.100:1080/
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
systemctl show --property=Environment docker
Environment=HTTP_PROXY=socks5://127.0.0.1:1080/
# 安装sslocal
wget https://bootstrap.pypa.io/get-pip.py
python get-pip.py
#pip install shadowsocks
# 上面是2.8不支持gcm，下面是3.0
sudo pip install https://github.com/shadowsocks/shadowsocks/archive/master.zip -U
cat > /etc/shadowsocks.json <<EOF
{
    "server": "c7s1.jamjams.net",
    "local_address": "127.0.0.1",
    "server_port": 16219,
    "local_port": 1080,
    "password": "qRE6k9gfJp",
    "timeout": 600,
    "method": "aes-256-gcm"
}
EOF

sslocal -c /etc/shadowsocks.json -d start
```

>报错解决：load libsodium failed with path None
#因为这库是基于C语言的，所以我们先去安装GCC
yum -y groupinstall "Development Tools"
#下载最新稳定版本
wget https://download.libsodium.org/libsodium/releases/LATEST.tar.gz
#解压
tar xf LATEST.tar.gz && cd libsodium
#编译
./configure && make -j4 && make install
echo /usr/local/lib > /etc/ld.so.conf.d/usr_local_lib.conf
ldconfig


- docker 1.13后悔自动设置iptables的forward默认策略为drop，可能会影响kubernetes集群依赖的报文转发功能，可以在/usr/lib/systemd/system/docker.service文件中，在“ExecStart=/usr/bin/dockerd”下面增加如下：
```shell
ExecStartPost=/usr/sbin/iptables -P FORWARD ACCEPT
```
完成后重启docker服务：
```shell
systemctl daemon-reload
systemctl restart docker.service
systemctl enable docker.service
docker info
```

### 确定额外系统参数为1
```shell
[root@master ~]# sysctl -a | grep bridge
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
```
不为1的话，将以上内容复制到新创建的/etc/sysctl.d/k8s.conf中,并用以下命令启用：
```shell
cat >> /etc/sysctl.d/k8s.conf << EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF
sysctl -p /etc/sysctl.d/k8s.conf
```

### 安装kuberadm和kuberctl

- 阿里云上找到kubernetes的在线源，在线生成kube的源。
```shell
cat > /etc/yum.repos.d/kubernetes.repo << EOF
[kubernetes]
name=Kubernetes Repository
baseurl=https://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64/
gpgcheck=1
gpgkey=https://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg https://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg
EOF
yum list all | grep "kube"
yum install -y kubectl kubeadm
rpm -ql kubelet
rpm -ql kubeadm
```


### 确保各程序版本一致

- kubeadm初始化信息查看，kubeadm config print init-defaults。其中要注意的是安装的kubernetesVersion要和rpm -q kubeadm，rpm -q kubelet中的版本相同。如果不满足的可以配置.yaml文件用--config或者--参数配置进行修改。
```shell
[root@master ~]# rpm -q kubelet
kubelet-1.15.0-0.x86_64
[root@master ~]# rpm -q kubeadm
kubeadm-1.15.0-0.x86_64
```


### 下载kubernetes镜像
- kubeadm使用docker启用相关部件，但是由于国内环境原因。所以无法下载到需要的镜像，可以使用其他网站相同镜像改名的方式来获取需要的镜像。我们选择获取的是docker hub中的进行。
> 以下方式可以获取所需镜像名称和拉取k8s官方进行，如果有代理可以参照docker安装中的代理步骤操作。操作完成后即可直接拉取镜像。
> kubeadm config images list
> kubeadm config images pull


- 没有外网代理的只能打包下载或者docker hub、阿里hub上下载改名。
```shell
docker pull mirrorgooglecontainers/kube-apiserver-amd64:v1.15.2
docker pull mirrorgooglecontainers/kube-controller-manager-amd64:v1.15.2
docker pull mirrorgooglecontainers/kube-scheduler-amd64:v1.15.2
docker pull mirrorgooglecontainers/kube-proxy-amd64:v1.15.2
docker pull mirrorgooglecontainers/pause:3.1
docker pull mirrorgooglecontainers/etcd-amd64:3.3.10
docker pull coredns/coredns:1.3.1

docker tag docker.io/mirrorgooglecontainers/kube-proxy-amd64:v1.15.2 k8s.gcr.io/kube-proxy:v1.15.2
docker tag docker.io/mirrorgooglecontainers/kube-scheduler-amd64:v1.15.2 k8s.gcr.io/kube-scheduler:v1.15.2
docker tag docker.io/mirrorgooglecontainers/kube-apiserver-amd64:v1.15.2 k8s.gcr.io/kube-apiserver:v1.15.2
docker tag docker.io/mirrorgooglecontainers/kube-controller-manager-amd64:v1.15.2 k8s.gcr.io/kube-controller-manager:v1.15.2
docker tag docker.io/mirrorgooglecontainers/etcd-amd64:3.3.10  k8s.gcr.io/etcd:3.3.10
docker tag docker.io/mirrorgooglecontainers/pause:3.1  k8s.gcr.io/pause:3.1
docker tag docker.io/coredns/coredns:1.3.1  k8s.gcr.io/coredns:1.3.1


```

> 无法拉取docker hub镜像解决方案
> 修改或新增 /etc/docker/daemon.json
```shell
# vi /etc/docker/daemon.json
{
"registry-mirrors": ["http://hub-mirror.c.163.com"]
}
# 重启进程
systemctl restart docker.service
```

## master安装
### 初始化安装kubelet集群
- kubelet安装时的配置文件/etc/sysconfig/kubelet，如果有需要可以在配置中修改。例如开启swap需要再配置文件中加入：
```shell
cat >> /etc/sysconfig/kubelet << EOF
KUBELET_EXTRA_ARGS="--fail-swap-on=false"
EOF
```
- dry-run可以测试初始化
kubeadm init --kubernetes-version="v1.17.3" --pod-network-cidr="10.244.0.0/16"  --service-dns-domain=zhzhdwy.com  --ignore-preflight-errors=Swap --dry-run
kubeadm init --kubernetes-version="v1.17.3" --control-plane-endpoint=192.168.8.100  --pod-network-cidr="10.244.0.0/16" --service-dns-domain=zhzhdwy.com --ignore-preflight-errors=Swap  --dry-run

--pod-network-cidr="10.244.0.0/16" 这个是Flannel网络插件的必选项

- 初始化完成
去掉--dry-run后运行以下命令：
```shell
kubeadm init --kubernetes-version="v1.15.2" --pod-network-cidr="10.244.0.0/16"  --ignore-preflight-errors=Swap
```
- 在执行init完成后，日志末尾有一个join命令，该命令是node节点加入集群的命令。可将该命令记录在本地。
```shell
kubeadm join 192.168.6.180:6443 --token fgzqpa.d1sph9iz5zniiaq1 --discovery-token-ca-cert-hash sha256:44f349ff0f17a9a6ba09eedca77153cbcd5b0c801d39a928de7cf7f44618bc95
```

- 配置一下步骤以便使用kubuctl连接apiserver
```shell
# 测试环境
mkdir .kube
cp /etc/kubernetes/admin.conf .kube/config
# 生产环境
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### 安装网络插件
在https://github.com/coreos/flannel中有介绍
```shell
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
# 安装前
[root@master ~]# kubectl get nodes
NAME     STATUS     ROLES    AGE   VERSION
master   NotReady   master   11m   v1.15.0
# 安装后
[root@master ~]# kubectl get pods -n kube-system
NAME                             READY   STATUS    RESTARTS   AGE
coredns-5c98db65d4-764gp         1/1     Running   0          17m
coredns-5c98db65d4-7tng8         1/1     Running   0          17m
etcd-master                      1/1     Running   0          16m
kube-apiserver-master            1/1     Running   0          16m
kube-controller-manager-master   1/1     Running   0          16m
kube-flannel-ds-amd64-9md5g      1/1     Running   0          2m26s
kube-proxy-4pp5s                 1/1     Running   0          17m
kube-scheduler-master            1/1     Running   0          16m
[root@master ~]# kubectl get nodes
NAME     STATUS   ROLES    AGE   VERSION
master   Ready    master   18m   v1.15.0
```
> master 安装完成

## node加入集群
- 使用master初始化日志中最后一个命令来安装加入集群

```shell
kubeadm join 192.168.6.180:6443 --token fgzqpa.d1sph9iz5zniiaq1 --discovery-token-ca-cert-hash sha256:44f349ff0f17a9a6ba09eedca77153cbcd5b0c801d39a928de7cf7f44618bc95
```

- node中有三个关键images，可以手动下载docker hub中的，然后再改名

>k8s.gcr.io/pause:3.1
k8s.gcr.io/kube-proxy:v1.15.0
flannel

 - node 上也可以使用kubectl，但是要有master上.kube/config文件


```shell
cat > pull.sh << EOF
echo ""
echo "=========================================================="
echo "Pull Kubernetes Images from aliyuncs.com ......"
echo "=========================================================="
echo ""

MY_REGISTRY=registry.cn-hangzhou.aliyuncs.com/openthings
KUBE_VERSION=v1.17.3
ETCD_VERSION=3.4.3-0
PAUSE_VERSION=3.1
DNS_VERSION=1.6.5

## 拉取镜像
docker pull ${MY_REGISTRY}/k8s-gcr-io-kube-apiserver:${KUBE_VERSION}
docker pull ${MY_REGISTRY}/k8s-gcr-io-kube-controller-manager:${KUBE_VERSION}
docker pull ${MY_REGISTRY}/k8s-gcr-io-kube-scheduler:${KUBE_VERSION}
docker pull ${MY_REGISTRY}/k8s-gcr-io-kube-proxy:${KUBE_VERSION}
docker pull ${MY_REGISTRY}/k8s-gcr-io-etcd:${ETCD_VERSION}
docker pull ${MY_REGISTRY}/k8s-gcr-io-pause:${PAUSE_VERSION}
docker pull ${MY_REGISTRY}/k8s-gcr-io-coredns:${DNS_VERSION}


## 添加Tag
docker tag ${MY_REGISTRY}/k8s-gcr-io-kube-apiserver:${KUBE_VERSION} k8s.gcr.io/kube-apiserver:${KUBE_VERSION}
docker tag ${MY_REGISTRY}/k8s-gcr-io-kube-scheduler:${KUBE_VERSION} k8s.gcr.io/kube-scheduler:${KUBE_VERSION}
docker tag ${MY_REGISTRY}/k8s-gcr-io-kube-controller-manager:${KUBE_VERSION} k8s.gcr.io/kube-controller-manager:${KUBE_VERSION}
docker tag ${MY_REGISTRY}/k8s-gcr-io-kube-proxy:${KUBE_VERSION} k8s.gcr.io/kube-proxy:${KUBE_VERSION}
docker tag ${MY_REGISTRY}/k8s-gcr-io-etcd:${ETCD_VERSION} k8s.gcr.io/etcd:${ETCD_VERSION}
docker tag ${MY_REGISTRY}/k8s-gcr-io-pause:${PAUSE_VERSION} k8s.gcr.io/pause:${PAUSE_VERSION}
docker tag ${MY_REGISTRY}/k8s-gcr-io-coredns:${DNS_VERSION} k8s.gcr.io/coredns:${DNS_VERSION}

echo ""
echo "=========================================================="
echo "Pull Kubernetes Images FINISHED."
echo "into registry.cn-hangzhou.aliyuncs.com/openthings, "
echo "           by openthings@https://my.oschina.net/u/2306127."
echo "=========================================================="

echo ""
EOF
```