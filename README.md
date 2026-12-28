# Shadowsocks Gateway Panel

在一台 Linux 主机上管理多个固定出口。每个节点有独立的 Shadowsocks 端口、密码和二维码，可绑定到指定的 SOCKS5 或 HTTP CONNECT 上游。网页面板负责搜索、备注、更新和检查节点。

Manage fixed upstreams and client entries from a self-hosted web panel. Each node keeps its own identity when its upstream changes.

[网关安装与配置](node-gateway/README.md) · [面板部署与登录](node-panel/README.md)

## 案例 · 给现有节点更新上游

![更新节点页面显示上游类型、主机与端口、空白凭据栏和预期出口 IP](docs/images/edit.png)

*由 [nodepanel.py](node-panel/nodepanel.py) 实际渲染的编辑页。示例域名和 IP 仅用于展示表单，未连接代理或提交修改。*

1. 在节点列表中输入 `shop-us-`，按 ID 前缀找到 `shop-us-01`。如果只是想标明用途，改中文备注即可，客户端连接信息保持不变。
2. 更换上游时，打开「更新节点」，核对类型、主机、端口和**预期出口 IP**。原密码不会回显，按供应商信息重新填写。只有上游明确支持 UDP 时才为 SOCKS5 启用该选项。
3. 保存后核对出口状态，并从客户端检查实际连接。上游更新保留原 Shadowsocks 端口和二维码。面板测速反映服务器一侧的连接情况。

上游不可用时，节点不会自动切换到服务器公网 IP。缺少预期出口或被隔离的节点不会分配路由。直连节点需要单独显式配置。

## 从哪里开始

| 组件 | 作用 | 部署前准备 |
| --- | --- | --- |
| [node-gateway](node-gateway/README.md) | 维护节点、路由和二维码 | Linux、Python 3.10+、sing-box 1.13、systemd、qrencode |
| [node-panel](node-panel/README.md) | 在浏览器管理节点和登录会话 | 先配置网关，再设置独立服务账号、受限操作助手和 Nginx HTTPS 入口 |

面板默认监听 `127.0.0.1:17890`。首次密码设置请按面板文档在服务器本地完成。不要在公开 issue、截图或日志中贴出节点配置、订阅链接、二维码和上游凭据。
