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
#### 主键生成策略
```
<id name="id" column="id" type="integer">
		 	<!-- 主键生成策略 -->
		 	<generator class="identity"></generator>
</id>
```
<ul> 
<li> 
increment,hibernate自己维护表的数据自动增强，在执行insert之前，先进行查询
</li>
<li>
identity ,hibernate 将使用数据库底层自动增强
</li>
<li>
sequence ,hibernate 将使用数据库底层序列
</li>
<li>
hilo ,hibernate 
</li>
<li>
native ,hibernate 根据底层数据库的能力选择 identity sequence hilo中的一个
</li>

<li>
uuid ,hibernate 随机字条串 32位长度
</li>
<li>
assigned ,hibernate  自然主键，生成手动设置
</li>
</ul>

