[toc]

### nginx手册

https://gitee.com/liguangtao_home/course.git

### Nginx 代理和linux服务

~~~
登录服务器
ssh root@服务器公网ip地址

cd / 进入根目录

mkdir home 创建目录

touch index.js 创建文件
cat index.js   查看文件内容

vim index.js 编辑文件内容

	显示编辑行号
	:set nu
	：set nonu
	
	esc进入命令模式
	命令模式下 Shift + Z + Z === :wq 保存退出
	u撤销
	i编辑模式

### 配置本地ssh配置，连接远程服务器
vim ~/.ssh/config

Host 192.140.188.151
    HostName 192.140.188.151
    User your-username
    HostKeyAlgorithms +ssh-rsa
    PubkeyAcceptedKeyTypes +ssh-rsa
~~~

### 免费开源ftp上传 filezila

~~~
https://www.filezilla.cn/download/client  中文网
~~~

### Nginx安装

~~~bash
# 添加EPEL仓库
sudo yum install epel-release

# 安装Nginx
sudo yum install nginx

# 启动Nginx服务
sudo systemctl start nginx

# 设置开机自启
sudo systemctl enable nginx

#启动
sudo nginx 
#关闭
nginx -s stop

nginx -v  查看安装版本

rpm -ql nginx   查看安装的位置



nginx -s reload 重启  

sudo service nginx restart 重启服务

sudo nginx 运行

#配置文件结构
主配置文件：/etc/nginx/nginx.conf

自定义配置文件：/etc/nginx/conf.d/目录下（推荐）

默认站点目录：/usr/share/nginx/html
~~~

### 基本HTTP代理

~~~base
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:3000;  # 代理到本地的3000端口
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
~~~



### nvm安装

~~~
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
~~~

### git安装

~~~
yum install git
~~~

