# 房产出租竞拍系统

一个轻量级房产出租拍卖系统，支持：

- 房东、租客、管理员角色
- 固定时段实时竞价
- 招租底价、最低加价幅度的整数倍出价
- 房东审核候选租客并记录保证金状态
- 竞拍结果记录与出价历史查询
- 站内消息 + 邮件提醒
- XLSX 导出

## 运行环境

需要 Python 3.11 或更高版本。

## 安装依赖

```bash
python -m pip install -r requirements.txt
```

## 运行应用

```bash
python src/app.py
```

然后打开浏览器访问 `http://localhost:5000`。

## 目录结构

- `src/app.py`：应用入口
- `src/models.py`：SQLAlchemy 数据模型
- `src/database.py`：SQLite 连接与会话管理
- `src/utils.py`：密码哈希、邮箱和 XLSX 导出工具
- `src/templates/`：页面模板
- `src/static/`：静态资源
- `docs/superpowers/specs/`：设计和实现计划文档

## 说明

- 邮件发送默认为控制台输出；可通过 `SMTP_HOST`、`SMTP_PORT`、`SMTP_USER`、`SMTP_PASSWORD` 设置真实 SMTP。
- 默认管理员账号在数据库中不存在时会自动创建：`admin / admin123`。也可通过环境变量 `ADMIN_USERNAME` 和 `ADMIN_PASSWORD` 指定自定义管理员账号。
- 数据库文件位于 `src/rental_auction.db`。
- 当前仅支持 `XLSX` 导出。
