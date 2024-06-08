# Oracle服务器搭建教程

# Oracle Cloud新建实例

<aside>
⚠️ **终止甲骨文云实例时，一定要勾选"永久删除附加的引导卷"**

</aside>

[2021年申请永久免费甲骨文云Oracle Cloud并创建实例最全攻略](https://zhuanlan.zhihu.com/p/352736372)

## 网络接口配置

![Untitled](Oracle%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%90%AD%E5%BB%BA%E6%95%99%E7%A8%8B%2083be2d1f690b448f969dbb2c030abbd9/Untitled.png)

## 保存私有密钥到本地

![Untitled](Oracle%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%90%AD%E5%BB%BA%E6%95%99%E7%A8%8B%2083be2d1f690b448f969dbb2c030abbd9/Untitled%201.png)

**什么是公钥和私钥？**

公钥（Public Key）与私钥（Private Key）是通过加密算法得到的一个密钥对（即一个公钥和一个私钥，也就是非对称加密方式）。公钥可对会话进行加密、验证数字签名，只有使用对应的私钥才能解密会话数据，从而保证数据传输的安全性。公钥是密钥对外公开的部分，私钥则是非公开的部分，由用户自行保管。

## 入站和出站规则

新建的甲骨文云帐号是关闭了所有的入站连接的,需要在VNIC的子网中处添加规则允许入站

- 添加入站规则
    
    ```markdown
    源CIDR: 0.0.0.0/1
    协议: TCP
    目的地端口范围: 22 (ssh端口)
    ```
    
    ![Untitled](Oracle%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%90%AD%E5%BB%BA%E6%95%99%E7%A8%8B%2083be2d1f690b448f969dbb2c030abbd9/Untitled%202.png)
    

## 出入站规则区别

> 入站规则控制着进入服务器的流量，即从外部网络流向服务器的流量。因此，你需要确保在服务器上设置了允许来自外部网络的流量通过某端口的入站规则。
> 
> 
> <aside>
> ⚠️ `例如从本地访问服务器中的网站8501，需要将入站端口8501/tcp打开`
> 
> </aside>
> 

> 出站规则则控制着离开服务器的流量，即从服务器流向外部网络的流量。在这个情况下，服务器向外部网络发出的流量并不影响外部网络访问服务器上的网页。
> 
> 
> <aside>
> ⚠️ 例如Streamlit的外部URL功能，则需要将出站端口8501/tcp打开
> 
> </aside>
> 

## 初始环境配置

设置完后通过Termius等工具远程ssh (通过私有密钥)

- 初始配置
    
    ```bash
    1. 安装相关依赖
    CentOS如下
    sudo yum -y install wget
    sudo yum update -y && yum install curl -y
    
    Ubuntu如下
    sudo apt-get install wget
    sudo apt-get update
    sudo apt-get update -y && apt-get install curl -y
    ```
    

### 防火墙配置

[Ubuntu中防火墙的使用和开放、关闭端口_ubantu 022端口怎么关闭-CSDN博客](https://blog.csdn.net/willingtolove/article/details/109863064)

```bash
#查看防火墙状态 (即使没装防火墙，可能端口也全都关闭，所以需要安装后再开端口)
sudo ufw status 
#安装防火墙
sudo apt-get install ufw 
#开启防火墙
sudo ufw enable
#添加开放规定协议的端口
sudo ufw allow 8001/tcp
#添加开放普通端口
sudo ufw allow 22
#删除端口
sudo ufw delete allow 8001/tcp
#开放限定ip地址端口
sudo ufw allow from 192.168.1.11
#关闭指定ip对应端口操作
sudo ufw allow from 192.168.1.12 to any port 3306
#重启防火墙（每次添加端口都需要重启一次)
sudo ufw reload
#关闭防火墙
sudo ufw disable
```

# VS-Code远程配置ssh访问

## 本地Windows配置OpenSSH

[](https://blog.csdn.net/qq_42785182/article/details/125653709)

1. 以管理员身份运行 PowerShell
    
    ```powershell
    Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH*'
    ```
    
2. 如果两者均尚未安装，则此操作应返回以下输出：
    
    ```powershell
    Name  : OpenSSH.Client~~~~0.0.1.0
    State : NotPresent
    
    Name  : OpenSSH.Server~~~~0.0.1.0
    State : NotPresent
    ```
    
3. 根据需要安装服务器或客户端组件：
    
    ```powershell
    # Install the OpenSSH Client
    Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
    
    # Install the OpenSSH Server
    Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
    ```
    
4. 启动并配置 OpenSSH 服务器
    
    ```powershell
    # Start the sshd service
    Start-Service sshd
    
    # OPTIONAL but recommended:
    Set-Service -Name sshd -StartupType 'Automatic'
    ```
    
5. 若要使用 PowerShell 卸载 OpenSSH 组件，请使用以下命令：
    
    ```powershell
    # Uninstall the OpenSSH Client
    Remove-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
    
    # Uninstall the OpenSSH Server
    Remove-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
    ```
    

## VS Code连接远程服务器

[「效率」使用VScode连接远程服务器进行开发](https://zhuanlan.zhihu.com/p/141205262)

1. **安装Remote-SSH**
2. **配置Remote-SSH**
    
    安装完Remote-SSH以后左侧会出现一个远程资源管理的图标，选择SSH Targets，进入config配置文件
    
    ![Untitled](Oracle%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%90%AD%E5%BB%BA%E6%95%99%E7%A8%8B%2083be2d1f690b448f969dbb2c030abbd9/Untitled%203.png)
    
    config内容 (将保存的密钥移动到C:/Users/xxx/.ssh/)
    
    ![Untitled](Oracle%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%90%AD%E5%BB%BA%E6%95%99%E7%A8%8B%2083be2d1f690b448f969dbb2c030abbd9/Untitled%204.png)
    

# 服务器配置python环境 (建议直接用docker)

[](https://blog.csdn.net/Junewang0614/article/details/123498806)

1. 下载Anaconda Linux包，ssh上传到服务器
2. **bash** 安装
    
    ```bash
    bash Anaconda3-2021.05-Linux-x86_64.sh
    ```
    
3. 配置环境变量
    - 在服务器上非root用户，不可以通过修改/etc/profile来改变环境变量。但是可以在自己目录下单独添加环境配置文件，方便个人使用。
    - 创建 **.sh**脚本，set_env.sh
    - 添加环境变量信息
        
        ```bash
        export PATH=$PATH:/home/software/anaconda3/bin # 修改为自己的bin路径
        ```
        
        ![Untitled](Oracle%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%90%AD%E5%BB%BA%E6%95%99%E7%A8%8B%2083be2d1f690b448f969dbb2c030abbd9/Untitled%205.png)
        
    - 运行生效set_env.sh
        
        ```bash
        source set_env.sh
        ```
        
    - 验证设置成功
        
        输入**python3** 和 **conda** 命令即可
        
    - 创建conda环境
        
        ```bash
        conda create -n xxx python=xxx
        conda activate xxx
        conda install pip
        ```
        
    1. 服务器端口查询
        
        [IPV6 Scanner | Online Port Scan](http://www.ipv6scanner.com/cgi-bin/main.py)
        

# Docker配置与使用

## 创建Dockerfile

在项目根目录创建Dockerfile文件

```bash
# 设置基础镜像，这里选择Python 3.8
FROM python:3.8
# 设置工作目录
WORKDIR /app
# 复制项目文件到容器中的工作目录
COPY ./AIBot-LLM /app

# 安装依赖
RUN pip install --no-cache-dir -r /app/requirements.txt

# 暴露端口
EXPOSE 8501

# 运行streamlit应用
CMD ["streamlit", "run", "chat_page.py", "--server.port", "8501"]
```

- FROM python:3.8    -从docker官网镜像中找到需要的python版本
    
    
- ---no-cache-dir是什么
    
    > **`-no-cache-dir`** 是 pip 安装命令的一个选项，用于指示 pip 在安装依赖包时不使用缓存目录。通常情况下，pip 会在本地缓存下载的依赖包，以便在下次安装相同的依赖时可以加快安装速度。缓存目录通常位于用户的主目录下的 **`.cache/pip`** 目录中。使用 **`--no-cache-dir`** 选项可以强制 pip 在每次安装依赖时都重新下载依赖包，而不使用本地缓存。这对于确保安装过程中始终使用最新版本的依赖包非常有用，尤其是在开发环境或测试环境中。
    > 
- 为什么这个requirements.txt是在 /app里面
    
    > 在 Dockerfile 中指定RUN pip install -r /app/requirements.txt的原因是因为在容器中，工作目录被设置为/app，所以需要在这个目录下安装依赖。这样做有几个好处：
    > 
    > 1. **一致性**：通过将 **`requirements.txt`** 放置在 **`/app`** 目录下，可以确保每次构建容器时都会使用相同的依赖列表。这样可以避免由于依赖不一致而导致的意外行为或错误。
    > 2. **清晰性**：将 **`requirements.txt`** 放置在 **`/app`** 目录下使得 Dockerfile 更加清晰和易读。任何查看 Dockerfile 的人都可以立即知道哪里存放了依赖列表，并且知道安装依赖的步骤。
    > 3. **便捷性**：如果将 **`requirements.txt`** 放置在其他目录下，可能需要在 Dockerfile 中进行额外的配置来指定这个路径。而将其放置在工作目录下可以简化这个过程，因为默认情况下 Dockerfile 会在工作目录中进行操作。

## 本地 ( windows) 安装docker

1. 打开Hyper-v
    
    <aside>
    ⚠️ 进入电脑的控制面板->程序->启用或关闭Windows功能->把Hyper-v勾上，启用后电脑会重启
    
    </aside>
    
    ![Untitled](Oracle%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%90%AD%E5%BB%BA%E6%95%99%E7%A8%8B%2083be2d1f690b448f969dbb2c030abbd9/Untitled%206.png)
    
2. 下载docker for windows
    
    <aside>
    ⚠️ 确保打开虚拟化 (如果没有，必须重启在BIOS界面打开虚拟化)
    
    </aside>
    
    ![Untitled](Oracle%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%90%AD%E5%BB%BA%E6%95%99%E7%A8%8B%2083be2d1f690b448f969dbb2c030abbd9/Untitled%207.png)
    
3. 更改工作目录，不然镜像放在C盘要爆炸
    
    ![Untitled](Oracle%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%90%AD%E5%BB%BA%E6%95%99%E7%A8%8B%2083be2d1f690b448f969dbb2c030abbd9/Untitled%208.png)
    

## 本地使用Docker

### 构建镜像

使用命令行进入到项目根目录( -t 打tag)

```bash
docker build -t <image name>:<tag name> .
```

这会基于Dockerfile中的指令构建一个名为<i**mage name >**的镜像

<tag name>默认为latest

### 本地运行镜像进行验证

```bash
docker run -p 8501:8501 <image name>
```

<aside>
⚠️ 这会将容器内部的8501端口映射到主机的8501端口上，并在本地运行Streamlit应用程序。但是在本地访问依然需要用localhost:8501进行访问

</aside>

### 推送到Docker Hub

1. 登录到Docker Hub账户
    
    ```bash
    docker login
    ```
    
2. Docker Hub新建仓库
    
    ![Untitled](Oracle%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%90%AD%E5%BB%BA%E6%95%99%E7%A8%8B%2083be2d1f690b448f969dbb2c030abbd9/Untitled%209.png)
    
3. 标记镜像，添加你的用户名和仓库名
    
    ```bash
    docker tag <镜像名> yourusername/<仓库名>:<tag name>
    ```
    
4. 推送镜像
    
    ```bash
    docker push yourusername/<仓库名>:<tag name>
    ```
    

## 云端Ubuntu使用Docker

### 安装和启动docker

```bash
sudo apt update
sudo apt install docker.io
sudo systemctl start docker
docker --version
```

### 拉取镜像并运行

```bash
sudo docker pull yourusername/<仓库名>:<tag name>
sudo docker run -p 8501:8501 yourusername/<仓库名>:<tag name>
sudo docker run -d -p 8501:8501 yourusername/<仓库名>:<tag name>   #-d 后台执行
```

## Docker 相关指令

```bash
#查看镜像
docker images
#查看容器
docker ps
#查看所有容器，包括已经停止的容器 (如果 **docker ps** 没有显示任何正在运行的容器，
#但仍然无法删除镜像，可能是因为有已经停止但未被删除的容器依然在使用该镜像。)
docker ps -a
#停止容器
docker stop <container ID>
#删除容器
docker rm <container ID>
docker rm -f <container ID> #强制删除
#删除镜像
docker rmi <镜像名>:<tag name>
docker rmi -f <镜像名>:<tag name> #强制删除
```

# Ansible自动化运维

## Ansible介绍

Ansible是一种自动化工具，用于配置管理、应用部署和任务自动化。它可以帮助管理大型网络和系统基础架构，减少了手动操作的工作量，提高了效率和一致性。通过ssh协议实现。

## Ansible框架

- Ansible的框架主要由以下几个核心组件组成：
    1. **Inventory（清单）**：
    用来管理目标主机的配置文件，其中包含了主机名或IP地址以及它们所属的分组。
    2. **Playbooks（剧本）**：
    每个Playbook包含一个或多个任务（tasks），用来描述要在目标主机上执行的操作。
    3. **Tasks（任务）**：
    任务是Playbook中的基本单位，用来描述在目标主机上要执行的具体操作。
    4. **Modules（模块）**：
    模块是Ansible的核心组件，用来执行各种操作。
    5. **Handlers（处理器）**：
    处理器是一种特殊的任务，用来在Playbook中定义在特定条件下执行的操作。通常用于在任务执行完成后触发服务重启、配置更新等操作。
    6. **Roles（角色）**：
    角色是一种组织Playbooks的方式，用来将相关的任务、变量和文件组织在一起，以便复用和维护。一个角色通常包含tasks、handlers、variables、defaults、files等目录，每个目录中包含了相应的文件和配置。
    
    ```markdown
    .
    ├── host_vars/
    │   ├── config.yaml #Variable name
    ├── inventory/
    │   ├── hosts.ini #host name
    ├── roles/
    │   ├── deploy-backend/tasks   #deploy backend yaml file
    │   ├── deploy-docker/tasks    #deploy docker yaml file
    │   ├── deploy-frontend/tasks  #deploy frontend yaml file
    │   ├── deploy-git/tasks       #git clone yaml file
    │   ├── deploy-harvester-git/tasks  #git harvester yaml file
    │   ├── deploy-harvester-instance/tasks    #create harvester instance yaml file
    │   ├── deploy-harvester/tasks   #deploy harvester yaml file
    │   └── pre-install/tasks   #deploy related environment yaml file
    ├── README.md
    ├── ansible-backend.sh
    ├── ansible-frontend.sh
    ├── ansible-harvester.sh
    ├── cloud_key.pem      #ssh key
    ├── openrc.sh          #Melbourne Research Cloud OpenStack
    ├── run.sh
    ├── setup-backend.yaml
    ├── setup-frontend.yaml
    ├── setup-harvester.yaml
    └── setup.yaml
    ```
    

## Ansible文件结构

```markdown
.
├── host_vars/
│   ├── config.yaml #Variable name
├── inventory/
│   ├── hosts.ini #host name
├── roles/
│   ├── deploy-backend/tasks   #deploy backend yaml file  
│   ├── deploy-docker/tasks    #deploy docker yaml file  
│   ├── deploy-frontend/tasks  #deploy frontend yaml file  
│   ├── deploy-git/tasks       #git clone yaml file  
│   └── pre-install/tasks   #deploy related environment yaml file 
├── openrc.sh          #OpenStack
├── run.sh
└── setup.yaml
```

## Ansible实践一 （云端服务器本地配置docker）

![Untitled](Oracle%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%90%AD%E5%BB%BA%E6%95%99%E7%A8%8B%2083be2d1f690b448f969dbb2c030abbd9/Untitled%2010.png)

1. 服务器里安装ansible
    
    ```bash
    sudo apt update
    sudo apt install ansible
    ```
    
2. run.sh执行文件
    
    ```bash
    chmod +x [run.sh](http://run.sh/)  #添加权限
    ./run.sh
    ```
    
    ```bash
    ansible-playbook  -i inventory/hosts.ini setup.yaml
    ```
    
3. hosts.ini
    
    ```bash
    [localhost]
    IP_address ansible_connection=local
    ```
    
4. setup.yaml
    
    ```yaml
    - hosts: localhost
      become: true  #become=True，使用sudo
      gather_facts: true #设置为true表示Ansible在执行任务前会收集关于主机的信息。这些信息包括主机名、IP地址、操作系统等。
      vars_files:
        - host_vars/config.yaml
      roles:
        - role: pre-install
        - role: deploy-docker
    ```
    
5. pre-install/tasks/main.yaml
    
    ```yaml
    - name: Install wget  #指定要操作的软件包名称
      apt:        #通过apt工具，也可用ansible.builtin.apt，确保在Ansible脚本中对APT软件包进行了管理
        name: wget
        state: present   #指定软件包的状态，例如present表示安装，absent表示卸载
      become: true
    
    - name: Update apt-get update
      apt:
        update_cache: yes
      become: true
    ```
    
6. deploy-docker/tasks/main.yaml部署docker
    
    ```yaml
    - name: Install docker
      apt:
        name: docker.io
        state: present
        update_cache: true
    ```