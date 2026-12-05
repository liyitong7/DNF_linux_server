<!-- @format -->

# DNF 台服服务端一键安装包

## 说明

参考[XanderYe/dnf](https://github.com/XanderYe/dnf)

本包基于 CentOS 7 进行测试，其他系统未测试，可能存在部分问题。
使用一键包前，请先确认您的系统为干净的原始系统，并保证系统为最小化安装。

## 安装

```shell
chmod +x install.sh
./install.sh
```

安装完成后会自动启动游戏服务端，视服务器情况，具体出现五国时间不定。

## 其他资源

### 客户端下载

链接: https://pan.baidu.com/s/10RgXFtpEhvRUm-hA98Am4A 提取码: fybn

### 统一网关下载

链接：https://pan.baidu.com/s/1Ea80rBlPQ4tY5P18ikucfw 提取码：bbd0

### Dof7 补丁下载

链接: https://pan.baidu.com/s/1rxlGfkfHTeGwzMKUNAbSlQ 提取码: ier2

# 系统准备 Centos7

## 1. 换源

mv /etc/yum.repos.d/*.repo /etc/yum.repos.d/bak/ 2>/dev/null

curl -o /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo

yum clean all && yum makecache

## 2. 更新证书

yum install -y ca-certificates

update-ca-trust force-enable

update-ca-trust extract

curl -I https://github.com   # 验证

## 3. 一次性装齐编译依赖

yum install -y gcc gcc-c++ make zlib zlib-devel openssl-devel ncurses-devel libtool bzip2-devel

### 1. 清掉所有旧源

mkdir -p /etc/yum.repos.d/bak

mv /etc/yum.repos.d/*.repo /etc/yum.repos.d/bak/ 2>/dev/null

### 2. 写入阿里云 vault 源（注意是 $basearch，不要写死 x86_64）

cat > /etc/yum.repos.d/CentOS-Base.repo <<'EOF'

[base]

name=CentOS-7.9.2009 - Base - Aliyun

baseurl=https://mirrors.aliyun.com/centos-vault/7.9.2009/os/$basearch/

gpgcheck=1

gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

enabled=1

[updates]

name=CentOS-7.9.2009 - Updates - Aliyun

baseurl=https://mirrors.aliyun.com/centos-vault/7.9.2009/updates/$basearch/

gpgcheck=1

gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

enabled=1

[extras]

name=CentOS-7.9.2009 - Extras - Aliyun

baseurl=https://mirrors.aliyun.com/centos-vault/7.9.2009/extras/$basearch/

gpgcheck=1

gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

enabled=1

EOF

### 3. 清缓存重建

yum clean all

rm -rf /var/cache/yum

yum makecache

### 4.安装32位库

yum install -y glibc.i686 libstdc++.i686 zlib.i686 ncurses-libs.i686 libgcc.i686

ls -l /lib/ld-linux.so.2    # 应该存在了

## 4. 验证安装包完整

file src/*.tar.gz    # 应显示 gzip compressed data

ls -lh src/          # 大小应为几十/几百 MB

## 5. 装 git-lfs 并拉取 LFS 大文件

yum install -y epel-release git-lfs

cd /root/DNF_linux_server

git lfs install

git lfs pull

## 6. 项目根目录下执行安装
./install.sh
