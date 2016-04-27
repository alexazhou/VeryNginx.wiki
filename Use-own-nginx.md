如果想使用自己编译的 Nginx，请参考以下说明

VeryNginx 基于 OpenResty 开发，运行 VeryNginx 需要有 OpenResty 环境。

如果要安装 VeryNginx 和配套的 OpenResty，可以执行以下命令：

```python install.py install ```

运行完成后，将会分别安装在以下目录:

* verynginx **/opt/verynginx/verynginx** 
* openresty **/opt/verynginx/openresty**

如果想仅安装 VeryNginx (不含 OpenResty)，可以执行以下命令：

```python install.py install verynginx``` 

如果仅安装 VeryNginx，openresty目录将不会生成

