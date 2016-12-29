welcome hibernate.cfg.xml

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
		<!-- 连接数据库URL -->
		<property name="hibernate.connection.url">jdbc:mysql://localhost:3306/book?useUnicode=true&amp;characterEncoding=UTF-8</property>
		<!-- 连接数据库用户名 -->
		<property name="hibernate.connection.username">monty</property>
		<!-- 连接数据库密码 -->
		<property name="hibernate.connection.password">some_pass</property>
		<!-- 2 方言 -->
		<property name="hibernate.dialect">org.hibernate.dialect.MySQL5Dialect</property>
		<!-- 3 开发时，优化设置 -->
		<!-- 3.1 显示生产sql语句（在控制台上输出） -->
		<property name="hibernate.show_sql">true</property>
		<!-- 3.2 格式化方式显示sql -->
		<property name="hibernate.format_sql">true</property>
		<!-- DDL策略 -->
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


#### DDL策略
##### DDL说明
<ul>
<li>Data Definition Language </li>
<li>
DDL数据库模式定义语言是SQL语言（结构化程序设计语言）的组成部分。SQL语言包括三种主要程序设计语言类别的语句：数据定义语言(DDL)，数据操作语言(DML)及数据控制语言(DCL)
DDL是数据定义语言，用于定义和管理 SQL 数据库中的所有对象的语言 
</li>
</ul>

##### hibernate-configuration 中DDL策略相关配制
```
<property name="hibernate.hbm2ddl.auto">update</property>
```
<ul>
    <li>create : 表示启动的时候，先drop，再create</li>
    <li>create-drop : 表示创建，只不过是再系统关闭前执行一下drop </li>
    <li>
    update : 这个操作启动的时候会去检查 schema是否一致，如果不一致就做scheme更新
    </li>
    <li>
    validate : 启动的时候，验证现有的schema与配制的hibernate是否一致，不一致抛出异常，并不做更新
    </li>
</ul>
 


