# 抖音采集工坊 · Docker 离线包

对方电脑**不需要**安装 Python、Chrome 或任何代码环境。  
只需 [Docker Desktop](https://www.docker.com/products/docker-desktop/)。

## 下载

打开右侧 **[Releases](../../releases)**，下载：

**`抖音采集工坊-Docker版.zip`**

## 使用步骤

1. 安装并打开 Docker Desktop（右下角图标就绪）
2. 解压下载的 zip
3. 双击 **`启动.bat`**（首次会加载镜像，约几分钟）
4. 浏览器访问 http://127.0.0.1:8090

更细的说明见压缩包内 `使用说明.txt`。

## 镜像里已包含

- Python 3.11 运行环境
- 全部程序依赖
- Chromium（评论采集）
- Playwright（私信）
- 中文字体与业务程序

## 停止

双击压缩包内的 `停止.bat`。

## 说明

本仓库只托管 **Docker 离线运行包**，不含开发源码。  
数据保存在解压目录的 `data\` 下，可整体备份。
