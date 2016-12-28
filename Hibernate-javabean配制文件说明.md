welcome hibernate javabean配制文件说明 
### javabean对应的映射文件

```
<!DOCTYPE hibernate-mapping PUBLIC 
    "-//Hibernate/Hibernate Mapping DTD 3.0//EN"
    "http://www.hibernate.org/dtd/hibernate-mapping-3.0.dtd">
<hibernate-mapping>
	<!-- 配置类 和数据表 对应关系 -->
	<class name="com.androidlongs.model.UserModel" table="customer" select-before-update="true">
		 <!-- 配置哪个属性 关联数据表主键 -->
		 <id name="id" column="id" type="integer">
		 	<!-- 主键生成策略 -->
		 	<generator class="identity"></generator>
		 </id>
		 
		 <!-- 普通属性 -->
		 <!-- name 对应UserModel中的属性字段 -->
		 <!-- clumn 对应所在表中的 表列字段名-->
		 <!-- type 对应表中数据类型-->
		 <!-- length 对应表中数据限定长度-->
		 <property name="name" column="name" type="string" length="50"></property>
		 
		 <!-- 如果属性名和列名相同 可以省略 column -->
		 <property name="age" type="integer" ></property>
		 <!-- 类型也可以使用默认生成规则，省略type -->
		 <property name="city"></property>
		 <property name="info"></property>
	</class>
</hibernate-mapping>
```

### Hibernate 编码步骤
```
// 1、实例化配置对象，加载配置文件 hibernate.cfg.xml
Configuration configuration = new Configuration().configure();
// 2、创建会话连接工厂
SessionFactory sessionFactory = configuration.buildSessionFactory();
// 3、创建会话	
Session session = sessionFactory.openSession();
// 4、开启事务
Transaction transaction = session.beginTransaction();

//5、 这里可以编写hibernate操作代码逻辑
//6、提交事务，释放资源		
transaction.commit();
session.close();
sessionFactory.close();
```