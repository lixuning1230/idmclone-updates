# idmclone 更新源

这个仓库只放 idmclone 的安装包和一份 `version.json`，给客户端「检查更新」用。

- `version.json`：版本号、安装包地址、sha256、更新说明、备用地址
- `idmclone-<版本>-setup.exe`：对应版本的静默安装包

客户端默认先问 `https://idmclone-dl.pages.dev/version.json`，连不上会自动改问本仓库的
`version.json`（多源兜底），两条都不通才报"检查失败"。

下载安装包是自家引擎干的：多连接分段、区块抽样校验、落盘前核对尺寸与 sha256。
`url` 指本仓库的 raw 地址（支持 Range，快），`mirror` 指 Cloudflare Pages（单连接，慢但稳）。

发版别手改：在工程里跑 `pwsh -File publish.ps1`，安装包、sha256、`version.json`、
Pages 部署和这里的提交都是一条命令里做完的。