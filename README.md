# 生日快乐 · 妹妹 25 岁（GitHub Pages 部署包）

一个纯静态单页应用：不需要 Node、不需要构建，`index.html` 打开就是完整页面。

## 文件夹内容

| 文件 | 作用 |
| --- | --- |
| `index.html` | 整个小程序（登录页、星空蛋糕、祝福、时光相册、25 件小事、愿望瓶、刮刮乐） |
| `bg.jpg` | 深空星云背景图的本地兜底（CSS 里优先用线上托管地址，加载失败才用这张） |
| `.nojekyll` | 告诉 GitHub Pages 不要用 Jekyll 处理，原样输出文件 |

三个文件必须放在**同一个目录（仓库根目录）**，`index.html` 里用的是相对路径 `bg.jpg`。

---

## 一、上传到 GitHub（浏览器操作，最省事）

1. 打开 <https://github.com> 并登录你的账号（截图里是 `reset886`）。
2. 右上角 `+` → **New repository**。
3. 填写：
   - **Repository name**：`birthday`（想更正式可写 `birthday-site`）
   - 选 **Public**（公开才能免费用 Pages 生成公开链接）
   - 不要勾 "Add a README file"（我们有自带的）
4. 点 **Create repository**。
5. 进入空仓库后，点中间那行 **uploading an existing file**（或右上 `Add file` → `Upload files`）。
6. 把 `index.html`、`bg.jpg`、`.nojekyll` 三个文件一起拖进去。
   - 用文件管理器把三个文件框选后拖进网页即可，浏览器会自动上传。
7. 下方 Commit changes 填一句 `first upload`，点 **Commit changes**。

> 上传完成后的仓库首页应该能看到 `index.html`、`bg.jpg`，并且 `index.html` 那行前面有一个小地球图标（说明被识别为网页）。

### 用命令行上传（如果你本机装了 Git）

```bash
cd birthday-site
git init
git add .
git commit -m "birthday site"
git branch -M main
git remote add origin https://github.com/reset886/birthday.git
git push -u origin main
```

首次 push 会要求登录，用 GitHub 的 Personal Access Token 当密码（Settings → Developer settings → Personal access tokens → 勾 `repo`）。

---

## 二、开启 GitHub Pages，拿到链接

1. 仓库页面顶部 **Settings** → 左侧 **Pages**。
2. **Source** 选 `Deploy from a branch`。
3. **Branch** 选 `main`，目录选 `/ (root)`，点 **Save**。
4. 等 1～3 分钟（第一次部署最慢），刷新 Pages 页面，顶部会出现
   `Your site is live at https://reset886.github.io/birthday/`
5. 打开这个链接就是你的小程序，手机上同样能访问。

**免费域名规则**：`https://<你的用户名>.github.io/<仓库名>/`

- 仓库名叫 `birthday` → `https://reset886.github.io/birthday/`
- 仓库名如果叫 `reset886.github.io` → 直接是 `https://reset886.github.io/`（没有子路径，更像"自己的域名"）

---

## 三、换成自己的域名（可选，需要买域名）

GitHub 只能给你 `github.io` 的二级路径，想要 `happy-xxx.com` 这种得自己买域名再绑定。

### 1. 买域名
阿里云 / 腾讯云 / Namesilo / Cloudflare 都可以，`.com` 一般首年 30～60 元，`.top`/`.cn` 更便宜。

### 2. 在 GitHub 填域名
仓库 **Settings → Pages → Custom domain** 填 `www.happy-xxx.com`（建议带 www），Save。
会自动生成一个 `CNAME` 文件，内容就是这行域名。

### 3. 到域名商加 DNS 解析

| 记录类型 | 主机记录 | 记录值 | 说明 |
| --- | --- | --- | --- |
| CNAME | `www` | `reset886.github.io` | 带 www 的访问 |
| A | `@` | `185.199.108.153` | 根域名指向 GitHub |
| A | `@` | `185.199.109.153` | 同上（四条都加） |
| A | `@` | `185.199.110.153` | |
| A | `@` | `185.199.111.153` | |

> 如果域名商支持 `ALIAS`/`ANAME`，根域名也可以直接 CNAME 到 `reset886.github.io`，更省事。
> 用 Cloudflare 的话记得把代理（橙色云）关掉，改成 DNS only，否则 HTTPS 证书会签发失败。

### 4. 等生效 + 开 HTTPS
DNS 生效通常 10 分钟～24 小时。在 Pages 页面看到 "DNS check successful" 后，勾上 **Enforce HTTPS**，证书几分钟内自动签发。

最终地址：`https://www.happy-xxx.com`，根域名 `https://happy-xxx.com` 也会跳过来。

---

## 四、以后怎么改内容

- 网页版：仓库里点 `index.html` → 右上铅笔图标 → 改完 Commit。
- 本地：改好文件后 `git add . && git commit -m "update" && git push`。
- 每次提交后 Pages 会自动重新部署，等 1～2 分钟，手机端记得强制刷新（下拉刷新或清缓存）。

---

## 五、常见问题

| 现象 | 原因 / 解决 |
| --- | --- |
| 打开是 404 | Pages 没开、分支不是 main、或首页文件名不是 `index.html`（大小写敏感） |
| 页面能开但背景图不显示 | `bg.jpg` 没上传，或文件名写成 `BG.jpg`；GitHub 区分大小写 |
| 改了没生效 | 部署有延迟，等 1～2 分钟；再强制刷新（Ctrl+Shift+R / 手机下拉） |
| 样式全乱 | 文件被放在子文件夹里，`index.html` 必须在仓库根目录 |
| 想不公开 | 把仓库改成 Private；但免费 Pages 对私有仓库有账号套餐限制，公开仓库最稳 |

---

## 六、和现在线上版本的关系

现在这个页面同时跑在豆包托管的地址上，内容完全一致。上传到 GitHub 只是多一个"自己的链接"，两个地址都能打开，数据（刮刮乐记录、照片、愿望）各自存在各自浏览器的本地，互不影响。
