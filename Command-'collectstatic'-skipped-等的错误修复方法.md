### 在settings.py里面的最后一行增加

````
STATIC_URL = '/static/'
STATICFILES_DIRS = [
    os.path.join(BASE_DIR,'static')
]
STATIC_ROOT = os.path.join(BASE_DIR, 'static')  
//这行在 将 app  换到apps 路径下后要注释掉，否则会发生 admin无css样式的问题
````