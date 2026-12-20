# 智旅云图 · Netlify 部署（前端 + API）

一个站点同时提供智旅云图前端静态页和 Fastify API：

- `public/`：Vite 构建后的前端，`VITE_API_BASE_URL=/api/v1`（同源）
- `netlify/functions/api.mjs`：Fastify 通过 `app.inject` 接成的 Netlify Functions v2，路由 `/api/*`
- `netlify.toml`：构建/发布目录、函数目录、Node 24；函数使用 esbuild 打包并显式外置/包含 `libsql` 的原生依赖
- 后端使用远程 Turso 数据库；用户状态、攻略、AI 对话配置都在环境变量中

## 在 Netlify 部署

1. 用 GitHub 登录 https://app.netlify.com/ ，选择 **Add new site → Import an existing project → GitHub**，选择仓库 `ly-637/zhilvyuntu-netlify`。
2. 构建配置会自动读取 `netlify.toml`：Build command `npm run build`，Publish directory `public`，Functions directory `netlify/functions`，Node 24。
3. 在 **Site configuration → Environment variables** 中添加：

| Key | Value |
|---|---|
| `TURSO_DATABASE_URL` | `libsql://zlyt-ly-637.aws-ap-northeast-1.turso.io` |
| `TURSO_AUTH_TOKEN` | Turso 数据库 `zlyt` 生成的 Auth Token（不要填 Database URL） |
| `ALIYUN_MAAS_BASE_URL` | `https://api.deepseek.com` |
| `ALIYUN_MAAS_API_KEY` | DeepSeek 开放平台的 API Key |
| `ALIYUN_MAAS_MODEL` | `deepseek-flash` |
| `ADMIN_EMAIL` | （可选）指定内容管理后台管理员的登录邮箱；首个真实账号默认成为管理员 |
| `CONTENT_CACHE_MS` | （可选）内容读取缓存毫秒数，默认 `15000`；后台修改后自动失效 |
| `S3_ENDPOINT` | （可选）S3 兼容对象存储地址；配置后图片上传走对象存储，否则保存到数据库 |
| `S3_BUCKET` | （可选）对象存储 Bucket |
| `S3_ACCESS_KEY_ID` / `S3_SECRET_ACCESS_KEY` | （可选）对象存储访问密钥 |
| `S3_REGION` | （可选）对象存储区域，默认 `auto` |
| `S3_PUBLIC_BASE_URL` | （可选）CDN/公开访问域名；配置后上传返回该前缀地址 |

4. 点击 **Deploy site**。部署完成后：
- 网站：`https://<your-site>.netlify.app/`
- API 健康检查：`https://<your-site>.netlify.app/api/v1/health`
- API 基础地址：`https://<your-site>.netlify.app/api/v1`

## 本地验证

项目仓库中的部署包已构建好，不需要在 Netlify 再运行 Vite 构建。开发机重新构建方式：

```powershell
# 在 zhilvyuntu/server
npm.cmd run build:netlify
# 在 zhilvyuntu/web（这里使用同源相对 API 重建）
$env:VITE_API_BASE_URL = '/api/v1'
npm.cmd run build
```

然后把 `zhilvyuntu/web/dist/index.html`、`dist/assets` 中当前哈希的 JS/CSS 与 `dist/img/` 复制到 `public/`，函数包复制到 `netlify/functions/`。

注意：不要提交 `.env` 或任何 API Key / Turso Token；环境变量只在 Netlify UI 中配置。

## 内容管理与图片上传

- 登录后进入「我的 → 内容管理」（仅管理员显示），可维护城市、城市内容、攻略、景点页、兜底路径、搜索索引与热搜词。
- 内容修改立即写 Turso 并失效服务端内容缓存；前端刷新或重新登录即可看到新内容。
- 图片可在后台直接上传；未配置 S3 兼容对象存储时保存在数据库并由 `/api/v1/images/:id` 提供访问。
