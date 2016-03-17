
## 创建一个vagrant虚拟机的工作目录
### 方法一： git 自动同步 
 ```
git clone git@github.com:YunYinORG/vagrant.git
 ```

### 方法二： 手动下载Vagrantfile

 1. 新建一个文件夹(如 `D:\vagrant\` 或者 `/home/me/vagrant/`)

  注意：保证vagrant有完全的可读写权限

 2. 添加配置文件 [Vagrantfile](./Vagrantfile)

在这儿下载[https://raw.githubusercontent.com/YunYinORG/vagrant/master/Vagrantfile](https://raw.githubusercontent.com/YunYinORG/vagrant/master/Vagrantfile)

放到刚才目录下(如`D:\vagrant\Vagrantfile` 或者 `/home/me/vagrant/Vagrantfile`)


## 常用命令
vagrant 使用文档[https://docs.vagrantup.com/](https://docs.vagrantup.com/)

关机
```
vagrant halt
```
重新加载配置文件
```
vagrant reload
```
休眠和恢复
```
vagrant suspend
vagrant resume
```
更多
```
vagrant list-commands
```