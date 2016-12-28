Welcome to the Book java project  wiki!

###简述
Hibernate是轻量级JavaEE应用的持久层解决方案，是一个关系数据库的ORM框架
ORM --> object Relation Mapping,对象关系映射，就是通过JAVA对象映射到数据库表，通过操作JAVA对象，就可以完成对数据表的操作

### Hibernate 的优点
<ul>
<li>
Hibernate对JDBC访问数据库的代码做了封装，大大简化了数据访问层繁琐的重复性代码
</li>
<li>
Hibernate是一个基于jdbc的主流持久化框架，是一个优秀的orm实现，它很大程度的简化了dao层编码工作
</li>
<li>
Hibernate使用java的反射机制
</li>
<li>
Hibernate的性能非常好，因为它是一个轻量级框架。映射的灵活性很出色。它支持很多关系型数据库，从一对一到多对多的各种复杂关系
</li>
</ul>


### Hibernate 开发节奏
1、拷贝依赖包<br>
2、建立Hibernate对应配制文件hibernate.cfg.xml，默认放在src目录下，当然也可以自定配制文件目录<br>
3、创建javabean对象<br>
4、创建javabean对象对应的配制文件<br>
5、将javabean配制文件关联到主 hibernate.cfg.xml文件中<br>
6、操作数据<br>

