- [十三 SpringBoot](#十三-springboot)
  - [1 认识 SpringBoot](#1-认识-springboot)
    - [1.1 SpringBoot 是什么 ?](#11-springboot-是什么-)
    - [1.1 SpringBoot 有哪些优势 ？](#11-springboot-有哪些优势-)
    - [1.2 一个 SpringBoot 工程的只要组成部分](#12-一个-springboot-工程的只要组成部分)
    - [1.3 我们使用的版本](#13-我们使用的版本)
  - [2 HelloWorld](#2-helloworld)
    - [2.1 创建工程](#21-创建工程)
      - [2.1.1 方式一: `Maven` 工程](#211-方式一-maven-工程)
      - [2.1.2 方式二: `Spring starter project`](#212-方式二-spring-starter-project)
    - [2.2 HelloWorld 解读](#22-helloworld-解读)
      - [2.2.1 `@SpringBootApplication`](#221-springbootapplication)
      - [2.2.2 `@SpringApplication.run()`](#222-springapplicationrun)
      - [2.2.3 包扫描方式: 按照约定规则自动扫描<一般不使用>](#223-包扫描方式-按照约定规则自动扫描一般不使用)
        - [2.2.4 手动指定包扫描](#224-手动指定包扫描)
  - [3 配置文件](#3-配置文件)
    - [3.1 YAML](#31-yaml)
      - [3.1.1 YAML 简介](#311-yaml-简介)
      - [3.1.2 YAML 基本语法](#312-yaml-基本语法)
      - [3.1.3 值的类型](#313-值的类型)
        - [字面量](#字面量)
        - [对象、Map](#对象map)
        - [数组](#数组)
      - [3.1.4 配置文件注入](#314-配置文件注入)
        - [`@ConfigurationProperties` 注入](#configurationproperties-注入)
        - [@value注入](#value注入)
        - [`@ConfigurationProperties` 和 `@value` 的区别](#configurationproperties-和-value-的区别)

# 十三 SpringBoot

## 1 认识 SpringBoot

### 1.1 SpringBoot 是什么 ?

- 内置 `Tomcat`
- 打包 `Jar` 包, 自带 `Tomcat`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660001050027-23b99057-7230-420e-a529-5d21f8bc5324.png)



### 1.1 SpringBoot 有哪些优势 ？

- 简化配置

- - `SpringBoot` 是 `Spring` 的进一步封装, 基于注解开发, 舍弃笨重的 XML, 其实需要配置的使用 `yml` 或 `properties` 进行简要配置即可

- 产品级独立运行

- - 每一个工程都可以打包成一个 `jar` 包, 其中内置了 `Tomcat` 或其他 `Servlert` 容器, 可以独立运行, 在是和微服务理念最为契合的一点

- 强大的场景启动器

- - 每一个特定场景下的需求都封装成了一个 `starter`, 只要导入这个 `starter` 就有了这个场景所需要的一切, 其中包括针对这个场景的自动化配置、依赖信息



### 1.2 一个 SpringBoot 工程的只要组成部分

- 在使用 `SpringBoot` 时, 我们可以通过 `starter` 引入各个功能所需要的自动配置类和所需的依赖, 通过 `@EnableXxx` 注解启用某种功能; 通过 yml 或 `properties` 文件进行配置。每一个 `SpringBoot` 程序必须提供一个主启动类

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660002256789-c71f622d-1c2b-4185-b57f-878feddeb9c3.png)



### 1.3 我们使用的版本

- 使用 2.1.6 版本

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660002413663-ee269567-9310-4810-8da5-b217dc152a70.png)



## 2 HelloWorld

### 2.1 创建工程

#### 2.1.1 方式一: `Maven` 工程

1. 1. 先创建 `Maven` 工程, 让后引入 `SpringBoot` 环境。

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660003428351-9478b628-02b6-43af-9fc5-24888d7e9248.png)

```xml
<!-- 继承 SpringBoot 官方指定的父工程 -->
<parent>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-parent</artifactId>
	<version>2.1.6.RELEASE</version>
	<relativePath/>
</parent>
```



#### 2.1.2 方式二: `Spring starter project`

1. 1. 使用 `Spring` 插件创建工程, 主启动类、测试类、`pom.xml` 都会自动给我们创建好, 但是创建过程必须联网



### 2.2 HelloWorld 解读

#### 2.2.1 `@SpringBootApplication`

- 标记在一个主程序类上, 说明这是一个 `SpringBoot` 应用。那么这个类中的 `main()` 方法就是整个 `SpringBoot` 应用的入口, 也就是说要通过运行这个 `main()` 方法启动 `SpringBoot` 应用



#### 2.2.2 `@SpringApplication.run()`

- 启动 `SpringBoot` 应用, 后续要加载很多内置配置文件, 根据自动化配置加载很多组件到 `IOC` 容器



#### 2.2.3 包扫描方式: 按照约定规则自动扫描<一般不使用>

- 在 `SpringBoot` 的环境下, **主启动类所在的包**及**子包**会被自动扫描

##### 2.2.4 手动指定包扫描

- 使用 `@ComponentScan` 注解可以指定扫描的包

- - `@ComponentScan("com.atguigu.boot")`



## 3 配置文件

- `SpringBoot` 配置文件有两种 `properties` 和 `yml` 格式, 使用其中一种

- - 如果同时存在, 配置重复, `properties` 中的配置优先

- 文件保存的位置的 `main/resources` 目录下

- - 文件名: `application.properties` 或 `application.yml`

- `SpringBoot` 有自动配置, 而配置文件可以对其修改



### 3.1 YAML

#### 3.1.1 YAML 简介

- `application.yml` 使用的是 `yaml` 语法, `yaml` 的意思是: `YAML is not markup language`
- 它强调自己不是 `XML`、`HTML` 这样的标记语言, 不使用标签
- 它以数据为中心。比 `JSON`、`XML` 更适合做配置文件



#### 3.1.2 YAML 基本语法

- YAML语法 对大小写敏感
- YAML语法 键值对之间必须有空格
- YAML语法 以空格的缩进来控制层级关系 

```yaml
server:
	port: 1000
```



#### 3.1.3 值的类型

##### 字面量

- 普通的字符串、数值、布尔类型
- 注意: 设置数据库密码的时候如果是 0 开头的一串数字会被 SpringBoot 按照 8 进制数据解析, 导致密码错误

- - 加上引号即可



- YAML 的值默认不用加引号
- YAML 的值 加双引号的作用: 不会转义字符串中的特殊字符, 特殊字符会作为本事所表达的意思

```yaml
name: "zhangsan \n lisi"  
输出: 
zhangsan (换行)
lisi
```

- YAML 的值 加单引号的作用: 会转义字符串中的特殊字符, 变成一个普通的字符串数据

```yaml
name: 'zhangsan \n lisi'
输出: 
zhangsan \n lisi
```



##### 对象、Map

- 常规写法

```yaml
student:
	stu-id: 1
	stu-name: tom
	subject: java
```

- 行内写法

```yaml
student: {stu-id: 1, stu-name: tom, subject: java}
```



##### 数组

- 使用 "-" 表示数组中的元素, "-" 后面同样需要一个空格
- 常规写法

```yaml
subject:
	- java
	- php
	- mysql
```

- 行内写法

```yaml
subject: [java, php, mysql]
```



#### 3.1.4 配置文件注入

##### `@ConfigurationProperties` 注入

1. 注解 `@Component` 标识这个是容器中的组件
2. 使用容器提供的 注解 [@ConfigurationProperties(prefix ]() = "YAML中的键名")功能 
3. `@ConfigurationProperties`将类中的属性和配置文件的相关的配置绑定
4. `prefix = "person"`: 通过前缀对配置文件中所有属性进行--映射



```java
@Compoent
@ConfigurationProperties(prefix = "person")
```



- Maven 配置

```xml
<!-- 导入配置文件处理器, 配置文件进行绑定 -->
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-configuration-processor</artifactId>     	 
  <optional>true</optional>
</dependency>
```

- YAML配置文件

```yaml
person:
  listName: zhangsan
  age: 20
  boss: false
  birth: 2021/01/28
  maps: {k1: v1, k2: 12}
  lists: [lisi,zhaosan]
  dog: {name: 小狗, age: 2}
```

- properties配置文件

```properties
person.last-name=zhangsan
person.age=20
person.boss=true
person.birth=2021/01/28
person.maps.k1=v1
person.maps.k2=12
person.lists=lisi,zhaosan
person.dog.name=小狗
person.dog.age=2
```

- javaBean

```java
@Component
@ConfigurationProperties(prefix = "person")
public class Person {
  	@Email(message = "邮箱")
    private String lastName;
    private String age;
    private Boolean boss;
    private Date birth;

    private Map<String,Object> maps;
    private List<Object> lists;
    private Dog dog;

    @Override
    public String toString() {
        return "Person{" +
                "lastName='" + lastName + '\'' +
                ", age='" + age + '\'' +
                ", boss=" + boss +
                ", birth=" + birth +
                ", maps=" + maps +
                ", lists=" + lists +
                ", dog=" + dog +
                '}';
    }

    public String getLastName() {
        return lastName;
    }

    public void setLastName(String lastName) {
        this.lastName = lastName;
    }

    public String getAge() {
        return age;
    }

    public void setAge(String age) {
        this.age = age;
    }

    public Boolean getBoss() {
        return boss;
    }

    public void setBoss(Boolean boss) {
        this.boss = boss;
    }

    public Date getBirth() {
        return birth;
    }

    public void setBirth(Date birth) {
        this.birth = birth;
    }

    public Map<String, Object> getMaps() {
        return maps;
    }

    public void setMaps(Map<String, Object> maps) {
        this.maps = maps;
    }

    public List<Object> getLists() {
        return lists;
    }

    public void setLists(List<Object> lists) {
        this.lists = lists;
    }

    public Dog getDog() {
        return dog;
    }

    public void setDog(Dog dog) {
        this.dog = dog;
    }
}
public class Dog {
    private String name;
    private String age;

    @Override
    public String toString() {
        return "Dog{" +
                "name='" + name + '\'' +
                ", age='" + age + '\'' +
                '}';
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getAge() {
        return age;
    }

    public void setAge(String age) {
        this.age = age;
    }
}
```



##### @value注入

- 配置文件

```properties
person.last-name=zhangsan
person.age=20
person.boss=true
person.birth=2021/01/28
person.maps.k1=v1
person.maps.k2=12
person.lists=lisi,zhaosan
person.dog.name=小狗
person.dog.age=2
```

- javaBean

```java
@Component
public class Person {
    @Value("${person.last-name}")
    private String lastName;

    @Value("#{12*2}")
    private String age;

    @Value("true")
    private Boolean boss;
    private Date birth;

    private Map<String, Object> maps;
    private List<Object> lists;
    private Dog dog;

    @Override
    public String toString() {
        return "Person{" +
                "lastName='" + lastName + '\'' +
                ", age='" + age + '\'' +
                ", boss=" + boss +
                ", birth=" + birth +
                ", maps=" + maps +
                ", lists=" + lists +
                ", dog=" + dog +
                '}';
    }

    public String getLastName() {
        return lastName;
    }

    public void setLastName(String lastName) {
        this.lastName = lastName;
    }

    public String getAge() {
        return age;
    }

    public void setAge(String age) {
        this.age = age;
    }

    public Boolean getBoss() {
        return boss;
    }

    public void setBoss(Boolean boss) {
        this.boss = boss;
    }

    public Date getBirth() {
        return birth;
    }

    public void setBirth(Date birth) {
        this.birth = birth;
    }

    public Map<String, Object> getMaps() {
        return maps;
    }

    public void setMaps(Map<String, Object> maps) {
        this.maps = maps;
    }

    public List<Object> getLists() {
        return lists;
    }

    public void setLists(List<Object> lists) {
        this.lists = lists;
    }

    public Dog getDog() {
        return dog;
    }

    public void setDog(Dog dog) {
        this.dog = dog;
    }
}
```



##### `@ConfigurationProperties` 和 `@value` 的区别

|                    | @ConfigurationProperties | [@value ]() |
| ------------------ | ------------------------ | ----------- |
| 功能               | 批量注入配置文件中的属性 | 一个个指定  |
| 松散绑定(松散语法) | 支持                     | 不支持      |
| SqEL               | 不支持                   | 支持        |
| JSR303数据校验     | 支持                     | 不支持      |



- 松散绑定(松散语法)

- - [@ConfigurationProperties(prefix ]() = "person"): 

```java
// 配置文件: last-name 或 lastName 都可以
private String lastName;
```

- - @Value:

```java
// 配置文件: last-name
@Value("${person.lastName}") // 错误, 必须和配置文件中一致
private String lastName;
```

- SqEL

- - [@ConfigurationProperties(prefix ]() = "person"): 

```properties
person.age=#{12*2} // 错误
```

- - @Value:

```java
@Value("#{12*2}") // 正确
private String age;
```

- JSR303 数据校验

```xml
<!-- 数据校验 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
<!-- 或者 -->
<dependency>
    <groupId>org.hibernate</groupId>
    <artifactId>hibernate-validator</artifactId>
    <version>5.2.4.Final</version>
</dependency>
```

- - [@ConfigurationProperties(prefix ]() = "person"): 

```java
@Eamil(message = "邮箱格式错误")
private String lastName;
```

- - @Value

```java
@Eamil(message = "邮箱格式错误") // 无效
@Value("${person.last-name}")
private String lastName;
```