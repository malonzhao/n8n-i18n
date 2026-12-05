# n8n i18n

[English](../README.md) | **简体中文** | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [العربية](README.ar.md) | [Français](README.fr.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [日本語](README.ja.md) | [Tiếng Việt](README.vi.md) | [한국어](README.ko.md) | [ไทย](README.th.md)

[n8n](https://github.com/n8n-io/n8n) 的容器镜像，编辑器界面额外支持 12 种语言。每个镜像都由 n8n 官方稳定版的源码构建，因此运行方式与同版本的官方镜像完全一致。

> [!NOTE]
> 这是一个非官方的社区项目，与 n8n GmbH 没有任何关联，也未获其认可。所有界面译文均由大语言模型机器翻译生成，未经母语者审校，部分措辞可能不准确。本自述文件的译文同样由机器生成，如与英文版不一致，以英文版为准。

## 支持的语言

| 语言 | 代码 |
| --- | --- |
| 简体中文 | `zh-CN` |
| 繁體中文 | `zh-TW` |
| Español | `es` |
| العربية | `ar` |
| Français | `fr` |
| Português | `pt` |
| Русский | `ru` |
| Deutsch | `de` |
| 日本語 | `ja` |
| Tiếng Việt | `vi` |
| 한국어 | `ko` |
| ไทย | `th` |

> [!NOTE]
> 语言按 [Ethnologue](https://www.ethnologue.com/) 统计的全球总使用人数（母语加第二语言）从多到少排列，页面顶部的语言链接也按此顺序。

英文（`en`）内置于 n8n，仍是默认语言。

## 使用镜像

通过 `N8N_DEFAULT_LOCALE` 指定语言代码来启动 n8n：

```bash
docker volume create n8n_data

docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e N8N_DEFAULT_LOCALE=zh-CN \
  -v n8n_data:/home/node/.n8n \
  ghcr.io/malonzhao/n8n-i18n:latest
```

然后打开 <http://localhost:5678>。使用 Docker Compose 时，设置相同的镜像和变量：

```yaml
services:
  n8n:
    image: ghcr.io/malonzhao/n8n-i18n:latest
    environment:
      - N8N_DEFAULT_LOCALE=zh-CN
```

- 未设置 `N8N_DEFAULT_LOCALE`，或设置的代码不在上表中时，编辑器界面为英文。
- 端口、运行用户、入口与数据目录都与官方镜像相同。要切换已有部署，把官方镜像名换成 `ghcr.io/malonzhao/n8n-i18n`，其他配置保持不变。并非每个上游版本都会在此发布，请选用 [Releases](https://github.com/malonzhao/n8n-i18n/releases) 页面列出的版本标签。
- 译文覆盖编辑器界面。来自节点定义的文本，例如节点与参数的说明，仍为英文。

## 镜像标签

| 标签 | 含义 |
| --- | --- |
| `X.Y.Z` | n8n 的 `n8n@X.Y.Z` 版本。标签是去掉 `n8n@` 前缀后的上游版本号。 |
| `latest` | 本仓库已发布的最新上游稳定版。 |

- 每个标签都提供 `linux/amd64` 与 `linux/arm64` 镜像。
- 只发布上游稳定版。预发布版本与旧版本线不会自动构建。
- [Releases](https://github.com/malonzhao/n8n-i18n/releases) 页面列出了已发布的版本。生产环境请固定版本标签，让升级只在你选择时发生。

## 实现原理

一条 GitHub Actions 流水线每 6 小时运行一次，依次经过四个阶段：

1. **同步**：读取 n8n 的最新稳定版，把本仓库的 `n8n` 子模块移到该 release tag 的提交。子模块是后续各阶段的版本基准。
2. **翻译**：提取该版本的英文界面文案，只把新增或改动的文案翻译成各语言。上游删除的文案也会从译文中移除。结果提交到 `locales/`。
3. **发布**：创建与上游同名的 tag（例如 `n8n@X.Y.Z`）和一个 GitHub Release。
4. **构建**：检出该版本的上游源码并应用 i18n overlay。overlay 向编辑器加入一个小型启动脚本和一个语言加载模块，并把译文作为静态文件随附。随后完整编译 n8n，并用上游的 Docker 构建流程打包出两种架构的镜像。

最新版本已发布时，流水线在第一阶段后即结束。运行时，编辑器从服务端设置中读取默认语言，并在启动前加载对应的译文。

仓库结构：

- `config.json`：语言、各语言的术语表与翻译设置。
- `scripts/`：生成翻译源、翻译、合并结果与应用 overlay 的脚本。
- `overlay/`：overlay 向编辑器加入的文件。
- `locales/` 与 `state/`：各语言的译文与翻译状态。
- `n8n/`：以子模块形式引入的上游 n8n 仓库。
- `.github/workflows/`：流水线及其各阶段，每个阶段也可以单独手动运行。

## 许可

n8n 由 n8n GmbH 开发。其源码以及由其构建的镜像均受上游许可约束：[Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) 与 [n8n Enterprise License](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md)。请按与官方 n8n 镜像相同的条款使用这些镜像。"n8n" 是 n8n GmbH 的商标，本项目仅用该名称指代上游软件。
