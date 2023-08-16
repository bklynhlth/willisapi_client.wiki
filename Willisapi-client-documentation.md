Welcome to the willisapi_client wiki!

```
import willisapi_client as wc

key, expire_in = wc.login(username='', password="")
message = wc.create_user(key, 'admin_username', 'CompanyName')
dataframe = wc.upload(key, 'metadata csv path')
json = wc.download(key, 'project_name')
```