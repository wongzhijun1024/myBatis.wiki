### 一，特殊符号转义

在xml文件中有些字符会产生冲突，当产生冲突时，我们可以使用对应的转义字符，MyBatis的映射文件也是xml文件，因此这个技术同样适用。

#### 1，转义字符

| 字符     | <     | >     | &      | '       | "       |
| -------- | ----- | ----- | ------ | ------- | ------- |
| 转义字符 | & lt; | & gt; | & amp; | & apos; | & quot; |

#### 2,示例

```
<delete id="deleteByMinAge"ddd"AndMaxAGE">
	 	delete from Stu where age > #{minAge} and age < #{maxAge}
</delete>
上面的代码应该改写成下面的代码
<delete id="deleteByMinAgeAndMaxAGE">
	 	delete from Stu where age &gt; #{minAge} and age &lt; #{maxAge}
</delete>
```

#### 二，参数传递方式

1. 映射文件中使用标签insert、delete、update、select来分别表示增删改查
2. 映射文件中写的增删改查的sql语句中有时需要传递参数。
3. 增删改查的sql语句的参数传递方式完全相同

#### 1，Map

##### （1）映射文件

```
<insert id="insertTeacher">
insert into teacher(name, sex, age, pwd)
values(#{myName},#{mySex},#{myAge},#{myPwd})	
</insert>
```

##### （2）TeacherMapper接口中方法

```
public int insertTeacher(Map<String, Object> map);
```

##### （3）使用

```
public void insertTeacherTest() {
		SqlSession session = DBUtil.getSqlSessionFactory().openSession(); 
		TeacherMapper teacherMapper = session.getMapper(TeacherMapper.class);
		Map<String, Object> map = new HashMap<>();
		map.put("myName", "刘少");
		map.put("mySex", "男");
		map.put("myAge", 100);
		map.put("myPwd", "1234567");
		teacherMapper.insertTeacher(map);
		session.commit();//提交
		session.close();
}
```

#### 2,注解方式

##### （1）映射文件TeacherMapping.xml

```
<insert id="insertTeacher">
	insert into teacher(name, sex, age, pwd)
values(#{myName},#{mySex},#{myAge},#{myPwd})	
</insert>
```

##### （2）接口TeacherMapper.java

```
public int insertTeacher(@Param("myName")String name,@Param("mySex")String sex,  @Param("myAge")int age,  @Param("myPwd")String pwd);
```

##### （3）使用

```
public void insertTeacherTest() {
		SqlSession session = DBUtil.getSqlSessionFactory().openSession(); 
		TeacherMapper teacherMapper = session.getMapper(TeacherMapper.class);
		teacherMapper.insertTeacher( "老子", "男", 23, "123");
		session.commit();//提交
		session.close();
}
```

#### 3，JavaBean方式

##### （1）概述

1. 映射文件中参数名字必须与javaBean中属性名字相同，类型也必须匹配
2. javaBean中属性一定要对应完映射文件中参数，javaBean中属性可以有多余的属性，但是不能少
3. javaBean不一定是jopo,有时候jopo根本适应不了，这时候要重新创建javaBean

```
<delete id="deleteByMinMaxId">
   delete from teacher where  id &gt; #{minId} and id &lt; #{maxId}
</delete>
```

##### （2）示例

###### （一）映射文件TeacherMapping.xml

```
<insert id="insertTeacher">
		insert into teacher(name, sex, age, pwd)values(#{name},#{sex},#{age},#{pwd})	
</insert>
```

###### （二）TeacherMapper接口中方法

```
public int insertTeacher(Teacher teacher);
```

###### （三）JavaBean

```
public class Teacher {
	private int id;
	private String name;
	private String sex;
	private int age;
	private String pwd;
	public Teacher() {
		super();
	}
	public Teacher(String name, String sex, int age, String pwd) {
		super();
		this.name = name;
		this.sex = sex;
		this.age = age;
		this.pwd = pwd;
	}
}
```

###### （四）使用

```
public void insertTeacherTest() {
		SqlSession session = DBUtil.getSqlSessionFactory().openSession(); 
		TeacherMapper teacherMapper = session.getMapper(TeacherMapper.class);
		teacherMapper.insertTeacher( new Teacher("老子1", "男", 23, "123"));
		session.commit();//提交
		session.close();
}
```

### 三，返回值

映射文件对应的mapper接口方法返回值分为两类：“增删改”和“查询”

#### 1，增删改的返回值类型

Mapper中接口的增删改的抽象方法返回值类型可以是void，也可以设置成int，int表示操作影响了多少条记录,映射文件中不用设置返回值类型。

##### （1）删除示例

```
   <delete id="deleteAllTeacher">
      	delete from teacher
   </delete>
```

public void *deleteAllTeacher()*

*或* 

public int deleteAllTeacher()

##### （2）更新示例

```
  <update id="updateSex">
    	  update teacher set sex=#{newSex} where sex=#{oldSex}
   </update>
```

public void updateSex(@Param("newSex")String newSex, @Param("oldSex") String oldSex)

*或* 

public int updateSex(@Param("newSex")String newSex, @Param("oldSex") String oldSex)

##### （3）插入示例

```
  <insert id="insertTeacher">
     	 insert into teacher(name, sex, age, pwd)
     	 values(#{name},#{sex},#{age},#{pwd})
   </insert>
```

public void insertTeacher(@Param("name")String name, @Param("sex") String sex,@Param("age")int age, @Param("pwd")String pwd);

*或* 

public int insertTeacher(@Param("name")String name, @Param("sex") String sex,@Param("age")int age, @Param("pwd")String pwd);

