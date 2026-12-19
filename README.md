# iPhoto Trading 网站

纯静态网站（HTML + 图片），不需要构建，不含任何密钥。

```
public/            ← 网站内容，部署的就是这个文件夹
  index.html       ← 5 个页面都在这里（首页、关于、服务、作品、联系）
  images/          ← 所有图片
  robots.txt
  _headers
```

## Cloudflare Pages 设置
- Production branch：`main`
- Framework preset：None
- Build command：留空
- Build output directory：`public`

保存后，每次往 `main` 推送（或在 GitHub 网页上提交修改），Cloudflare 都会自动重新部署，通常 1 分钟内生效。

## 更新网站
- 改文字、联系方式：在 GitHub 打开 `public/index.html`，点铅笔图标编辑，提交（Commit）。
- 换图片：在 `public/images/` 里上传同名文件覆盖，提交。

## 如果 Cloudflare 只提供 Workers 入口
在仓库根目录新增 `wrangler.jsonc`：
```json
{
  "name": "iphototrading",
  "compatibility_date": "2026-12-18",
  "assets": { "directory": "./public" }
}
```
然后在 Workers & Pages 里 "Create → Import a repository" 连接此仓库，Deploy command 保持默认 `npx wrangler deploy`。
