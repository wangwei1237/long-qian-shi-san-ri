# 龙潜十三日

<img src="cover.png" alt="《龙潜十三日》封面" width="240">

洪熙元年大明宫变与千里奔丧风云录。

[在线阅读](https://wangwei1237.github.io/long-qian-shi-san-ri/)

运行 `quarto render` 构建全书。发布时，在 [Actions → Release novel](https://github.com/wangwei1237/long-qian-shi-san-ri/actions/workflows/release.yml) 点击 **Run workflow**，选择分支，输入新版本号（例如 `v1.0.2`）并运行。工作流会构建该次运行对应的提交，创建版本标签，并将 HTML 压缩包上传到 GitHub Release。发布包上传成功后，工作流向博客主站发送 `repository_dispatch: update`，主站随即拉取最新发布包并重新部署。

通知使用本仓库的 Actions Secret `TOKEN`，其 fine-grained PAT 仅需访问 `wangwei1237/wangwei1237.github.io_src` 并具备 Contents 读写权限。通知失败时，可在 Actions 中重新运行失败的任务。
