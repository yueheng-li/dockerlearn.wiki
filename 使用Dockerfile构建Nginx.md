#Dockerfile 构建

##step1：作成一个/opt/docker-file/nginx的目录
* nginx 的DockerFile的构建
* mkdir /opt/docker-file
* cd /opt/docker-file
* mkdir nginx
* cd nginx


## step2：下载构建使用的tar.gz包
* nginx 的网站copy nginx的链接 下载nginx
* wget http://nginx.org/download/nginx-1.13.0.tar.gz

* pcre download
* wget ftp://ftp.csx.cam.ac.uk/pub/software/programming/pcre/pcre-8.39.tar.gz

## step3：作成Dockerfile文件
* vi Dockerfile

### @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
>> >  #Version 1.0> 
> > > #Author: li, chunhui

> > > #Base images 基础镜像名
> > > FROM centos

> > > #MAINTAINER 作成者
> > > MAINTAINER li, chunhui

> > > #ADD COPY文件并解压缩
> > > ADD pcre-8.39.tar.gz /usr/local/src
> > > ADD nginx-1.13.0.tar.gz /usr/local/src

> > > #RUN 执行安装命令
> > > RUN yum install -y wget gcc gcc-c++ make openssl-devel
> > > RUN useradd -s /sbin/nologin -M www

> > > #WORKDIR 当前工作目录
> > > WORKDIR /usr/local/src/nginx-1.13.0

> > > # 安装nginx
> > > RUN ./configure --prefix=/usr/local/nginx --user=www --group=www --with-http_ssl_module --with-http_stub_status_module --with-pcre=/usr/local/src/pcre-8.39 && make && make install

> > > RUN echo "daemon off;" >> /usr/local/nginx/conf/nginx.conf

> > > # 打开那个端口
> > > ENV PATH /usr/local/nginx/sbin:$PAHT
> > > EXPOSE 80

> > > #进程一直进行下去
> > > CMD ["nginx"]

wq： 保存文件

## step4：创建一个名字是nginx-lch1的镜像，并且tag是v1
docker build -t nginx-lch1:v1 /opt/docker-file/nginx/

## step5：执行
#执行
docker run -d -p 99:80 nginx-lch1:v1 /usr/local/nginx/sbin/nginx

浏览器打开ip:99 打开nginx welcome画面