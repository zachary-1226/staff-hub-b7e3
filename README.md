# 办公员工管理系统 (StaffHub)

这是一个基于 Django 构建的轻量级办公员工管理系统，旨在简化企业内部部门、角色以及员工信息的维护与高效检索。

## 运行环境

- Python 3.8+
- Django 4.0.5

## 快速启动

### 1. 初始化虚拟环境
```bash
python -m venv venv
./venv/Scripts/activate  # Windows 激活
# source venv/bin/activate  # macOS/Linux 激活
```

### 2. 安装项目依赖
```bash
pip install -r req.txt
```

### 3. 应用数据库迁移
```bash
python office_manager.py migrate
```

### 4. 创建管理员账号
```bash
python office_manager.py createsuperuser
```

### 5. 启动本地开发服务
```bash
python office_manager.py runserver
```
启动后，可在浏览器中访问 `http://127.0.0.1:8000` 进行使用。
