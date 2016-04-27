VeryNginx 基于 OpenResty 开发，运行 VeryNginx 需要有 OpenResty 环境。VeryNginx 附带的 install.py 脚本可以自动安装 OpenResty。当然你也可以使用自己编译的 Nginx（OpenResty）。如果想使用自己编译的 Nginx，请参考以下说明

### 目录结构

安装 VeryNginx 和配套的 OpenResty，可以执行以下命令：

```python install.py install ```

软件将会分别安装在以下目录:

* verynginx **/opt/verynginx/verynginx** 
* openresty **/opt/verynginx/openresty**

如果想仅安装 VeryNginx (不含 OpenResty)，可以执行以下命令：

```python install.py install verynginx``` 

如果仅安装 VeryNginx，openresty目录将不会生成

### 使用自己的 Nginx

1，首先安装 VeryNginx

2，然后将 Git 仓库中的 nginx.conf 拷贝作为自己 Nginx 的配置文件。如果需要的话，可以在其中加入自己的 Nginx 配置。

3，然后启动自己编译的 Nginx 即可。

注意：VeryNginx 使用到了以下模块，自己编译 Nginx 时，需要包含以下模块才能正常使用。
* lua-nginx-module
* http_stub_status_module
* lua-cjson library
* lua-resty-core
