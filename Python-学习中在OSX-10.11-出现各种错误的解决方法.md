```
python 2.7
django 1.9
mysql 5.6
pycharm 2016.3.2
navicat 
```

###1. 安装pip

```
sudo easy_install pip
```

###2. 安装virtualenv


```
sudo pip install virtualenv
```

### 在OSX 10.11中若提示如下类似错误

```
The directory '/Users/yang/Library/Caches/pip/http' or its parent directory is not owned by the current user and the cache has been disabled. Please check the permissions and owner of that directory. If executing pip with sudo, you may want sudo's -H flag.
The directory '/Users/yang/Library/Caches/pip' or its parent directory is not owned by the current user and caching wheels has been disabled. check the permissions and owner of that directory. If executing pip with sudo, you may want sudo's -H flag.
```

执行
```
sudo -H pip install virtualenv
```
###3.安装virtualenvwrapper
```
sudo pip install virtualenvwrapper
```
##在OSX 10.11中若提示如下类似错误

```
Installing collected packages: six
  Found existing installation: six 1.4.1
    DEPRECATION: Uninstalling a distutils installed project (six) has been deprecated and will be removed in a future version. This is due to the fact that uninstalling a distutils project will only partially uninstall the project.
    Uninstalling six-1.4.1:
Exception:
Traceback (most recent call last):
  File "/Library/Python/2.7/site-packages/pip-8.1.2-py2.7.egg/pip/basecommand.py", line 215, in main
    status = self.run(options, args)
  File "/Library/Python/2.7/site-packages/pip-8.1.2-py2.7.egg/pip/commands/install.py", line 317, in run
    prefix=options.prefix_path,
  File "/Library/Python/2.7/site-packages/pip-8.1.2-py2.7.egg/pip/req/req_set.py", line 736, in install
    requirement.uninstall(auto_confirm=True)
  File "/Library/Python/2.7/site-packages/pip-8.1.2-py2.7.egg/pip/req/req_install.py", line 742, in uninstall
    paths_to_remove.remove(auto_confirm)
  File "/Library/Python/2.7/site-packages/pip-8.1.2-py2.7.egg/pip/req/req_uninstall.py", line 115, in remove
    renames(path, new_path)
  File "/Library/Python/2.7/site-packages/pip-8.1.2-py2.7.egg/pip/utils/__init__.py", line 267, in renames
    shutil.move(old, new)
  File "/System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/shutil.py", line 302, in move
    copy2(src, real_dst)
  File "/System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/shutil.py", line 131, in copy2
    copystat(src, dst)
  File "/System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/shutil.py", line 103, in copystat
    os.chflags(dst, st.st_flags)
OSError: [Errno 1] Operation not permitted: '/tmp/pip-vyEme3-uninstall/System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python/six-1.4.1-py2.7.egg-info'
```
###则执行
```
sudo pip install pbr
sudo pip install --no-deps stevedore
sudo pip install --no-deps virtualenvwrapper
```

###4.初始化配置

### 修改.bash_profile
```
1. 启动终端Terminal

2. 进入当前用户的home目录

    输入cd ~

3. 创建.bash_profile

    输入touch .bash_profile

4. 编辑.bash_profile文件

    输入open -e .bash_profile

5. 保存文件，关闭.bash_profile

6. 更新刚配置的环境变量

    输入source .bash_profile
```

### 修改.bash_profile时候填写的内容
```
//下面三个是 virtualenvwrapper 的设置
export WORKON_HOME=$HOME/.virtualenvs
export PROJECT_HOME=$HOME/Devel
source /usr/local/bin/virtualenvwrapper.sh

//下面这两个是 mysql 快捷路径的设置
alias mysql=/usr/local/mysql/bin/mysql
alias mysqladmin=/usr/local/mysql/bin/mysqladmin
```

###5.列出已有环境
```
workon
```

###6.创建环境
```
mkvirtualenv  temp1
mkvirtualenv  temp1
```

###7.切换或进入环境
```
workon temp1
workon temp2
```

###8.退出环境
```
deactivate
```

###9.删除环境
```
rmvirtualenv
```
#mysql 环境的错误

### mysql_config not found

### 终端打印如下错误
````
Collecting mysql-python
  Downloading MySQL-python-1.2.5.zip (108kB)
    100% |████████████████████████████████| 110kB 30kB/s 
    Complete output from command python setup.py egg_info:
    sh: mysql_config: command not found
    Traceback (most recent call last):
      File "<string>", line 20, in <module>
      File "/private/tmp/pip-build-NP8J3v/mysql-python/ setup.py", line 17, in <module>
        metadata, options = get_config()
      File "setup_posix.py", line 43, in get_config
        libs = mysql_config("libs_r")
      File "setup_posix.py", line 25, in mysql_config
        raise EnvironmentError("%s not found" %     (mysql_config.path,))
    EnvironmentError: mysql_config not found

----------------------------------------
Command "python setup.py egg_info" failed with error code 1 in /private/tmp/pip-build-NP8J3v/mysql-python

````

解决方法，执行：

````
ln -s /usr/local/mysql/bin/mysql_config /usr/local/bin/mysql_config
````

原因：

````
原因
找不到mysql_config一般是由于通过lnmp.org或者其他方式安装mysql以后mysql_config是在/usr/local/mysql/bin/里面，这里面的文件不是在任意位置都可以访问的，而指令是
将mysql_config链接到/usr/local/bin目录下
````

###image not found python

出错信息为：
````
Traceback (most recent call last):
  File "manage.py", line 4, in <module>
    from  models import User
  File "/Users/tengfei/PycharmProjects/mysql/models.py", line 1, in <module>
    import  MySQLdb
  File "/Library/Python/2.7/site-packages/MySQLdb/__init__.py", line 19, in <module>
    import _mysql
ImportError: dlopen(/Library/Python/2.7/site-packages/_mysql.so, 2): Library not loaded: libmysqlclient.18.dylib
  Referenced from: /Library/Python/2.7/site-packages/_mysql.so
  Reason: image not found
````

###问题3：command 'x86_64-linux-gnu-gcc' failed with exit status 1 异常解决

执行pip install mysql-python后的出错信息如下：
这是在虚拟环境中见到的
^
compilation terminated.
error: command 'x86_64-linux-gnu-gcc' failed with exit status 1

````
   ----------------------------------------
Command "/home/tengfei/api01/test/TestTo/TODO-orm/venv/bin/python -u -c "import setuptools, tokenize;__file__='/tmp/pip-build-w6mp1W/mysql-python/setup.py';exec(compile(getattr(tokenize, 'open', open)(__file__).read().replace('\r\n', '\n'), __file__, 'exec'))" install --record /tmp/pip-jG7EKf-record/install-record.txt --single-version-externally-managed --compile --install-headers /home/tengfei/api01/test/TestTo/TODO-orm/venv/include/site/python2.7/mysql-python" failed with error code 1 in /tmp/pip-build-w6mp1W/mysql-python/
````

原因是：一些依赖包没有安装，注意这也是很多实用pip执行安装扩展的时候，常见的错误

````
apt-get build-dep python-lxml

sudo pip install lxml --upgrade

pip install mysql-python
````

### Command 'collectstatic' skipped

Error fetching command ‘collectstatic’
运行manage.py任务时出现如下报错，并未发现影响到使用

`
Error fetching command 'collectstatic': You're using the staticfiles app without having set the STATIC_ROOT setting to a filesystem path.
2
Command 'collectstatic' skipped
`

在settings.py中添加
`
STATIC_ROOT = os.path.join(BASE_DIR, 'static')
`


### urls.py的配置一定要写成
````
from apps.message.views import getform
````

### settings.py,也要写上apps+**
是否添加前面的apps,要看上层是否有apps的文件夹，和django版本有关系

````
INSTALLED_APPS = [
apps.message.
````
## 其他解决方法

````
### pychram
python package > apps
将 几个app拖进 apps
对话框的 search for references , open moved files in editor 去掉勾
在 apps 的package上右键选择 mark directory as > sources root

### setting.py

import sys
sys.path.insert(0, os.path.join(BASE_DIR,'apps'))
````


### No module named message.views 
### Command 'collectstatic' skipped 等的错误
### admin无css样式
在settings.py里面的最后一行增加
````
STATIC_URL = '/static/'
STATICFILES_DIRS = [
    os.path.join(BASE_DIR,'static')
]
STATIC_ROOT = os.path.join(BASE_DIR, 'static')  
//这行在 将 app  换到apps 路径下后要注释掉，否则会发生 admin无css样式的问题,注释后，会出现Command 'collectstatic' skipped 等的错误，可以不用理会
````
###参考

[http://www.jianshu.com/p/0921fd4d4bca](http://www.jianshu.com/p/0921fd4d4bca)
[http://www.thinksaas.cn/topics/0/595/595216.html](http://www.thinksaas.cn/topics/0/595/595216.html)
[http://www.w2bc.com/article/155767)