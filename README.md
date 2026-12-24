# 英语通 VocabApp 官方站点

访问地址：https://lm182-code.github.io/

- `index.html`：首页（版本下载 + 更新公告），纯静态，无后端
- `data.js`：全部内容数据，改它就等于改页面

## 怎么发公告

在 GitHub 网页打开 `data.js` → 点铅笔编辑 → 在 `announcements` 数组开头加一条：

```json
{
  "title": "公告标题",
  "version": "v0.1.6",
  "pinned": false,
  "publishedAt": "2026-12-30",
  "body": "第一段\n## 小标题\n- 列表项一\n- 列表项二"
}
```

提交后约 1 分钟首页生效。`pinned: true` 会置顶。

## 怎么发新版本安装包

1. 打开仓库的 Releases → Draft a new release，Tag 填 `v0.1.6`（与版本号一致），发布
2. 把安装包 zip 拖到附件区上传（单个文件最大 2GB），**文件名保持不变**
3. 编辑 `data.js`，在 `releases` 数组里加：

```json
{
  "version": "0.1.6",
  "title": "英语通 便携版（2026-12-30 构建）",
  "channel": "stable",
  "platform": "Windows x64",
  "publishedAt": "2026-12-30",
  "size": 123456789,
  "filename": "VocabApp-portable_20261230.zip",
  "sha256": "填 SHA256",
  "notes": "- 更新点一\n- 更新点二",
  "downloadUrl": "https://github.com/lm182-code/lm182-code.github.io/releases/download/v0.1.6/VocabApp-portable_20261230.zip"
}
```

如果安装包放在网盘，把 `downloadUrl` 换成网盘直链即可。

## 绑定自己的域名（可选）

仓库 Settings → Pages → Custom domain 填 `www.vocabapp.com`，再到域名服务商加一条 CNAME：`www` → `lm182-code.github.io`，勾选 Enforce HTTPS。
