# nginx



```shell
docker run -d --name nginx -p 80:80  -v /home/xs/docker/nginx/logs:/var/log/nginx  -v /home/xs/docker/nginx/www:/usr/share/nginx/html  -v /home/xs/docker/nginx/conf.d:/etc/nginx/conf.d    -v /home/xs/docker/nginx/nginx.conf:/etc/nginx/nginx.conf  --privileged=true nginx


/var/log/nginx  日志
/usr/share/nginx/html  文件
/etc/nginx/nginx.conf  全局配置文件 
/etc/nginx/conf.d  配置文件 默认配置文件

设置域名访问
defalte.conf中
server {
    listen       80;
    listen  [::]:80;
    server_name  192.168.101.10; 本机ip
....


```

