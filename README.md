# 电影行业数据库系统

一个面向课程设计的电影行业数据库项目，包含数据库脚本、CLI 演示程序、Flask Web 界面、外部数据采集与配套文档。

## 功能

- 电影、演员、导演、出品公司、类别基础维护
- 电影与类别、导演、角色、旁白关系维护
- 登录、注册、评分、评论
- 电影详情、演员作品、导演作品、公司出品、类别检索
- Douban、OMDb、TMDb 外部数据采集与导入

## 环境

- Python 3.10+
- MySQL 5.7+

## 安装

```powershell
python -m pip install -r requirements.txt
Copy-Item config.example.ps1 config.ps1
```

编辑 `config.ps1`，填写本机 MySQL 连接信息。

## 初始化

```powershell
python run.py
```

在菜单中选择初始化数据库，或手动执行：

```sql
source sql/01_schema.sql;
source sql/02_seed.sql;
```

## 运行

CLI：

```powershell
python run.py
```

Web：

```powershell
python run_web.py
```

浏览器访问：

```text
http://127.0.0.1:5000
```

## 测试

1. 初始化数据库，确认表结构和示例数据导入成功。
2. 使用 `admin / admin123` 登录 Web，验证管理功能。
3. 注册普通用户，验证评分和评论。
4. 执行 `sql/03_queries.sql`，验证综合查询。
5. 使用数据采集页导入外部电影，验证映射与去重。

## 目录

```text
app/        Python 业务代码
docs/       设计与说明文档
images/     结构图与关系图
reports/    分析报告与使用说明
sql/        建库、种子、查询脚本
tools/      辅助脚本
```

## 说明

- `config.example.ps1` 不包含真实密钥。
- `config.ps1` 请勿提交私密信息。
- 公开仓库建议继续保留 `.gitignore` 中的忽略规则。
