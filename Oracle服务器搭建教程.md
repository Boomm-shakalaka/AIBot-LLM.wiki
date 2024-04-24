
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

1. 查看防火墙状态
    
    ```bash
    sudo ufw status
    ```
    
2. 安装防火墙
    
    ```bash
    sudo apt-get install ufw
    ```
    
3. 开启防火墙
    
    ```bash
    sudo ufw enable
    ```
    
4. 添加开放规定协议的端口
    
    ```bash
    sudo ufw allow 8001/tcp
    ```
    
5. 添加开放普通端口
    
    ```bash
    sudo ufw allow 22
    ```
    
6. 删除端口
    
    ```bash
    sudo ufw delete allow 8001/tcp 
    ```
    
7. 开放限定ip地址端口
    
    ```bash
    sudo ufw allow from 192.168.1.11
    ```
    
8. 关闭指定ip对应端口操作
    
    ```bash
    sudo ufw allow from 192.168.1.12 to any port 3306
    ```
    
9. 重启防火墙（每次添加端口都需要重启一次)
    
    ```bash
    sudo ufw reload
    ```
    
10. 关闭防火墙
    
    ```bash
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
    

# 服务器配置python环境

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