# AURA 光晕写真 · 人像作品集

单文件静态站。不需要服务器、数据库、域名。

## 上传后怎么上线（GitHub Pages）

1. 在 GitHub 新建一个仓库，可见性选 **Public**（免费账户的 Pages 只对公开仓库开放）
2. 把这个文件夹里的全部内容传到仓库**根目录**：
   - `index.html`
   - `assets/` 整个文件夹
   - `.nojekyll`（隐藏文件，用来跳过 Jekyll 处理）
3. 进仓库 **Settings → Pages**，Source 选 `Deploy from a branch`，Branch 选 `main`，目录选 `/ (root)`，Save
4. 等 1 分钟左右，访问 `https://<你的用户名>.github.io/<仓库名>/`

首屏图不需要改路径，站点内全部是相对路径（`assets/xxx.webp`），放在子目录下也能正常加载。

## 之后要改的地方

- 换作品图：替换 `assets/` 里同名的 webp 文件即可，不用改代码
- 改每组作品的名字、张数、帧序列：编辑 `index.html` 里每张卡片上的 `data-title` / `data-par` / `data-count` / `data-frames`（`data-frames` 里逗号分隔的图片数量必须等于 `data-count`）
- 换成你的微信、电话、邮箱：搜 `AURA_STUDIO`、`1380000000`、`hello@aura.studio`
- 放微信二维码：替换预约区 `.qr-slot` 里的两行文字为 `<img src="assets/qr.webp" alt="微信二维码">`

## 注意

这个目录是 `../AURA写真作品集.html` 的**发布副本**。改站请先改源文件，再重新复制到 `index.html`，避免两份不同步。

`github.io` 的服务器在境外，国内和微信内置浏览器打开可能偏慢，偶尔会打不开。如果主要给国内客户看，建议换国内对象存储的静态托管（腾讯云 COS / 阿里云 OSS），速度差别很明显。
