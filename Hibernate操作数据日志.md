Welcome to the Book java project  wiki!

###简述
Hibernate是轻量级JavaEE应用的持久层解决方案，是一个关系数据库的ORM框架
ORM --> object Relation Mapping,对象关系映射，就是通过JAVA对象映射到数据库表，通过操作JAVA对象，就可以完成对数据表的操作

### Hibernate 的优点
1、Hibernate对JDBC访问数据库的代码做了封装，大大简化了数据访问层繁琐的重复性代码2、Hibernate是一个基于jdbc的主流持久化框架，是一个优秀的orm实现，它很大程度的简化了dao层编码工作3、Hibernate使用java的反射机制4、Hibernate的性能非常好，因为它是一个轻量级框架。映射的灵活性很出色。它支持很多关系型数据库，从一对一到多对多的各种复杂关系

### Hibernate 开发节奏
1、拷贝依赖包
2、建立Hibernate对应配制文件hibernate.cfg.xml，默认放在src目录下，当然也可以自定配制文件目录
3、创建javabean对象
4、创建javabean对象对应的配制文件
5、将javabean配制文件关联到主 hibernate.cfg.xml文件中
6、操作数据
### hibernate.cfg.xml对应配制文件
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE hibernate-configuration PUBLIC
	"-//Hibernate/Hibernate Configuration DTD 3.0//EN"
	"http://www.hibernate.org/dtd/hibernate-configuration-3.0.dtd">
<hibernate-configuration>
	<session-factory>
		<!-- 1 基本4项 -->
		<property name="hibernate.connection.driver_class">com.mysql.jdbc.Driver</property>
		<property name="hibernate.connection.url">jdbc:mysql://localhost:3306/book?useUnicode=true&amp;characterEncoding=UTF-8</property>
		<property name="hibernate.connection.username">monty</property>
		<property name="hibernate.connection.password">some_pass</property>
		<!-- 2 方言 -->
		<property name="hibernate.dialect">org.hibernate.dialect.MySQL5Dialect</property>
		<!-- 3 开发时，优化设置 -->
		<!-- 3.1 显示生产sql语句 -->
		<property name="hibernate.show_sql">true</property>
		<!-- 3.2 格式化方式显示sql -->
		<property name="hibernate.format_sql">true</property>
		<property name="hibernate.hbm2ddl.auto">update</property>


		<!-- 5 取消bean校验 -->
		<property name="javax.persistence.validation.mode">none</property>

		<!-- 6 将session绑定当本地线程中 * hibernate session 管理 ： 只将使用。 * 当在cfg.xml 配置 thread，SessionFactory提供 
			getCurrentSession() 将可以使用。 * hibernate底层使用 ThreadLocal 线程局部变量，可以在一个线程中共享数据。 
			*** get() ##map.get(Thread) *** set(value) ##map.put(Thread,value) *** remove() 
			##map.remove(Thread) -->
		<property name="hibernate.current_session_context_class">thread</property>

		<!-- 整合c3p0 -->
		<property name="hibernate.connection.provider_class">org.hibernate.connection.C3P0ConnectionProvider</property>

		<!-- 映射文件 com.itheima -->
		<!-- <mapping resource="com/androidlongs/book/common/model/BookClassModel.hbm.xml" 
			/> -->
		<!-- 书籍 -->
		<mapping resource="com/androidlongs/book/common/model/book/BookModel.hbm.xml" />
		<!--书籍分类 -->
		<mapping resource="com/androidlongs/book/common/model/selfs/BookClassModel.hbm.xml" />
		<!--用户列表  -->
		<mapping resource="com/androidlongs/book/common/model/user/UserModel.hbm.xml" />
		<!--论坛信息  -->
		<mapping resource="com/androidlongs/book/common/model/friend/FroumModel.hbm.xml"/>

	</session-factory>

</hibernate-configuration>
```
### javabean对应的映射文件

```
<!DOCTYPE hibernate-mapping PUBLIC     "-//Hibernate/Hibernate Mapping DTD 3.0//EN"    "http://www.hibernate.org/dtd/hibernate-mapping-3.0.dtd"><hibernate-mapping>	<!-- 配置类 和数据表 对应关系 -->	<class name="com.androidlongs.model.UserModel" table="customer" select-before-update="true">		 <!-- 配置哪个属性 关联数据表主键 -->		 <id name="id" column="id" type="integer">		 	<!-- 主键生成策略 -->		 	<generator class="identity"></generator>		 </id>
		 		 <!-- 普通属性 -->
		 <!-- name 对应UserModel中的属性字段 -->
		 <!-- clumn 对应所在表中的 表列字段名-->
		 <!-- type 对应表中数据类型-->
		 <!-- length 对应表中数据限定长度-->		 <property name="name" column="name" type="string" length="50"></property>
		 		 <!-- 如果属性名和列名相同 可以省略 column -->		 <property name="age" type="integer" ></property>		 <!-- 类型也可以使用默认生成规则，省略type -->		 <property name="city"></property>		 <property name="info"></property>	</class></hibernate-mapping>
```

### Hibernate 编码步骤
```
// 1、实例化配置对象，加载配置文件 hibernate.cfg.xmlConfiguration configuration = new Configuration().configure();// 2、创建会话连接工厂SessionFactory sessionFactory = configuration.buildSessionFactory();// 3、创建会话	Session session = sessionFactory.openSession();// 4、开启事务Transaction transaction = session.beginTransaction();//5、 这里可以编写hibernate操作代码逻辑//6、提交事务，释放资源		transaction.commit();session.close();sessionFactory.close();
```

