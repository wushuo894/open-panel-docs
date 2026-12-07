# 二进制部署

Open Panel 后端使用 Go 编写并内嵌前端静态资源，编译后为单个可执行文件，运行时无需安装 JVM 或 Node.js。

## 直接运行预编译二进制

前往 [GitHub Releases](https://github.com/wushuo894/open-panel/releases) 下载对应系统与架构的二进制文件后直接运行：

```bash
chmod +x open-panel
./open-panel
```

默认监听 `0.0.0.0:57788`，配置文件保存在当前工作目录的 `config/open-panel.json`。

## 从源码编译

环境要求：

- Go 1.26 或更高版本
- Node.js 22+ 与 pnpm

在项目根目录执行：

```bash
make build-all
./bin/open-panel
```

## 自定义配置目录

```bash
OPEN_PANEL_CONFIG_DIR=/path/to/config ./open-panel
```

请确保运行用户对配置目录和上传资源目录具有读写权限。存储卡片填写的路径也必须允许该用户读取。

## 自定义端口

```bash
SERVER_PORT=57788 ./open-panel
```

## 自动更新

非容器、非 Windows 的二进制部署支持在设置页安装更新。Open Panel 会下载 GitHub Release 中对应架构的发行文件、校验 SHA-256，然后自动替换当前程序并重启。执行更新前仍建议备份配置目录。
