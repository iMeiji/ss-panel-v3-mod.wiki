在sspanel V3魔改版，登陆验证存储方式可以使用 Redis 代替 cookies。过程如下：



### 编译安装最新版 [Redis](https://redis.io/download])

```
wget http://download.redis.io/redis-stable.tar.gz
tar xzf redis-*.tar.gz && cd redis-*
make
cd src && make install
## 下一步 默认一直按回车就可以了
cd .. && cd utils && ./install_server.sh
```



### 配置 Redis

1. 修改密码

   打开 redis 的配置文件  （配置文件的位置默认如下）

   `vim /etc/redis/6379.conf` 

   找到481行，# requirepass foobared

   将前面的井号去掉，并修改 foobared 为你要修改的密码，然后保存退出

2. 访问远程（站库分离才需要）

   打开 redis 的配置文件  （配置文件的位置默认如下）

   `vim /etc/redis/6379.conf` 

   找到70行，bind 127.0.0.1

   修改 IP 地址，然后保存退出



### 开启服务

```
# 启动redis
/etc/init.d/redis_6379 start
# 停止redis
/etc/init.d/redis_6379 stop
# 重启redis
/etc/init.d/redis_6379 restart
# 杀死进程
killall redis-server
```

测试是否已经运行`redis-cli`

输入 `auth 密码` ，显示OK

执行 `ping` ，正常的话会显示 PONG



### 配置 sspanel

打开 sspanel 的配置文件，修改 `authDriver` 使用 `redis` 

填写好 redis 相关信息即可