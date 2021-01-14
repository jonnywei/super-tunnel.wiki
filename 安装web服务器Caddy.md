# 开放主机端口
开放 80 和 443 两个端口, 当然 ssh 使用的 22 端口也必须开放 (默认是开放的).
# 安装Caddy
https://caddyserver.com/docs/install

#配置
在caddy目录新建Caddyfile文件，内容如下
` www.xiaoyiai.xyz
{

    root * ./fakesite/blog.piasy.com
    file_server
    reverse_proxy /tunnel2/go_tunnel 127.0.0.1:9999

}
`
#启动
`./caddy start`


