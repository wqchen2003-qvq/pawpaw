# PawPaw Grip Website

这是 PawPaw Grip 的静态官网首版，主题色为淡黄色和棕色。

## 本地预览

直接打开 `index.html` 即可预览。

## 部署到可访问网站

推荐使用 Vercel、Netlify 或 Cloudflare Pages。这个项目是纯静态网站，不需要后端。

### Vercel

1. 创建一个 GitHub 仓库并上传本目录。
2. 登录 Vercel，导入该仓库。
3. Framework Preset 选择 `Other`。
4. Build Command 留空。
5. Output Directory 留空或填 `.`。
6. 部署完成后，在 Vercel 的 Domains 页面绑定你的域名。
7. 绑定正式域名后，把 `index.html`、`robots.txt`、`sitemap.xml` 里的 `yourbrand.com` 替换成真实域名。

### 域名

`yourbrand.com` 只是示例域名，真正上线需要购买你自己的域名，比如：

- `pawpawgrip.com`
- `pawpaw.pet`
- `trypawpaw.com`

购买域名后，在托管平台添加域名，并按平台提示设置 DNS 记录即可。

## 需要替换的内容

- `hello@yourbrand.com` 改成你的真实邮箱
- 表单目前使用 `mailto:`，正式上线建议改成 Formspree、Tally、Typeform、飞书表单或自建接口
- 当前首屏图片为 `assets/pawpaw-grip-product.png`
- 后续可以继续替换为真实量产样品照片、视频或 3D 渲染图
