### ## Redis 是一种内存型数据存储，也可以写入磁盘中来实现耐久性。

### 和Memcached相比，Redis的优势十分明显。
   
 1. 数据类型：Redis支持更丰富的数据类型，包括字符串(string)、列表(list：可用作队列、堆栈)、集合(set：可以进行集合的运算)、有序集合(sorted set)、哈希表(hash)等，而Memcached仅支持字符串。
 
 2. 对象大小：Redis支持的对象大小最大支持1GB，而Memcached仅为1MB，仅从这个角度来讲，就很有使用Redis替换Memcached的必要。
    
 3. 分片(Sharding)：可以将数据离散地存储在不同的物理机器上，以克服单台机器的内存大小限制。
Memcached是在服务器实现实现分片的，而Redis需要借助于Jedis实现客户端分片，Jedis是Redis官方推荐的使用Java访问Redis的方式。
    使用Jedis的分片机制，存储一批数据，在不同的Redis服务器上存储着这批数据的不同部分.而这对客户端来说，而完全透明的，看不到这种差别。另外需要注意，使用Spring Data Redis进行客户端操作时，不提供对分片支持。

 4. 持久化：Redis能够将添加到内存中的数据持久化到磁盘，而Memcached则只能充当一个功能相对有限的缓存中间件角色。

### 应用场景

    1. 数据库服务器：
      用来存储结构相对简单的的数据。

    2. 缓存系统：
       缓存需要大量读取、少量修改的数据。

    3. 构建实时消息系统：
        利用发布(Pub)/订阅(Sub)特性。

    4. 对队列的支持：
       基于列表(list)实现队列(queue)、堆栈(stack)

### Jedis:
　　Jedis是Redis官方推出的一款面向Java的客户端，提供了很多接口供Java语言调用。可以在Redis官网下载，当然还有一些开源爱好者提供的客户端，如Jredis、SRP等等，推荐使用Jedis。
       
### Spring Data Redis
　　SDR是Spring官方推出，可以算是Spring框架集成Redis操作的一个子框架，封装了Redis的很多命令，可以很方便的使用Spring操作Redis数据库                      

### 比较

Spring Data Redis
1.对具体redis客户端做了封装，客户端可在jedis,jredis,rjc等Java客户端中做出选择和切换 

2.用template对调用做了封装，省去了建立连接，释放连接等繁琐代码。 

3.对对象的序列化也可自由选择工具。 

Jedis 2.0.0优点 
可用到Jedis本身提供的更多的特性，比如sharded，比如Masater/Slaver。 


### Jedis 使用

依赖
<dependency>
    <groupId>redis.clients</groupId>
    <artifactId>jedis</artifactId>
    <version>2.7.2</version>
    <type>jar</type>
    <scope>compile</scope>
</dependency>

使用
Jedis jedis = new Jedis("localhost");
jedis.set("foo", "bar");
String value = jedis.get("foo");

集成
Set<HostAndPort> jedisClusterNodes = new HashSet<HostAndPort>();
//Jedis Cluster will attempt to discover cluster nodes automatically
jedisClusterNodes.add(new HostAndPort("127.0.0.1", 7379));
JedisCluster jc = new JedisCluster(jedisClusterNodes);
jc.set("foo", "bar");
String value = jc.get("foo");

参考资料
http://hello-nick-xu.iteye.com/blog/2075670

http://hello-nick-xu.iteye.com/blog/2077090


http://www.360doc.com/content/14/0425/13/203871_372092436.shtml

