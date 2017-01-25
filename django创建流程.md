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

### 在创建的app里编写models
每组class之间要相隔2行
````
class Lesson(models.Model):
    course = models.ForeignKey(Course,verbose_name=u"课程")
    name = models.CharField(max_length=100,verbose_name=u"章节名")
    add_time = models.DateTimeField(default=datetime.now, verbose_name=u"添加时间")

    class Meta:
        verbose_name = u"章节"
        verbose_name_plural =verbose_name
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
### 接下来完成以下配置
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
