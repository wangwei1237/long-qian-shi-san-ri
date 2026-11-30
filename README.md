# 龙潜十三日

<img src="cover.png" alt="《龙潜十三日》封面" width="240">

洪熙元年大明宫变与千里夺位风云录。

[在线阅读](https://wangwei1237.github.io/long-qian-shi-san-ri/)

全书 HTML 页面通过 [Vercount](https://github.com/EvanNotFound/vercount) 展示本页阅读量、本站访问量和本站访客数。脚本入口位于 `_vercount.html`，页脚在 `_quarto.yml` 中统一配置。本站统计按主机（域名）汇总，同域名下其他路径可能共享统计，并非本书目录专属数据；访客通过浏览器 Cookie 去重。统计服务未加载时显示“—”，不影响阅读。发布后需在实际站点确认计数，离线预览不代表线上统计。

运行 `quarto render` 构建全书。发布时，在 [Actions → Release novel](https://github.com/wangwei1237/long-qian-shi-san-ri/actions/workflows/release.yml) 点击 **Run workflow**，选择分支，输入新版本号（例如 `v1.0.2`）并运行。工作流会构建该次运行对应的提交，创建版本标签，并将 HTML 压缩包上传到 GitHub Release。发布包上传成功后，工作流向博客主站发送 `repository_dispatch: update`，主站随即拉取最新发布包并重新部署。

