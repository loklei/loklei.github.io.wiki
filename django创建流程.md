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
### setting.py 修改 中文
````
LANGUAGE_CODE = 'zh-hans'

TIME_ZONE = 'Asia/Shanghai'

USE_I18N = True

USE_L10N = True

USE_TZ = False
````
### apps > users > models.py 增加，后即可将users注册到admin后台
````
from .models import UserProfile

class UserProfileAdmin(admin.ModelAdmin):
    pass

admin.site.register(UserProfile,UserProfileAdmin)
````
### xadmin workon in your project 
````
pip install xadmin
````
### setting.py 注册 
````
'xadmin',
'crispy_forms' //注意是下划线
````
### 启动
````
makemigrations
migrate
````
### github下载最新xadmin
````
将admin 文件夹替换掉
根目录创建 extra_apps
移动xadmin到该目录下
对话框的 search for references , open moved files in editor 去掉勾
在 extra_apps 的package上右键选择 mark directory as > sources root
````
###修改urls.py
````
import  xadmin
urlpatterns = [
    url(r'^xadmin/', xadmin.site.urls),
]
````

### 卸载pip uninstall xadmin
````
pip uninstall xadmin
````

### 注册 app 进 xadmin
在要住的的目录下，增加adminx.py文件，对照models.py，如下代码
````

import xadmin

from .models import EmailverifyRecord, Banner

# list_display用来控制显示列的顺序和内容，搜索设置,注意time不能搜索，只能用list_filter方法
class EmailVerifyRecordAdmin(object):
     list_display = ['send_type','email','code','send_time']
     search_fields = ['send_type','email','code']
     list_filter = ['send_type','email','code','send_time']

class BannerAdmin(object):
     list_display = ['title', 'image', 'url', 'idnex','add_time']
     search_fields = ['title', 'image', 'url', 'idnex']
     list_filter = ['title', 'image', 'url', 'idnex','add_time']

xadmin.site.register(EmailverifyRecord, EmailVerifyRecordAdmin)
xadmin.site.register(Banner, BannerAdmin)

````
在setting里增加如下代码，并先后 makemigrations xadmin > migrate xadmin
###
````
sys.path.insert(0, os.path.join(BASE_DIR,'extra_apps'))
````




###
````

````