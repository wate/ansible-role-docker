docker
=================

Setup docker

OS Platform
-----------------

### Debian

- trixie
- bookworm

Role Variables
--------------

### [defaults/main.yml](defaults/main.yml)

設定方法の詳細については[defaults/main.yml](defaults/main.yml)のサンプルコードなどを参照してください。

#### `docker_packages`

インストールするパッケージ

#### `docker_conflicting_packages`

導入前に削除する競合パッケージ  
@see https://docs.docker.com/engine/install/debian/#uninstall-old-versions

`docker.io`やDebianの`containerd`があると、`docker-ce`と`containerd.io`が競合して導入に失敗します。  
そのため、公式の「Uninstall old versions」に合わせて削除します。  
削除は`apt remove`相当で、設定やデータ(`/var/lib/docker`)は消しません。  
`runc`と`containerd`を消すと、そのホストで動いているDockerは止まります。  
Dockerを動かしているホストに適用する場合は、先に影響を確かめてください。

#### `docker_cfg`

Dockerの設定

#### `docker_install_ufw_docker`

ufw-dockerのインストールおよび適用を行うか否か  
@see https://github.com/chaifeng/ufw-docker/

ufwを使っているホストでは、Dockerが公開したポートがufwの規則を迂回します。  
@see https://docs.docker.com/engine/install/debian/#firewall-limitations  
この迂回を防ぐには`docker_install_ufw_docker: true`にします。  
既定は`false`です。

### 対応外

`docker-ce-rootless-extras`は導入しません。  
このロールはrootful前提で動かします。  
rootlessで使う場合は、公式の手順を別途適用してください。

### [vars/main.yml](vars/main.yml)

設定値については[vars/main.yml](vars/main.yml)を参照してください。

#### `docker_apt_key_url`

#### `docker_apt_key_dest`

Example Playbook
--------------

```yaml
- hosts: servers
  roles:
    - role: docker
```

License
--------------

Apache License 2.0
