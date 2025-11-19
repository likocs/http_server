# 🚀 C++ HTTP Server

一个用C++从零开始实现的高性能HTTP服务器项目，适合学习网络编程和HTTP协议原理。

> ⚠️ **运行环境**：Linux系统（Ubuntu/CentOS等），支持g++编译器和CMake

## ✨ 项目特色

- 🔧 **纯C++实现**：不依赖第三方库，深入理解底层原理
- 🌐 **完整HTTP协议**：支持GET/POST请求处理
- 📁 **静态文件服务**：支持HTML、CSS等文件访问
- 👤 **用户登录系统**：表单处理 + 本地存储
- 🔄 **页面跳转**：完整的Web应用流程
- 📝 **详细注释**：每行代码都有解释，适合学习

## 🎯 适合人群

- 📚 **计算机网络学习者**：理解HTTP协议细节
- 💻 **C++进阶开发者**：学习网络编程实战
- 🔍 **后端工程师**：了解Web服务器底层实现
- 🎓 **求职面试者**：项目经验 + 源码阅读

## 🚀 快速开始

### 环境要求
- **操作系统**：Linux (Ubuntu 18.04+ / CentOS 7+)
- **编译器**：g++ 4.8+ (支持C++11)
- **构建工具**：CMake 2.8+
- **网络工具**：curl (用于测试)

### 安装依赖
```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y build-essential cmake curl

# CentOS/RHEL
sudo yum install -y gcc-c++ cmake curl
```

### 编译运行
```bash
# 克隆项目（或下载源码）
git clone https://github.com/your-username/your-repo.git
cd your-repo

# 进入HTTP目录
cd http

# 创建构建目录
mkdir -p build
cd build

# 生成Makefile
cmake ..

# 编译
make

# 运行服务器
./thttpd.out

# 浏览器访问
http://localhost:8080
```

### 文件说明
```
http/
├── main.cpp          # 主函数，服务器启动
├── http.cpp          # HTTP协议处理核心
├── http.h           # 头文件定义
├── custom_handle.cpp # 自定义请求处理
├── custom_handle.h  # 自定义处理头文件
├── wwwroot/         # Web根目录
│   ├── index.html   # 首页
│   ├── login.html   # 登录页面
│   ├── 404.html     # 错误页面
│   └── 样式表.css    # 样式文件
└── CMakeLists.txt   # 编译配置
```

## 🌟 功能演示

### 1. 静态文件访问
```
http://localhost:8080/          # 访问首页
http://localhost:8080/login.html # 访问登录页
http://localhost:8080/404.html  # 访问错误页
```

### 2. 用户登录系统
```
# 访问登录页面
http://localhost:8080/login.html

# 输入用户名密码，点击登录
# 登录成功后会保存用户名到本地存储，并跳转到首页
```

### 3. POST请求测试
```bash
# 使用curl测试POST请求
curl -X POST -d "username=admin&password=123456" http://localhost:8080/login
```

### 4. 后台运行
```bash
# 后台运行服务器
nohup ./thttpd.out > server.log 2>&1 &

# 查看运行状态
ps aux | grep thttpd

# 停止服务器
killall thttpd.out
```

## 📖 学习路线

### 阶段1：基础理解 ✅
- [x] HTTP协议基础（请求行、头部、主体）
- [x] TCP/IP网络编程（socket、bind、listen、accept）
- [x] 多线程并发处理
- [x] 静态文件服务

### 阶段2：功能增强 🔄
- [ ] 添加epoll支持，处理万级并发
- [ ] 实现HTTP长连接（Keep-Alive）
- [ ] 添加更多HTTP方法（PUT、DELETE）
- [ ] 支持HTTP分块传输

### 阶段3：性能优化 🚀
- [ ] 实现请求缓存（LRU算法）
- [ ] 添加线程池，优化线程创建开销
- [ ] 支持HTTP压缩（gzip）
- [ ] 实现简单的负载均衡

### 阶段4：高级特性 🔥
- [ ] 支持WebSocket协议
- [ ] 实现HTTPS加密传输
- [ ] 添加简单的CGI支持
- [ ] 实现HTTP/2协议

## 🛠️ 技术栈

- **语言**：C++11
- **网络**：POSIX Socket API
- **并发**：POSIX Threads
- **构建**：CMake
- **平台**：**Linux** (Ubuntu/CentOS/Debian等)

## 🤝 贡献指南

欢迎提交Issue和Pull Request！无论是bug修复、功能增强还是文档改进，都很欢迎。

### 提交规范
- 🐛 `fix:` - 修复bug
- ✨ `feat:` - 新功能
- 📚 `docs:` - 文档更新
- 🔧 `refactor:` - 代码重构
- ⚡ `perf:` - 性能优化

## 📄 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

## 🌟 Star历史

[![Star History Chart](https://api.star-history.com/svg?repos=your-username/your-repo&type=Date)](https://star-history.com/#your-username/your-repo&Date)

---

## 其他说明
本项目还在完善中，后续会不断更新，实现更多功能

**⭐ 如果这个项目对你有帮助，请给个Star！** 
**🔧 有任何问题，欢迎提Issue讨论！**