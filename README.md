# Pandoc Server for TOS

Pandoc Server converts documents through the HTTP API included in Pandoc. Install the package for your NAS architecture on TOS 7 with Docker Engine.

From the NAS, send Markdown to the conversion API. The returned JSON includes the HTML in the `output` field.

```sh
curl -fsS http://127.0.0.1:19238/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  --data-binary '{"from":"markdown","to":"html","text":"## Example\n\n[Jump to example](#example)\n"}'
```

The HTTP endpoint binds to NAS loopback. Use an authenticated private proxy for access from other devices. The server converts documents in Pandoc's pure mode and accepts document content and any virtual input files through the request. See the upstream API guide for supported formats and options. The package uses no application data volume.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。从 NAS 本机运行上方命令即可提交 Markdown，返回 JSON 的 `output` 字段包含 HTML。

接口监听 NAS 本机回环端口 19238。其他设备请经带身份验证的私有代理访问。服务器沿用 Pandoc 的纯模式，转换所需的文档内容和虚拟文件随请求提交。支持的格式和选项以官方 API 说明为准。应用无需数据卷。

[Pandoc Server API / 转换 API](https://pandoc.org/pandoc-server.html) · [Upstream release / 上游版本](https://github.com/jgm/pandoc/releases/tag/3.14) · [Upstream license / 上游许可证](https://github.com/jgm/pandoc/blob/3.14/COPYING.md)

[Privacy policy / 隐私政策](PRIVACY.md)
