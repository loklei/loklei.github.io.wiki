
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

# 其他解决方法
 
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

