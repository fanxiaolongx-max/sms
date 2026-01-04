# 📨 iPhone SMS Webhook Forwarder

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-SocketIO-lightgrey?logo=flask)](https://flask-socketio.readthedocs.io/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

一个轻量级、实时的短信转发看板。配合 **iOS 快捷指令 (Shortcuts)** 自动化，将 iPhone 接收到的短信实时推送到你的私有网页上。

## ✨ 核心功能

- **⚡️ 实时推送**：基于 **WebSocket (Socket.IO)**，短信到达服务器毫秒级显示，无需手动刷新网页。
- **🛡️ 隐私频道**：自动生成 UUID 独立频道 (`/c/<uuid>`)，不同用户的消息互不干扰。
- **💾 数据持久化**：内置 SQLite 数据库，服务重启后历史短信不丢失。
- **🚦 安全限流**：集成 `Flask-Limiter`，防止恶意请求攻击。
- **📱 移动端适配**：响应式 UI 设计，完美适配手机与桌面端。

---

## 🛠️ 快速开始 (Quick Start)

### 1. 环境准备
确保服务器已安装 `Python 3.8` 或更高版本。

### 2. 安装与运行
建议使用虚拟环境运行本项目：


# 1. 下载代码
git clone [https://github.com/fanxiaolongx-max/sms.git](https://github.com/fanxiaolongx-max/sms.git)
cd sms

# 2. 创建并激活虚拟环境
python3 -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate   # Windows

# 3. 安装依赖
pip install flask flask-socketio eventlet flask-limiter

# 4. 运行服务
python app.py


启动成功后，访问 http://127.0.0.1:5000 即可看到首页。

## 🚀 生产环境部署 (Nginx)
在公网服务器（如 IP 113.44.149.111）上部署时，推荐使用 Nginx 作为反向代理。

## 关键配置说明 (HTTP 80 端口)
由于项目使用了 WebSocket 和 IP 限流，Nginx 配置必须包含 Upgrade 头和 X-Real-IP 头，否则实时推送和限流功能将失效。

## 编辑 Nginx 配置文件（例如 /etc/nginx/sites-available/sms）：

Nginx

server {
    listen 80;
    server_name 113.44.149.111; # 替换为你的服务器 IP 或域名

    location / {
        # 1. 转发到 Python 应用
        proxy_pass [http://127.0.0.1:5000](http://127.0.0.1:5000);

        # 2. 传递真实 IP (Flask-Limiter 必须)
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # 3. WebSocket 支持 (Socket.IO 必须)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
## 重启 Nginx 生效：
