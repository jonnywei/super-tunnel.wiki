# 开放主机端口
开放 80 和 443 两个端口, 当然 ssh 使用的 22 端口也必须开放 (默认是开放的).
# 安装Caddy
方式一按照官网安装[安装地址](https://caddyserver.com/docs/install)
方式二：直接下载一个文件即可[地址](https://github.com/caddyserver/caddy/releases)
# 配置
在caddy目录新建Caddyfile文件，内容如下

www.你的域名
{

    root * ./fakesite/
    file_server
    reverse_proxy /xxxxx 127.0.0.1:9999

}

# 启动
`./caddy start`


