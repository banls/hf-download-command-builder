# Hugging Face 下载命令生成器

一个纯静态网页：解析 Hugging Face 仓库链接，浏览目录和模型文件，勾选要下载的项目，并生成可复制的 `uvx hf download` 命令。

## 功能

- 读取公开仓库的目录和文件列表，支持目录树和平铺查看
- 多选文件或目录，生成对应下载命令
- 自动把仓库名转换为适合 Windows 的 `--local-dir` 名称（将连字符替换为下划线，并清理 Windows 不支持的字符）
- 生成 Windows CMD 或 PowerShell 命令，支持复制
- 页面在浏览器本地运行，不会向本项目服务器发送仓库链接或令牌

## 使用

打开 [在线页面](https://banls.github.io/hf-download-command-builder/) 使用。如需本地运行，请通过本地 HTTP 或 HTTPS 服务打开 `index.html`，避免 `file://` 环境可能遇到的跨域限制。

粘贴仓库主页链接，勾选文件或目录，确认本地目录名和命令行类型，然后复制命令到终端执行。

> 本页面只解析文件列表并生成命令，不负责下载文件。私有或 gated 仓库仍须先在 Hugging Face 获得访问权限，并在本机为 `hf` CLI 配置有效凭据。页面本身不会收集或保存 Hugging Face Token。

## 许可

MIT，见 [LICENSE](LICENSE)。
