在安装和使用 VeryNginx 的过程中可能会遇到一些问题，下面列举了常见的问题及对应的解决方案，供参考。

#### Q: run "python instal.py install all" failed 

1, 因为缺少 gcc 所以无法编译
> yum install gcc 

2, 缺少一些必要的库，如 openssl, PCRE，导致编译不成功 
>yum install pcre pcre-devel 
>yum install openssl openssl-devel 

3, 复制文件失败
>使用 sudo 来运行安装脚本

#### Q: 启动失败

1，nginx.conf 中指定了使用 nginx 用户来执行程序，而系统里缺少 nginx 用户，所以无法运行
> adduser nginx

#### Q: 无法保存配置

1, nginx 进程对 /opt/verynginx/verynginx/configs/ 无写权限
> 执行 chmod -R 777 /opt/verynginx/verynginx/configs

2, nginx 设置的 client body 太小，导致请求体被缓存到文件，导致 lua 代码没有获取到请求体。
> 在nginx.conf中增加一句，client_max_body_size 10m;client_body_buffer_size 64k;
