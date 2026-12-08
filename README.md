# license-site · GitHub Pages 授权页

这是 EL-Cross-Lab Q 版立绘的公开授权页，纯静态 HTML，无外部依赖。

## 一、上线前要改的两个占位符

（已填写为「B 站私信 @Tian_XiaRi」；如需换成商用邮箱，改 `index.html` 里的联系方式即可。）

- 当前填写：商用邮箱 `893183357@qq.com` + B 站私信 `@Tian_XiaRi`；
- 如需修改，直接改 `index.html` 联系方式那一行即可。

## 二、部署到 GitHub Pages（网页版，不用 Git）

1. 登录 GitHub，点右上角 **+ → New repository**。
2. 仓库名建议：`el-cross-lab-license`（英文小写）。
3. 选 **Public**（Pages 免费版需要公开仓库），点 **Create repository**。
4. 在仓库页点 **Add file → Upload files**，把本文件夹里的 `index.html` 拖进去，**Commit changes**。
5. 进入 **Settings → Pages**：
   - Source 选 **Deploy from a branch**
   - Branch 选 **main**，文件夹选 **/ (root)**
   - 点 **Save**
6. 等 1~2 分钟，刷新页面，会显示网址：
   `https://你的用户名.github.io/el-cross-lab-license/`
7. 打开网址确认能正常显示。

## 三、部署到 GitHub Pages（会 Git 的话）

```bash
cd license-site
git init
git add index.html
git commit -m "add license page"
git branch -M main
git remote add origin https://github.com/你的用户名/el-cross-lab-license.git
git push -u origin main
```

然后同上面的 Settings → Pages 设置。

## 四、上线后要挂到哪

- B 站专栏置顶（许可全文）
- 每条开源立绘动态的评论区置顶
- 三平台店铺的「商品详情 / 店铺公告」
- 拜年祭招募动态的评论区

## 五、更新方式

改完 `index.html` 后重新上传覆盖，Commit 即生效，不用重新配置 Pages。

## 六、备注

- 页面是自定义许可，不是 CC 协议；保留了「禁止 AI 训练」条款。
- 如果以后要加「商用价目表」，可以在同目录加 `commercial.html`，从首页链接过去。
