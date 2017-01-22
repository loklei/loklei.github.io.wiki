# mysql_config not found

### ### ### 终端打印如下错误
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

# # # image not found python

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

# # # 问题3：command 'x86_64-linux-gnu-gcc' failed with exit status 1 异常解决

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

## Command 'collectstatic' skipped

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

参考：
1.http://www.w2bc.com/article/155767