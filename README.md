# IOS-CYTQ

> 仅个人使用，他人不得使用。

Apple 天气 WeatherKit WK3 增强模块的自用镜像：空气质量、雨雪分钟预报、昨日对比和原生预警详情；当前、逐日和逐小时天气继续使用 Apple 原始数据。

## 来源与署名

- 上游：[patrickyanxxxxx/WeatherKit-WK3](https://github.com/patrickyanxxxxx/WeatherKit-WK3)（iRingo WeatherKit 的 Fork，上游正式版为 NSRingo/WeatherKit）
- 当前版本：v3.3.8（上游 Release 发行附件）
- 许可：Apache License 2.0，见 [LICENSE](LICENSE)；保留上游作者与 homepage 署名
- 本仓库只做镜像托管：模块文件与脚本与上游同版本，仅把脚本链接由上游 Release 改指本仓库，功能未改动

## 订阅链接

| 客户端 | 链接 |
| --- | --- |
| Loon | https://raw.githubusercontent.com/kaifangshijie/IOS-CYTQ/main/iRingo.WeatherKit.WK3.lpx |
| Egern | https://raw.githubusercontent.com/kaifangshijie/IOS-CYTQ/main/iRingo.WeatherKit.WK3.yaml |
| Surge | https://raw.githubusercontent.com/kaifangshijie/IOS-CYTQ/main/iRingo.WeatherKit.WK3.sgmodule |
| Stash | https://raw.githubusercontent.com/kaifangshijie/IOS-CYTQ/main/iRingo.WeatherKit.WK3.stoverride |
| Quantumult X | https://raw.githubusercontent.com/kaifangshijie/IOS-CYTQ/main/iRingo.WeatherKit.WK3.snippet |

脚本（wk3-*-request/response.bundle.js）与模块同放本仓库根目录，模块自动加载，无需单独导入。Quantumult X 的 WK3 二进制天气不转换（上游限制）；Shadowrocket 无经过验证的本机 WK3 模块。

## 使用要点

- 启用 MITM 并信任证书（处理 weatherkit.apple.com）
- 不要与旧 WeatherKit Rewrite 模块或测试模块重复启用
- 默认：污染物与雨雪分钟来源彩云、预警来源和风、空气指数本地算法（欧盟 EAQI），可在模块参数里改

## 同步方式

上游更新时：下载新版 Release 的 WK3 模块与 wk3-*.bundle.js 脚本，覆盖本仓库同名文件，把模块里脚本链接的
`https://github.com/patrickyanxxxxx/WeatherKit-WK3/releases/download/<版本>/`
替换为 `https://raw.githubusercontent.com/kaifangshijie/IOS-CYTQ/main/`，订阅链接不变，刷新订阅即可。


> 个人留档仓库仅限个人使用，其他人不得使用！！
> Personal archive repository for personal use only. Others must not use it!!
