
# urls.py的配置一定要写成
````
from apps.message.views import getform
````

# settings.py,也要写上apps+**
是否添加前面的apps,要看上层是否有apps的文件夹，和django版本有关系

````
INSTALLED_APPS = [
apps.message.
````
