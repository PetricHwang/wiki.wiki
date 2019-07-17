- 备份
```bash
mongodump -h 127.0.0.1:27017 -d dbname -u dbuser -p dbpassword -o /home/abc
```

- 恢复
```bash
.\mongorestore.exe -h 127.0.0.1:27017 -d dbname -u dbuser -p dbpassword --dir C:\Users\jiapeng\Desktop\binarymember-backend
```