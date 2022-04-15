本指南假定读者有过一点命令行的使用经验, 但又没有那么丰富. 同时会回避 django 部署的许多步骤. 总之, 这个指南的目的在于, 用尽量少的步骤, 普及向其他人展示本项目开发进度的方法.

具体而言, 我们展示了在 Windows 环境下本地运行此网站的流程, 也就是说, 在完成这个指南之后可以通过 localhost 来访问部署的网站. 更进一步地, 如果需要在服务器上部署, 可以参考其他的 django 部署指南.

### 得到项目文件

```
git clone https://github.com/DepletedPrism/cdvp-django.git
cd cdvp-django
```

### 配置运行环境

我们建议使用虚拟环境, 并在虚拟环境中安装需要的包. 如下的若干行命令创建了一个名叫 `cdvp_env` 的虚拟环境, 然后激活, 并安装本项目所需的包.

```
python -m venv cdvp_env
cdvp_env\Scripts\activate
pip install -r requirements.txt
```

如果 pip 安装的速度太慢, 或者因为网络原因报错, 可以尝试更换 pip 下载源.

接下来所有的操作都是在这个虚拟环境中完成的.

### 补充必要的设置

在项目的根目录下新建一个文件 `settings.ini`, 并在里面写入

```
[settings]
DEBUG=True
SECRET_KEY=
```

注意到这里的 `SECRET_KEY` 并没有给定某个值, 下面我们就来生成 `SECRET_KEY`. 在终端中运行

```
python -c 'from django.core.management.utils import get_random_secret_key; \
            print(get_random_secret_key())'
```

并将得到的一串字符复制到 `SECRET_KEY` 之后. 直接生成的字符串可能不符合 `.ini` 文件常有的约定, 请把字符串中的每个 `%` 替换为 `%%`.

*如果在生成 `SECRET_KEY` 的环节报错了, 请检查运行环境是否配置正确*

### 创建数据库与运行

在运行前在需要创建一个数据库. 如下的命令先新建了一个数据库 (因为是首次执行 migrate), 体现当前目录下的新文件 `db.sqlite3`. 然后开始运行.

```
python manage.py migrate
python manage.py runserver
```

一般情况下, 可以通过访问 [http://localhost:8000/](http://localhost:8000/) 看到 "社区划分可视化平台" 了.