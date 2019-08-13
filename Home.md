Welcome to the ordin-blog wiki!


## ordin-blog

#### 使用

- 请自建mysql数据库，初始化sql请参考 `resources/db/init.sql和schema.sql`
- 修改`application.yml`文件中相关的配置信息，线上和线下请分别修改
- 请注意站点配置，配置错误可能导致页面访问失败 线下demo: `http://localhost:8088` ps:这个后面可以优化为使用相对路径
- Application.class 启动

#### 部署
- 根目录执行`mvn clean package `mvn clean package -Dmaven.test.skip=true`
- 将`target/blog`上传至服务器
- 初始化服务器mysql ps: 线下的db支持导出功能
- 启动命令 `nohup java -Dloader.path=/home/admin/blog/lib -Xmx512m -jar /home/admin/blog/bin/ordin-blog.jar --spring.profiles.active=prod > /dev/null 2>&1 &`   ps：路径请适当修改