
# urls.py的配置一定要写成
````
from apps.message.views import getform
````

# settings.py,也要写上apps+**
````
INSTALLED_APPS = [
apps.message.
````
