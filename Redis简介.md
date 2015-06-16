Redis 是一种内存型数据存储，也可以写入磁盘中来实现耐久性。

和Memcached相比，Redis的优势十分明显。
   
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

https://github.com/xetorthio/jedis


[一]. 入门使用：

  1. 定义连接：Redis暂时不要设置登录密码
Jedis jedis = new Jedis("127.0.0.1");  

  2. 进行键值存储：
jedis.set("country", "China");  

  3. 获取value值：
String country = jedis.get("country");  

  4. 删除key： 
jedis.del("country");  
 
[二]. 使用连接池：
  1. 添加依赖包commons-pool.jar

  2. 配置属性文件：redis.properties
Shell代码  收藏代码
redis.host=127.0.0.1      #Redis服务器地址  
redis.port=6379                 #服务端口  
redis.timeout=3000              #超时时间：单位ms  
redis.password=nick123          #授权密码  
  
redis.pool.maxActive=200        #最大连接数：能够同时建立的“最大链接个数”  
redis.pool.maxIdle=20           #最大空闲数：空闲链接数大于maxIdle时，将进行回收  
redis.pool.minIdle=5            #最小空闲数：低于minIdle时，将创建新的链接  
redis.pool.maxWait=3000         #最大等待时间：单位ms  
  
redis.pool.testOnBorrow=true    #使用连接时，检测连接是否成功  
redis.pool.testOnReturn=true    #返回连接时，检测连接是否成功  

  3. 加载属性文件：redis.properties
ResourceBundle bundle = ResourceBundle.getBundle("redis");
  
  4. 创建配置对象： 
JedisPoolConfig config = new JedisPoolConfig();  
String host = bundle.getString("redis.host");  
...  
config.setMaxActive(Integer.valueOf(bundle.getString("redis.pool.maxActive")));  
...  
config.setTestOnBorrow(Boolean.valueOf(bundle.getString("redis.pool.testOnBorrow")));  
...  

  5. 创建Jedis连接池：
JedisPool pool = new JedisPool(config, host, port, timeout, password);  
 
[三]. 使用方式：   

 1. 从连接池获取Jedis对象：
Jedis jedis = pool.getResource();  

 2. 基本操作：
jedis.set("province", "shannxi");  
String province = jedis.get("province");  
jedis.del("province");  

 3. 将Jedis对象归还给连接池：
pool.returnResource(jedis); 

Jedis 在spring 中

<beans xmlns="http://www.springframework.org/schema/beans"
      xmlns:context="http://www.springframework.org/schema/context"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
             http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-2.5.xsd">
  
      <!-- 加载redis配置文件 -->
      <context:property-placeholder location="classpath:redis.properties"/>
      
      <!-- redis连接池的配置 -->
      <bean id="jedisPoolConfig" class="redis.clients.jedis.JedisPoolConfig">
          <property name="maxActive" value="${redis.pool.maxActive}"/>
          <property name="maxIdle" value="${redis.pool.maxIdle}"/>
          <property name="minIdle" value="${redis.pool.minIdle}"/>
          <property name="maxWait" value="${redis.pool.maxWait}"/>
          <property name="testOnBorrow" value="${redis.pool.testOnBorrow}"/>
          <property name="testOnReturn" value="${redis.pool.testOnReturn}"/>
      </bean>
      
      <!-- redis的连接池pool，不是必选项：timeout/password  -->
      <bean id = "jedisPool" class="redis.clients.jedis.JedisPool">
          <constructor-arg index="0" ref="jedisPoolConfig"/>
          <constructor-arg index="1" value="${redis.host}"/>
          <constructor-arg index="2" value="${redis.port}" type="int"/>
          <constructor-arg index="3" value="${redis.timeout}" type="int"/>
          <constructor-arg index="4" value="${redis.password}"/>
      </bean>
      
  </beans>

从Spring容器中获取JedisPool：

ApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");  
JedisPool pool = (JedisPool) context.getBean("jedisPool");  
Jedis jedis = pool.getResource();  
 ...  
pool.returnResource(jedis);  

很多时候我们都希望Redis能够对JavaBean进行缓存，这需要借助于JDK提供的序列化技术。
   1. 要求缓存实体实现了序列化Serializable接口
   2. 序列化工具类：Jedis对序列化的支持，是提供了字节数组byte[]作为参数；
  为此编写SerializingUtil工具类负责byte[]和JavaBean之间的相互转换

String key = "user.userid." + actual.getUserId();  
jedis.set(key.getBytes(), SerializingUtil.serialize(actual));  
Userinfo expected = (Userinfo) SerializingUtil.deserialize(jedis.get(key.getBytes()));  

Jedis 常见操作：

Jedis的最为常见的操作。主要包括常用的列表(list)、集合(set)、有序集合(sorted set)、哈希表(hash)等数据结构
<一>. 使用list：
 可以使用列表模拟队列(queue)、堆栈(stack)，并且支持双向的操作(L或者R)。 rpush,lpop, lrange

<二>. 使用set：和列表不同，集合中的元素是无序的，因此元素也不能重复。  sadd,srem, smembers
   
<三>. 使用sorted set：有序集合在集合的基础上，增加了一个用于排序的参数。zadd, zrange

<四>. 使用hash： hmset , hmget
   
<五>. 其他操作：
 1. 对key的操作： keys, del
 2. 失效时间  expire
 3. 自增的整型 incr incrby
 4. 数据清空： flushdb flushall
 5. 事务支持：Transaction tx = jedis.multi();  tx.exec();


Jedis 实现客户端分片
<一>. 背景介绍：
 1. sharding机制：即通常所说的“分片”，允许数据存放在不同的物理机器上，  以适应数据量过大的场景，克服单台机器内存或者磁盘空间的限制。而这种“离散式”地存放，对客户端来说是透明的，对客户端来讲，完全看不到这种差别。

 2. 常见的内存缓存中间件，比如Memcached支持服务器端Sharding，客户端根本无须关心具体的实现细节。而Redis并不支持服务器端分片，不过我们可以使用Jedis提供的API来实现客户端的分片，通过“一致性hash”算法，使得数据离散地存放在不同的服务器上面。

 3. 对客户端来说，这是透明的，数据具体存在在那一台机器上面，对客户端来讲是无差别的。然后，通过不同机器上面的Redis控制台，我们还是可以看出数据的存储情况。

 4. 优缺点：使用Sharding机制，克服了单台服务器的“内存限制”，但是不可避免的降低了数据的存储和访问效率

                <bean class="redis.clients.jedis.JedisShardInfo">
                    <constructor-arg index="0" value="${redis.host}"/>       
                    <constructor-arg index="1" value="${redis.port}" type="int"/>
                    <constructor-arg index="2" value="${redis.timeout}" type="int"/>
                    <property name="password" value="${redis.password}"/>
                </bean>
                <bean class="redis.clients.jedis.JedisShardInfo">
                    <constructor-arg index="0" value="${redis.host2}"/>       
                    <constructor-arg index="1" value="${redis.port}" type="int"/>
                    <constructor-arg index="2" value="${redis.timeout}" type="int"/>
                    <property name="password" value="${redis.password}"/>
                </bean>
获取
    ShardedJedisPool shardedPool = (ShardedJedisPool)context.getBean("shardedJedisPool");
    ShardedJedis shardedJedis = shardedPool.getResource();
     ...
    shardedPool.returnResource(shardedJedis); 

访问
    shardedJedis.set("president", "Obama");  
    String president = shardedJedis.get("president");  
    shardedJedis.del("president");

### spring-data-redis使用

https://github.com/spring-projects/spring-data-redis

1. 定义连接工厂：
<bean id = "jedisConnectionFactory" class="org.springframework.data.redis.connection.jedis.JedisConnectionFactory">  
  <constructor-arg index="0" ref="jedisPoolConfig"/>  
  <property name="hostName" value="${redis.host}"/>  
  <property name="port" value="${redis.port}"/>  
  <property name="timeout" value="${redis.timeout}"/>  
  <property name="password" value="${redis.password}"/>  
</bean>  
 
2. 定义redisTemplate：提供了对Jedis进行的通用API操作。
<bean id = "redisTemplate" class="org.springframework.data.redis.core.RedisTemplate">  
   <property name="connectionFactory" ref="jedisConnectionFactory"/>  
   <property name="keySerializer">  
      <bean class="org.springframework.data.redis.serializer.StringRedisSerializer"></bean>  
   </property>  
</bean>  

  @ SDR默认采用JDK的序列化机制：
     使用JdkSerializationRedisSerializer类，进行对象和byte[]之间的相互转换，就像之前已经做得那样。
  @ 通常情况下，我们使用字符串形式的key即可，因此：指定keySerializer为StringRedisSerializer类，如上配置。

3. 使用redisTemplate：作为字段，注入到Service层即可。
<bean id = "userStorage" class="com.sdr.cache.UserStorage">  
   <property name="redisTemplate" ref="redisTemplate"/>  
</bean>  

redisTemplate.opsForValue().set("user.userid." + user.getUserId(), user);  

redisTemplate.opsForValue().get("user.userid." + userId);  

redisTemplate.delete("user.userid." + userId); 

### 参考资料
http://hello-nick-xu.iteye.com/blog/2075670

http://hello-nick-xu.iteye.com/blog/2077090


http://www.360doc.com/content/14/0425/13/203871_372092436.shtml