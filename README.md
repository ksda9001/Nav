# 驼铃电商导航

**中文** · [English](README.en.md)

<p align="center"><img src="static/images/TLS-logo.png" alt="驼铃电商导航" width="180" /></p>

基于 [Hugo](https://gohugo.io/) 的电商工具静态导航网站，将商家软件、电商辅助、直播辅助等资源按类别整理，减少重复寻找工具的时间。

![主界面预览](static/images/tlsnav.png)

## 功能

- 通过 YAML 管理分组和资源链接；
- 本地搜索及拼音匹配功能（可配置是否启用）；
- 支持亮色/暗色界面与响应式布局；
- 静态生成，适合静态站点托管。

## 本地预览

项目原文档建议 Hugo 0.128.0+，`package.json` 使用 `hugo-bin ^0.128.0`，并声明 Node.js ≥ 16（仅使用 npm 工具时需要）。安装 Hugo 后：

```bash
git clone https://github.com/ksda9001/Nav.git
cd Nav
hugo server -D
```

打开 `http://localhost:1313` 预览。Hugo 可通过 macOS Homebrew、Windows Chocolatey 或 Linux 发行版的软件包管理器安装。正式构建使用 `hugo --gc --minify`，输出到 `public/`。也可使用清单定义的 `npm run serve` 与 `npm run build`。

## 内容和配置

- 在 [data/webstack.yml](data/webstack.yml) 中编辑导航分类、名称和链接。
- 在 [hugo.toml](hugo.toml) 中修改站点标题、基础 URL 和显示选项。当前仓库配置值如下：

| 配置项 | 用途 | 当前值 |
| --- | --- | --- |
| `title` | 网站标题 | 驼铃电商导航 |
| `params.search.enable` | 搜索开关 | `false` |
| `params.darkmode.enable` | 暗色模式配置 | `false` |
| `params.pinyin.enable` | 拼音匹配 | `true` |
| `params.edit.enable` | 在线编辑按钮 | `false` |
| `params.github.enable` | GitHub 按钮 | `false` |

相关实现见 `static/js/local-search.js`、`static/js/nav.js` 及 `layouts/`。修改配置后请本地预览实际功能。

## 项目结构

| 路径 | 作用 |
| --- | --- |
| `archetypes/default.md` | Hugo 内容模板 |
| `content/` | 关于及辅助内容页 |
| `data/webstack.yml` | 分类导航数据 |
| `layouts/index.html` | 首页模板 |
| `layouts/_default/`、`layouts/nav/` | 内容页和导航模板 |
| `layouts/search.html`、`layouts/404.html` | 搜索与错误页 |
| `static/css/`、`static/js/` | Bootstrap、Font Awesome、搜索、拼音、导航和其他资源 |
| `static/webfonts/`、`static/images/` | 字体和图片 |
| `static/_headers`、`static/_redirects` | 静态托管 HTTP 头和重定向配置 |

## Cloudflare Pages（原有部署方案）

登录 [Cloudflare](https://dash.cloudflare.com/) 后可在 Pages 中连接 Git 仓库，并核查部署目标。原文档给出的构建参数为：

| 配置 | 值 |
| --- | --- |
| 构建命令 | `hugo --gc --minify` |
| 输出目录 | `public` |
| `HUGO_VERSION` | `0.128.0` |

实际托管/域名配置须由维护者确认；本次仅更新文档，不启动部署。

## 添加第一张导航卡片

在自己的副本中打开 [data/webstack.yml](data/webstack.yml)，保留原 YAML 数据，追加一个新分类：

```yaml
- taxonomy: 学习资源
  icon: fas fa-book
  links:
  - title: 示例网站
    logo: /images/TLS-logo.png
    url: https://example.com/
    description: 一条用于本地预览的链接
```

若希望启用本地搜索，在 [hugo.toml](hugo.toml) 核对原 `[params.search]` 下的 `enable` 选项（当前为 false），不要创建重复节。可以直接使用 Hugo 或安装清单中的 npm 依赖后运行：

```bash
npm install
npm run serve
```

打开本地 1313 端口，预期新增分类及卡片出现在页面。修改后运行 `npm run build`（或直接 Hugo 构建）生成 `public/`。若分类丢失，检查 YAML 缩进和 taxonomy/links 字段；若图标或样式路径错误，核对 baseURL 与静态资源相对位置。

## 署名与许可证

`package.json` 将原项目来源标为 [TLS-802/TLS-Nav](https://github.com/TLS-802/TLS-Nav)，作者字段为 TLS。原有资源和署名予以保留。

**许可证信息待统一：** 当前 [LICENSE](LICENSE) 文件为 Apache License 2.0 文本，而 `package.json` 和旧 README 标注 MIT。请核实维护者的最终意图后再依据许可证进行分发或复用；本次不修改许可证文件或包清单。

