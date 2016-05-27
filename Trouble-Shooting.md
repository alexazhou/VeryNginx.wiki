在安装和使用 VeryNginx 的过程中可能会遇到一些问题，下面列举了常见的问题及对应的解决方案，供参考。

#### Q: 无法保存配置

1, nginx 进程对 /opt/verynginx/verynginx/configs/ 无写权限
> 执行 chmod -R 777 /opt/verynginx/verynginx/configs

2, nginx 设置的 client body 太小，导致请求体被缓存到文件，导致 lua 代码没有获取到请求体。
> 在nginx.conf中增加一句，client_max_body_size 10m;client_body_buffer_size 64k;

