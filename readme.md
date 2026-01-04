**📱 iPhone SMS Webhook Forwarder**

一个轻量级、实时的 HTTP 请求接收与展示工具。主要用于配合 iOS 快捷指令（Shortcuts），将 iPhone 接收到的短信实时转发到你的私有网页看板上。

基于 Python Flask 和 Socket.IO 构建，支持实时更新，无需刷新页面。

✨ 核心功能
⚡️ 实时推送：利用 WebSocket 技术，短信到达服务器后，网页端毫秒级显示，无需手动刷新。

🛡️ 隐私频道：每个用户/设备分配独立的 UUID 频道 (/c/<uuid>)，数据互不干扰。

💾 持久化存储：使用 SQLite 数据库自动保存所有请求记录，防止数据丢失。

🔍 详细信息：记录请求的时间、来源 IP、HTTP 头信息及完整内容。

🚦 安全限流：内置 API 速率限制，防止恶意请求攻击。

🛠️ 安装与运行
1. 环境准备
确保服务器已安装 Python 3.8+。

2. 下载代码
Bash

git clone https://github.com/fanxiaolongx-max/sms.git
cd sms
3. 安装依赖
建议使用虚拟环境（Virtualenv）：

Bash

# 创建虚拟环境
python3 -m venv venv
source venv/bin/activate

# 安装依赖包
pip install flask flask-socketio eventlet flask-limiter
4. 运行服务
可以直接运行 Python 脚本启动服务（默认监听 5000 端口）：

Bash

python app.py
启动成功后，访问 http://127.0.0.1:5000 即可看到首页。

🚀 Nginx 部署配置 (HTTP 80 端口)
由于你选择了不使用 HTTPS，直接监听 80 端口，请使用以下精简配置。

⚠️ 注意：虽然我们要精简配置，但为了让 Flask 应用获取到真实的客户端 IP（用于日志和限流），必须保留 proxy_set_header 这几行，否则所有请求的来源 IP 都会变成 127.0.0.1。

编辑 Nginx 配置文件（例如 /etc/nginx/sites-available/sms）：

Nginx

server {
    # 1. 监听 80 端口 (HTTP)
    listen 80;
    
    # 2. 填写你的服务器 IP 或域名
    server_name 113.44.149.111; 

    location / {
        # 3. 转发到本地 Flask 应用端口
        proxy_pass http://127.0.0.1:5000;

        # 4. 关键配置：传递真实 IP 和 WebSocket 协议支持
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # WebSocket 支持 (Socket.IO 需要)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
修改完成后，重启 Nginx：

Bash

sudo nginx -t  # 检查配置是否正确
sudo systemctl restart nginx
现在，你可以直接访问 http://113.44.149.111/ 打开首页。

📱 iOS 快捷指令设置
在 iPhone 的“快捷指令”App 中创建一个“自动化”：

触发条件：当收到短信时（包含特定关键词或来自特定发件人）。

执行操作：获取 URL 内容（POST 请求）。

URL: http://113.44.149.111/c/<你的频道UUID>

(在网页首页点击 "Start New Channel" 获取你的专属 URL)

方法: POST

请求体: JSON

字段:

sender: 选“发件人”

text: 选“短信内容”

time: 选“当前日期”

📂 项目结构
app.py: 核心应用程序代码，包含路由、SocketIO 逻辑和数据库操作。

requests.db: SQLite 数据库文件（自动生成），存储所有历史短信。

templates/: (如果存在) 存放 HTML 模板文件。

❓ 常见问题
Q: 为什么首页打不开？ A: 请检查是否误用了 https://。当前的配置仅支持 http://。请确保浏览器地址栏是 http://113.44.149.111/。

Q: Socket.IO 连接失败？ A: 确保 Nginx 配置中包含了 Upgrade 和 Connection "upgrade" 这两行头信息设置，这是 WebSocket 协议必须的。
