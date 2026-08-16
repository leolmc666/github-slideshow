# 提示词收藏

一个极简的提示词收集本。粘贴提示词、标注出处，以后一键复制拿去用。

打开 `prompts/index.html` 即可使用 —— 单文件、零依赖、不需要构建，
双击本地打开、部署到 Vercel 或 GitHub Pages 都行。见下方「部署」。

## 功能

| 功能 | 说明 |
| --- | --- |
| 新增 / 编辑 / 删除 | 标题、内容、出处、出处链接、标签 |
| 一键复制 | 复制的是提示词原文，不含标题和出处 |
| 搜索 | 空格分词，多词为「与」关系；标题、内容、出处、标签全命中 |
| 标签筛选 | 点顶部标签或卡片上的标签即可筛选，再点一次取消 |
| 长文折叠 | 超过一屏的提示词自动折叠，可展开全文 |
| 导出 / 导入 | JSON 格式，按 `id` 去重，可用于备份和换设备 |
| 深色模式 | 跟随系统 |

## 快捷键

| 键 | 作用 |
| --- | --- |
| `/` | 聚焦搜索框 |
| `n` | 新增提示词 |
| `Esc` | 清空搜索 / 关闭弹窗 |
| `Ctrl` / `Cmd` + `Enter` | 在编辑弹窗内保存 |

## 部署

### Vercel（推荐）

仓库根目录的 `vercel.json` 已经配好，导入后开箱即用，**不需要在网页上改任何设置**：

1. 打开 https://vercel.com/new
2. 选择 **Import Git Repository** → 授权并选中 `github-slideshow`
3. 什么都不用改（框架预设、构建命令、输出目录都会从 `vercel.json` 读取），直接点 **Deploy**

`vercel.json` 做的事：

- `outputDirectory: "prompts"` —— 把 `prompts/` 当作站点根目录，所以提示词页面就在 `/`，
  而不是 `/prompts/`；仓库里的 Jekyll 源文件不会被发布出去
- 跳过安装和构建 —— 这是纯静态页面，没有依赖也不需要编译
- 一组安全响应头：CSP、`X-Content-Type-Options`、`Referrer-Policy`、`X-Frame-Options`

CSP 只允许页面内联的样式和脚本、以及 `data:` 图标，禁止一切外部请求。
页面本身不发任何网络请求，所以这条策略不影响功能（复制、导出、导入都正常）。

想绑自定义域名：Vercel 项目 → Settings → Domains。

之后每次推送到默认分支都会自动重新部署；其他分支和 PR 会拿到独立的预览地址。

### GitHub Pages

Settings → Pages，Source 选 `main` 分支即可，地址是
`https://<用户名>.github.io/github-slideshow/prompts/`（这种方式下 Jekyll 幻灯片仍在站点根目录）。

## 数据存在哪

数据保存在**当前浏览器的 localStorage** 里，不上传任何服务器。因此：

- 换浏览器、换设备、清理浏览器数据都会看不到原来的内容；
- 想长期保存或同步，请定期点「导出 JSON」备份，在新设备上「导入」即可；
- 导出的 JSON 也可以直接提交进仓库当作备份。

## 数据格式

```json
[
  {
    "id": "lz8k2p3a9",
    "title": "中文论文润色",
    "content": "你是一位资深的学术编辑……",
    "source": "某某",
    "url": "https://example.com/article",
    "tags": ["写作", "学术"],
    "createdAt": 1755300000000,
    "updatedAt": 1755300000000
  }
]
```

导入时只有 `content` 是必需的，其余字段缺失会自动补默认值。
