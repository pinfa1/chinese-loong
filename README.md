# 中國龍 · 鳞虫之长

单文件 HTML 视觉长卷，13 章、14 处龙图、纯内嵌资源（无外部依赖），可直接双击打开，也可发布到任意静态托管。

## 一键发布到 GitHub Pages

1. 在 GitHub → Settings → Developer settings → Personal access tokens 生成一个令牌，勾 `repo` 权限（若用细粒度令牌，需给目标账号的「仓库管理 + 内容读写」权限）。
2. 在本目录执行：

```bash
GH_TOKEN=你的令牌 bash deploy.sh
```

脚本会读取令牌对应的账号、创建 `chinese-loong` 仓库、开启 Pages 并推送，最后打印访问网址 `https://<用户名>.github.io/chinese-loong/`。
可用 `REPO_NAME=其它名字 bash deploy.sh` 改仓库名。

> GitHub 自 2021 年起已停用「邮箱 + 密码」推送代码，必须使用个人访问令牌或 SSH Key。令牌只从环境变量读取，不会写入任何文件。

## 手动发布（不给令牌时）

1. 在 GitHub 新建公开仓库，例如 `chinese-loong`。
2. 把 `index.html`、`.nojekyll` 放进仓库根目录并推送到 `main`。
3. 仓库 Settings → Pages → Source 选 `main / root`，保存后等待 1–3 分钟。
4. 访问 `https://<用户名>.github.io/chinese-loong/`。

## 页面内容

溯源八千年、九似形制、龙生九子、苍龙七宿、司水布雨、五色五方、九五皇权、辰龙生肖、岁节民俗、典籍文脉、成语精魄、龙与 Dragon 之辨、当代龙的传人。

动画：金线描龙逐笔绘成、流光沿脊游走、卷云漂移、火珠呼吸、星尘粒子、鼠标视差、滚动揭示、装裱图版光泽与点击放大、章节点导航与进度丝带。支持移动端与 `prefers-reduced-motion`。
