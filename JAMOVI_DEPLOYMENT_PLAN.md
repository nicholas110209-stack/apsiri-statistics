# jamovi v2.7.16 部署计划

## 一、项目概述

- **目标**: 将 jamovi 开源统计分析软件部署到首页「数据统计分析」按钮
- **源码**: https://github.com/jamovi/jamovi
- **版本**: v2.7.16 (最新稳定版)
- **访问路径**: `/SPSS/` (与现有首页入口一致)

## 二、技术架构

```
用户 → nginx:80/SPSS/ → jamovi:41337 (Docker)
```

- jamovi 默认监听 41337、41338、41339 三个端口（主应用、分析、结果）
- 通过 nginx 反向代理统一入口到 `/SPSS/`
- 需配置 `JAMOVI_HOST_*` 环境变量以支持反向代理

## 三、部署步骤

### 1. 克隆与构建

```bash
cd /home/ubuntu
git clone --depth 1 --branch v2.7.16 https://github.com/jamovi/jamovi.git jamovi-src
cd jamovi-src
git submodule update --init --recursive
docker compose --profile main build
```

### 2. Docker 部署配置

- 创建独立 `docker-compose.yml`，加入 `drawio-network` 与网关互通
- 配置 `JAMOVI_HOST_A/B/C` 为公网可访问地址（支持反向代理）
- 挂载 `$HOME/Documents` 用于数据持久化（可选）

### 3. Nginx 反向代理

- 将 `/SPSS/` 从静态页改为代理到 `jamovi:41337`
- 支持 WebSocket（jamovi 可能使用）
- 传递 `X-Forwarded-*` 头

### 4. 首页入口

- 首页「数据统计分析」已指向 `/SPSS/`，无需修改
- DEMO 示例链接格式 `/SPSS/#open?url=...` 保持不变

## 四、验证清单

- [ ] 访问 `/SPSS/` 可打开 jamovi 界面
- [ ] 电子表格可正常编辑
- [ ] 统计分析功能可用
- [ ] DEMO 示例数据可加载（`#open?url=...`）
- [ ] 无控制台报错

## 五、运维命令

```bash
# 启动
cd /home/ubuntu/jamovi-deploy && sudo docker compose up -d

# 停止
cd /home/ubuntu/jamovi-deploy && sudo docker compose down

# 重载 nginx（修改配置后）
sudo docker exec drawio-web nginx -s reload

# 查看 jamovi 日志
sudo docker logs jamovi
```

## 六、回滚方案

若部署失败，恢复 nginx 中 `/SPSS/` 为静态 alias 指向原 `SPSS/index.html`。
