1.0
安装
yum install -y docker-io

启动docker
service docker start

将docker加入开机启动
chkconfig docker on

搜索镜像（搜索一个centos镜像）
docker search centos

pull 一个centos 的映像
docker pull centos

查看pull下俩的镜像的list
docker images

运行pull下的docker容器
docker run --name nginx-lch -it centos
-it (重新分配一个伪输入终端)

nginx依赖的相关包的安装
yum install -y wget gcc gcc-c++ make openssl-devel


nginx 的网站copy nginx的链接 下载nginx
wget http://nginx.org/download/nginx-1.13.0.tar.gz

pcre download
wget ftp://ftp.csx.cam.ac.uk/pub/software/programming/pcre/pcre-8.39.tar.gz

移动download的包到/usr/local/src
mv *.gz /usr/local/src
cd usr/local/src
[root@nginx-lch src]# tar zxf pcre-8.39.tar.gz 
[root@nginx-lch src]# tar zxf nginx-1.13.0.tar.gz 

cd nginx-1.13.0
[root@nginx-lch nginx-1.13.0]# useradd -s /sbin/nologin -M www

[root@nginx-lch nginx-1.13.0]# ./configure --prefix=/usr/local/nginx --user=www --group=www --with-http_ssl_module --with-http_stub_status_module --with-pcre=/usr/local/src/pcre-8.39


make
make install

[root@iZ2zehnl4r8nvb04cgw167Z ~]# docker commit -m "my nginx" c51650ab5ccc lichunhui/my-nginx:v1

docker run -d -p 92:80 lichunhui/my-nginx:v1

[root@iZ2zehnl4r8nvb04cgw167Z ~]# docker run -d -p 92:80 lichunhui/my-nginx:v1 /usr/local/nginx/sbin/nginx
