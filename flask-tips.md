# Flask Tips

## Build docker image for flask app

```

FROM python:slim

COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt
RUN pip install gunicorn pymysql cryptography

COPY app app
COPY migrations migrations
COPY app.py config.py startup.sh ./
RUN chmod a+x startup.sh

ENV FLASK_APP app.py
RUN flask translate compile

EXPOSE 5000
ENTRYPOINT ["./startup.sh"]
```

## How to use db migrate

Flask-Migrate 是一个数据库迁移工具，它基于 Alembic 并集成到 Flask 应用中，使得数据库模式的版本控制和迁移变得更加简单。以下是 Flask-Migrate 的基本使用方法：

### 安装 Flask-Migrate
首先，你需要在你的虚拟环境中安装 Flask-Migrate。可以使用 pip 进行安装：
```bash
pip install flask-migrate
```

### 初始化 Flask-Migrate
在你的 Flask 应用中，你需要初始化 Flask-Migrate。这通常是在你的应用设置之后，数据库实例创建之后完成的：
```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from flask_migrate import Migrate

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'your-database-uri'
db = SQLAlchemy(app)
migrate = Migrate(app, db)
```

### 创建迁移仓库
在开始迁移之前，你需要创建一个迁移仓库。这个仓库将存储所有的迁移脚本。使用以下命令创建迁移仓库：
```bash
flask db init
```
这个命令会在你的项目目录下创建一个 `migrations` 文件夹，用于存放迁移脚本。

### 生成迁移脚本
当你对模型进行更改后，比如添加或删除一个字段，你需要生成一个迁移脚本。这个脚本将包含从当前数据库模式到新模式所需的操作。使用以下命令生成迁移脚本：
```bash
flask db migrate -m "Your migration message"
```
这里的 `-m` 参数用于添加一个描述性的迁移信息。

### 应用迁移到数据库
生成迁移脚本后，你需要将其应用到数据库中。这将更新数据库模式以匹配你的模型定义，而不会丢失现有数据。使用以下命令应用迁移：
```bash
flask db upgrade
```

### 回滚迁移
如果需要撤销最近的数据库迁移，可以使用以下命令：
```bash
flask db downgrade
```
这将执行最近的迁移脚本的 `downgrade` 函数，将数据库回滚到之前的状态。

### 查看迁移历史
你可以通过以下命令查看已经应用到数据库的所有迁移：
```bash
flask db history
```

### 环境变量配置
在某些情况下，你可能需要在不同的环境（如开发、测试、生产）中运行迁移。你可以通过设置环境变量 `FLASK_APP` 来指定 Flask 应用的入口文件：
```bash
export FLASK_APP=your_app_file.py
```
在 Windows 系统中使用 `set` 命令：
```bash
set FLASK_APP=your_app_file.py
```

请注意，上述步骤是基于你已经有一个 Flask 应用并且已经配置了数据库 URI 的情况。在实际操作中，你可能需要根据你的具体需求和环境进行适当的调整。

## mini application skeleton

```
README.txt
requirements.txt
app.py
.env
module/static/css/*.css
module/static/js/*.js
module/static/image/*.js
module/templates/*.html
module/__init__.py
module/config.py
module/views.py
module/models.py
module/forms.py
module/errors.py
```

## how to resolve db migration failure?

* delete from alembic_version where version_num = 'xxx'
  for example

```
   sqlite> select * from alembic_version;
   1f6698ae2298
   sqlite> delete from alembic_version where version_num='1f6698ae2298';
   sqlite>.quit
```

then

```
   flask db stamp head
   flask db migrate
   flask db upgrade
```

The error “Can’t locate revision identified by xxxx” occurs in Flask-Migrate (and Alembic) when there’s an inconsistency or missing migration file in your database migration history. Here are some steps to resolve this issue:

1. Understand the Cause

  * The revision ID (xxxx) referenced in the database or another migration file does not exist in your migrations folder.
  * Possible causes include:
  * Deleting or renaming migration files.
  * Corruption or loss of the migrations/ folder.
  * Mismatched state between your database and migrations.

2. Common Fixes

Step 1: Check Current State

  * Run the command to check the current state of your database:

flask db current

This shows the migration currently applied in the database. Compare it with the migrations/versions/ folder to locate discrepancies.

Step 2: Recreate Missing Revision (if applicable)

  * If the revision file was accidentally deleted, manually recreate it with the same revision ID:
  * Identify the parent revision of the missing file (check your migrations/versions and migrations/script.py.mako).
  * Create a dummy migration with the same revision ID:

flask db revision --rev-id xxxx


  * Ensure it reflects any changes required or leave it as a no-op.

Step 3: Align the Database with the Migrations

  * If the migration file cannot be recreated, you may need to stamp the database to align it with the current migrations state:

flask db stamp head

This tells Alembic that the database is at the latest revision, ignoring discrepancies. Use cautiously, as it might lead to inconsistencies if the migrations haven’t been applied.

Step 4: Reapply Migrations

  * After stamping, regenerate and apply migrations:

flask db migrate
flask db upgrade



Step 5: Check for Dependencies

  * Open any migration scripts referencing xxxx and verify their down_revision. Ensure they correctly link to an existing revision.

3. Prevent Future Issues

  * Avoid manual changes to the migrations/ folder.
  * Always commit migration files to version control.
  * Use consistent migration commands: flask db migrate, flask db upgrade, and so on.

If the issue persists, provide more details about your migration structure or context, and I’ll help debug further! 😊