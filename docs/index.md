---
layout: home

hero:
  name: Open Panel
  text: 自托管服务导航面板
  tagline: 基于 Go 单二进制与 Vue 3 构建，在一个轻盈通透的响应式页面中管理常用网站、家庭服务、主机信息与 Docker 容器。
  image:
    src: /logo.svg
    alt: Open Panel
  actions:
    - theme: brand
      text: 快速开始
      link: /guide/
    - theme: alt
      text: 查看 GitHub
      link: https://github.com/wushuo894/open-panel

features:
  - icon: 🧭
    title: 灵活导航
    details: 自定义内外网地址、分组、图标和打开方式，支持桌面端与移动端长按拖拽排序。
  - icon: 📊
    title: 状态聚合
    details: 展示系统指标、Docker 状态，以及 Emby、ani-rss、qBittorrent、OpenList 的服务摘要。
  - icon: 🖼️
    title: 个性页面
    details: 大封面与列表两种模式，支持浅/深自适应毛玻璃封面、自定义壁纸、遮罩、Banner 与搜索引擎。
  - icon: 🔒
    title: 访问控制
    details: 提供 JWT 登录、匿名只读、单会话、IP 绑定、登录限流和反向代理信任设置。
  - icon: 🐳
    title: Docker 管理
    details: 透明化容器卡片支持实时搜索与排序，管理员可直接启停、重启、查看 Compose 与更新镜像。
  - icon: 🔎
    title: 服务发现
    details: 扫描授权主机上的 Web 服务，识别标题、图标和简介后批量添加到首页。
---

## 从这里开始

推荐使用 Docker Compose 部署。首次打开右上角登录入口，完成管理员用户名和密码初始化后即可编辑页面。

[查看安装步骤 →](/guide/)
