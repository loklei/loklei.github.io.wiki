### 终端
````
mkvirtualenv mxonline    //创建新虚拟环境
pip install django==1.9  //1.9是版本
pip install mysql-python  //安装mysql 驱动
pip install pillow  //安装image 的相关插件
````

### pycharm > tools >run manage.py task

### 创建app
````
startapp appneme
````
### 
在setting 里注册 app
````
INSTALLED_APPS = [ 下面注册
````
### pycharm > tools >run manage.py task
````
### 创建数据库
makemigrations //创建数据库
migrate //创建表
````