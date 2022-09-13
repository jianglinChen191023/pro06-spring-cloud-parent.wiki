- [十五 Feign、Hystrix、Zuul](#十五-feignhystrixzuul)
  - [1. `Feign`](#1-feign)
    - [1.1 `Feign` 用法及介绍](#11-feign-用法及介绍)
      - [1.1.1 `Feign` 介绍](#111-feign-介绍)
      - [1.1.2 `Feign` 的用法](#112-feign-的用法)
    - [1.2 使用 `Fengn` 实战](#12-使用-fengn-实战)
    - [1.2.1 `common` 工程](#121-common-工程)
    - [1.2.2 `provider` 工程](#122-provider-工程)
    - [1.2.3 新建一个 `consumer` 工程](#123-新建一个-consumer-工程)
    - [1.2.4 `Feign` 传参中需要注意的地方](#124-feign-传参中需要注意的地方)
      - [1.2.4.1 如果删除 `Common` 中 `@RequestParam("keyword") `](#1241-如果删除-common-中-requestparamkeyword-)
      - [1.2.4.2 如果删除 `Provider` 中 `@RequestParam("keyword")`](#1242-如果删除-provider-中-requestparamkeyword)
      - [1.2.4.3 如果删除 `Commin、Provider` 中 `@RequestParam("keyword")`](#1243-如果删除-comminprovider-中-requestparamkeyword)
  - [2. `Hystrix`](#2-hystrix)
    - [2.1 分布式系统面临的问题](#21-分布式系统面临的问题)
    - [2.2 `Hystrix` 介绍](#22-hystrix-介绍)
      - [2.2.1 `Hystrix` 有什么用](#221-hystrix-有什么用)
    - [2.3 服务熔断机制](#23-服务熔断机制)
      - [2.3.1 依赖信息(`provider`)](#231-依赖信息provider)
      - [2.3.2 主启动类(`provider`)](#232-主启动类provider)
      - [2.3.3 ResultEntity(`common`)](#233-resultentitycommon)
      - [2.3.4 `handler` 方法(`provider`)](#234-handler-方法provider)
    - [2.4 服务降级机制](#24-服务降级机制)
      - [2.4.1 `common` 工程: 依赖](#241-common-工程-依赖)
      - [2.4.2 `common` 工程: `FallbackFactory`](#242-common-工程-fallbackfactory)
      - [2.4.3 `common` 工程: `Feign` 接口](#243-common-工程-feign-接口)
      - [2.4.4 `consumer` 工程: `FeignHumanResourceHandler` 和 `application.yml`](#244-consumer-工程-feignhumanresourcehandler-和-applicationyml)
      - [2.4.5 测试 关闭 `provider` 服务, 测试降级](#245-测试-关闭-provider-服务-测试降级)
    - [2.5 `Hystrix` 监控仪表盘](#25-hystrix-监控仪表盘)
      - [2.5.1 `provider` 工程](#251-provider-工程)
      - [2.5.2 监控工程](#252-监控工程)
      - [2.5.3 查看监控数据](#253-查看监控数据)
  - [3. `Zuul`](#3-zuul)
    - [3.1 `Zuul` 简介](#31-zuul-简介)
    - [3.2 创建 `Zuul` 工程](#32-创建-zuul-工程)
    - [3.3  访问测试](#33--访问测试)
      - [3.3.1 初步访问](#331-初步访问)
      - [3.3.2 使用指定地址代替微服务名称](#332-使用指定地址代替微服务名称)
      - [3.3.3 让用户不能通过微服务名称访问](#333-让用户不能通过微服务名称访问)
      - [3.3.4 忽略所有微服务名称](#334-忽略所有微服务名称)
      - [3.3.5 给访问路径添加统一前缀](#335-给访问路径添加统一前缀)
      - [3.3.6 加一个 `context-path`](#336-加一个-context-path)
    - [3.4 `ZuulFilter` 过滤器功能](#34-zuulfilter-过滤器功能)
      - [3.4.1 使用 `ZuulFilter`](#341-使用-zuulfilter)
  - [4 `SpringCloud` 小结](#4-springcloud-小结)
    - [4.1 `SpringBoot` 和 `SpringCloud` 关系](#41-springboot-和-springcloud-关系)
    - [4.2 `SpringCloud` 和 `Dubbo` 对比](#42-springcloud-和-dubbo-对比)
    - [4.3 开发业务功能相关程度](#43-开发业务功能相关程度)
  - [5. 确保 `github` 上项目结构的完整](#5-确保-github-上项目结构的完整)

# 十五 Feign、Hystrix、Zuul

```
git checkout -b 15.0.0_fergn_hystrix_zuul
```



![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660521409650-deb62b3f-fac4-454d-bbb8-da2914275c75.png)

## 1. `Feign`

### 1.1 `Feign` 用法及介绍

#### 1.1.1 `Feign` 介绍

- `feign`是声明式的`web service`客户端，它让微服务之间的调用变得更简单了，类似`controller`调用`service`。
- `Spring Cloud`集成了`Ribbon`和`Eureka`，可在使用`Feign`时提供负载均衡的`http`客户端。

#### 1.1.2 `Feign` 的用法

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660524601756-c5fbd39c-5f14-4ca6-997c-0f6ef0dc05b7.png)

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660524616245-dcb9b3d0-47c0-4dd6-877a-840480cea487.png)

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660524722041-2f7c4a71-4b95-439e-8a33-7595c4b98877.png)



### 1.2 使用 `Fengn` 实战

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660531700636-b1256df1-b11d-4a16-9db8-7d379e475025.png)

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1660532017546-fc0ed3a9-cfe7-4938-8376-9db3e2b3af90.jpeg)



### 1.2.1 `common` 工程

- 导入依赖

```xml
<dependencies>
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
  </dependency>
</dependencies>
  
```

- 创建远程调用方法的接口

```java
package com.atguigu.spring.cloud.api;

import com.atguigu.spring.cloud.entity.Employee;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.RequestMapping;

/**
 * `@FeignClient` 注解表示当前接口和一个 Provider 对应, 注解中 value 属性指定要调用的 Provider 的微服务名称
 *
 * @author chenjianglin
 * @date 2022/8/15 09:00
 */
@FeignClient("atguigu-provider")
public interface EmployeeRemoteService {

    /**
     * 远程调用的接口方法
     * 要求 `@RequestMapping` 注解映射的地址一致
     * 要求方法声明一致
     * 用来获取请求参数、`@RequestParam`、`@PathVariable`、`@RequestBody` 不能省略, 两边一致
     * 
     * @return
     */
    @RequestMapping("/provider/get/employee/remote")
    Employee getEmployeeRemote();
    
}
```



### 1.2.2 `provider` 工程

- `EmployeeHandler`

```java
package com.atguigu.spring.cloud.handler;

import com.atguigu.spring.cloud.entity.Employee;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class EmployeeHandler {

    @RequestMapping("/provider/get/employee/remote")
    public Employee getEmployeeRemote() {
        return new Employee(555, "tom555 ", 555.55);
    }

    /*    @RequestMapping("/provider/get/employee/remote")
    public Employee getEmployeeRemote(HttpServletRequest request) {
        // 获取当前 Web 应用的端口号
        int serverPort = request.getServerPort();
        return new Employee(555, "tom555 " + serverPort, 555.55);
    }*/

}
```



### 1.2.3 新建一个 `consumer` 工程

- `pro09-spring-cloud-feign-consumer`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660530448195-015198dd-1f79-4b10-ac8a-5291119d2f38.png)

- `pom.xml`

```xml
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>com.atguigu.spring.cloud</groupId>
            <artifactId>pro07-spring-cloud-common</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- 这个插件将 SpringBoot 应用打包成一个可执行的 jar 包 -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <executions>
                    <execution>
                        <goals>
                            <goal>repackage</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
```

- 主启动类

```java
package com.atguigu.spring.cloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.openfeign.EnableFeignClients;

/**
 * `@EnableFeignClients` 启用 Feign 客户端功能
 *
 * @author chenjianglin
 * @date 2022/8/15 10:11
 */
@EnableFeignClients
@SpringBootApplication
public class AtguiguMainType {

    public static void main(String[] args) {
        SpringApplication.run(AtguiguMainType.class, args);
    }
    
}
```

- applicatoin.yml

```yaml
server:
  port: 7000
spring:
  application:
    name: atguigu-feign-consumer

eureka:
  client:
    serviceUrl:
      defaultZone: http://localhost:5000/eureka
```



- `FeignHumanResourceHandler.java`

```java
package com.atguigu.spring.cloud.handler;

import com.atguigu.spring.cloud.api.EmployeeRemoteService;
import com.atguigu.spring.cloud.entity.Employee;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

/**
 * @author chenjianglin
 * @date 2022/8/15 10:13
 */
@RestController
public class FeignHumanResourceHandler {

    /**
     * 转配调用远程微服务的接口, 后面向调用本地方法一样直接使用
     */
    @Autowired
    private EmployeeRemoteService employeeRemoteService;

    @RequestMapping("/feign/consumer/get/emp")
    public Employee getEmployeeRemote() {
        return employeeRemoteService.getEmployeeRemote();
    }
    
}
```



### 1.2.4 `Feign` 传参中需要注意的地方

- `FeignHumanResourceHandler` - `consumer`

```java
@RequestMapping("/feign/consumer/search")
public List<Employee> getEmpListRemote(String keyword) {
    return employeeRemoteService.getEmpListRemote(keyword);
}
```

- `EmployeeRemoteService` - `common`

```java
@RequestMapping("/provider/get/emp/list/remote")
List<Employee> getEmpListRemote(@RequestParam("keyword") String keyword);
```

- `EmployeeHandler` - `provider`

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

    private Logger logger = LoggerFactory.getLogger(EmployeeHandler.class);
    
    @RequestMapping("/provider/get/emp/list/remote")
    public List<Employee> getEmpListRemote(@RequestParam("keyword") String keyword) {
        
        logger.info("keyword=" + keyword);
        
        List<Employee> empList = new ArrayList<>();
        empList.add(new Employee(33, "empName33", 333.33));
        empList.add(new Employee(44, "empName44", 444.44));
        empList.add(new Employee(55, "empName55", 555.55));
        
        return empList;
    }
```

- 访问

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660535154104-9cf73404-17be-4e3a-9931-4c97ccc63035.png)

- 等待一会就可以了, 服务注册发现需要一点时间

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660534872334-604fb4cf-c39a-4e39-bc84-7b11c709b3c1.png)



##### 1.2.4.1 如果删除 `Common` 中 `@RequestParam("keyword") `

```java
@RequestMapping("/provider/get/emp/list/remote")
List<Employee> getEmpListRemote(String keyword);
```

- 报错信息:

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660535663703-6b7adec8-c00c-4d72-ac7e-6665bcbe7f0c.png)

- 一个 500; 一个400

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1660536644061-d45d1aee-7058-455a-9b59-4e4b1efd99f2.jpeg)

- 400 `provider` 的报错信息: 参数问题

  - ![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660536227622-9e8dfe61-d71f-4e8b-bb58-af7fc0cd56e2.png)

- 500

  - ![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660536516800-2b9e2acf-450c-4ea6-acb1-9d6426c87fc2.png)



##### 1.2.4.2 如果删除 `Provider` 中 `@RequestParam("keyword")`

```java
    @RequestMapping("/provider/get/emp/list/remote")
    public List<Employee> getEmpListRemote(String keyword) {

        logger.info("keyword=" + keyword);

        List<Employee> empList = new ArrayList<>();
        empList.add(new Employee(33, "empName33", 333.33));
        empList.add(new Employee(44, "empName44", 444.44));
        empList.add(new Employee(55, "empName55", 555.55));

        return empList;
    }
```

- 访问成功

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660561304169-a795d4bc-42e2-408b-a468-c141895d0339.png)



##### 1.2.4.3 如果删除 `Commin、Provider` 中 `@RequestParam("keyword")`

- 参数获取失败为 `null`


## 2. `Hystrix`

### 2.1 分布式系统面临的问题

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660561731485-3a38b969-c81a-4685-bf41-a69c582caa45.png)



- 在微服务架构体系下, 服务间调用错综复杂, 交织成一张大网
- 如果其中某个节点突然无法正常工作, 则访问它的众多服务都会被卡住, 进而有更多服务被卡住, 系统中的线程、CPU、内存等资源有可能被迅速耗尽、最终整个服务体系崩溃
- 我们称这样的现象叫`**服务雪崩**`
- CAP: CAP 三个里面不能同时都满足

  - C 一致性
  - A 可用性
  - **P 分区容错性**



### 2.2 `Hystrix` 介绍

- `Hystrix` 是一个用于处理分布式系统的延迟和容错的开源库, 在分布式系统里, 许多依赖不可避免的会调用失败, 比如超时、异常等, `Hystriy` 能够保证在一个依赖出问题的情况下, 不会导致整体服务失败, 避免级联故障, 以提高分布式系统的弹性
- "断路器" 本身是一种开关装置, 当某服务单元发生故障之后, 通过断路器的故障检测（类似于熔断保险丝）, 向调用方法返回一个符合预期的、可处理的备选响应（`FallBack`）, 而不是长时间的等待或者抛出调用无法处理的异常, 这样就保证了服务调用方的线程不会被长时间、不必要地占用, 从而避免故障在分布式系统中的蔓延, 乃至雪崩

#### 2.2.1 `Hystrix` 有什么用

`Hystrix`能够提供服务降级、服务熔断、服务限流、接近实时的监控等方面的功能



### 2.3 服务熔断机制

- 熔断机制是应对雪崩效应的一种微服务链路保护机制
- 当扇出链路的某个微服务不可以或者响应时间太长时, 会进行服务的降级、进而熔断该节点微服务的调用, 快速响应错误信息。

- 当检测到该节点微服务调用响应正常后恢复调用链路
  - 在 `SpringCloud` 框架里熔断机制通过 `Hystrix` 实现
  - `Hystrix` 会监控微服务间调用的状况, 当失败的调用到一定阈值, 缺省是 5 秒内 20 次调用失败就会启动熔断机制

- 熔断机制的注解是 `@HystrixCommand`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660564449594-926188ba-b098-4fa9-be4d-9af11427fbe8.png)



#### 2.3.1 依赖信息(`provider`)

```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-netflix-hystrix</artifactId>
</dependency>
```



#### 2.3.2 主启动类(`provider`)

```java
package com.atguigu.spring.cloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.circuitbreaker.EnableCircuitBreaker;

/**
 * ## 1.下面两个注解功能大致相同:
 * ### 1.1 @EnableDiscoveryClient
 * 启用发现服务功能, 不局限于 Eureka 注册中心
 * ### 1.2 @EnableEurekaClient
 * 启用 Eureka 客户端功能, 必须是 Eureka 注册中心
 * 
 * `@EnableCircuitBreaker` 注解开启断路器功能
 */
@EnableCircuitBreaker
@SpringBootApplication
public class AtguiguMainType {

    public static void main(String[] args) {
        SpringApplication.run(AtguiguMainType.class, args);
    }

}
```



#### 2.3.3 ResultEntity(`common`)

```java
package com.atguigu.spring.cloud.util;

/**
 * 整个项目统一使用这个类型作为 Ajax 请求或远程方法调用返回响应的数据格式
 * 
 * @author chenjianglin
 * @date 2022/8/16 10:14
 */
public class ResultEntity<T> {
    
    private String result;
    private String message;
    private T data;

    public ResultEntity() {

    }

    public ResultEntity(String result, String message, T data) {
        super();
        this.result = result;
        this.message = message;
        this.data = data;
    }

    public static final String SUCCESS = "SUCCESS";
    public static final String FAILED = "FAILED";
    public static final String NO_MESSAGE = "NO_MESSAGE";
    public static final String NO_DATA = "NO_DATA";

    /**
     * 操作成功, 不需要返回数据
     * 
     * @return
     */
    public static ResultEntity<String> successWithoutData() {
        return new ResultEntity<String>(SUCCESS, NO_MESSAGE, NO_DATA);
    }

    /**
     * 操作成功, 需要返回数据
     * 
     * @param data
     * @param <E>
     * @return
     */
    public static <E> ResultEntity<E> successWithData(E data) {
        return new ResultEntity<>(SUCCESS, NO_MESSAGE, data);
    }

    /**
     * 操作失败, 返回错误数据
     * 
     * @param message
     * @param <E>
     * @return
     */
    public static <E> ResultEntity<E> failed(String message) {
        return new ResultEntity<>(FAILED, message, null);
    }

    @Override
    public String toString() {
        return "ResultEntity{" +
                "result='" + result + '\'' +
                ", message='" + message + '\'' +
                ", data=" + data +
                '}';
    }

    public String getResult() {
        return result;
    }

    public void setResult(String result) {
        this.result = result;
    }

    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }

    public T getData() {
        return data;
    }

    public void setData(T data) {
        this.data = data;
    }
    
}
```



#### 2.3.4 `handler` 方法(`provider`)

```java
/**
 * `@HystrixCommand` 注解通过 fallbackMethod 属性指定断路情况下要调用的备份方法
 * `@HystrixCommand` 注解指定当前方法出问题时调用的备份方法（使用 fallbackMethod 属性指定）
 *
 * @param signal
 * @return
 */
@HystrixCommand(fallbackMethod="getEmpWithCircuitBreakerBackup")
@RequestMapping("/provider/get/emp/with/circuit/breaker")
public ResultEntity<Employee> getEmpWithCircuitBreaker(@RequestParam("signal") String signal) throws InterruptedException {

    if("quick-bang".equals(signal)) {
        throw new RuntimeException();
    }

    if("slow-bang".equals(signal)) {
        Thread.sleep(5000);
    }

    return ResultEntity.successWithData(new Employee(666, "empName666", 666.66));
}

public ResultEntity<Employee> getEmpWithCircuitBreakerBackup(@RequestParam("signal") String signal) {
    return ResultEntity.failed("方法执行出现问题, 执行断路 signal: " + signal);
}
```

- 正常 `127.0.0.1:1000/provider/get/emp/with/circuit/breaker?signal=22`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660625534881-47a37806-d2b6-4816-b60a-b4b4034d57c1.png)

- 异常 `127.0.0.1:1000/provider/get/emp/with/circuit/breaker?signal=quick-bang`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660625606875-ecd42c01-5334-4432-8c54-d7aeb0842f8e.png)

- 超时`127.0.0.1:1000/provider/get/emp/with/circuit/breaker?signal=slow-bang`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660625824498-ca3dca15-dfed-4c23-84e5-8202483cba0b.png)



### 2.4 服务降级机制

- 服务降级处理是在客户端（`Consumer` 端）实现完成的, 与服务端（`Provider` 端）没有关系
- 当某个 `Consumer` 访问一个 `Provider` 却迟迟等不到响应时执行预先设定好的一个解决方案, 而不是一直等待

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1660627763409-40cc9257-29c4-4a4b-8d43-50efad8d2261.jpeg)



#### 2.4.1 `common` 工程: 依赖

```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-netflix-hystrix</artifactId>
</dependency>
```



#### 2.4.2 `common` 工程: `FallbackFactory`

- 请注意自动扫描包的规则
- 比如: `feign-consumer` 工程需要使用 `MyFallBackFactory`,

  - 那么 `MyFallBackFactory` 应该在 `feign-consumer` 工程的主启动类所在包或它的子包下
  - 简单来说: 哪个工程用这个类, 哪个工程必须想办法扫描到这个类

```java
package com.atguigu.spring.cloud.factory;

import com.atguigu.spring.cloud.api.EmployeeRemoteService;
import com.atguigu.spring.cloud.entity.Employee;
import com.atguigu.spring.cloud.util.ResultEntity;
import feign.hystrix.FallbackFactory;
import org.springframework.stereotype.Component;

import java.util.List;

/**
 * 实现 Consumer 端服务降级功能
 * 实现 FallbackFactory 接口时要传入 @FeignClient 接口类型
 * 在 create() 方法中返回 @FeignClient 注解标记的接口类型对象, 当 Provider 调用失败后, 会执行这个对象的对应方法
 * 这个类必须使用 @Component 注解将当前的对象加入 IOC 容器, 当然当前类必须能够被扫描到
 *
 * @author chenjianglin
 * @date 2022/8/16 13:41
 */
@Component
public class MyFallBackFactory implements FallbackFactory<EmployeeRemoteService> {
    // cause 对象是失败原因对于的异常对象
    @Override
    public EmployeeRemoteService create(Throwable cause) {
        return new EmployeeRemoteService() {

            @Override
            public Employee getEmployeeRemote() {
                return null;
            }

            @Override
            public List<Employee> getEmpListRemote(String keyword) {
                return null;
            }

            @Override
            public ResultEntity<Employee> getEmpWithCircuitBreaker(String signal) {
                return ResultEntity.failed("降级机制生效: " + cause.getMessage());
            }
        };
    }
}
```



- `EmployeeRemoteService` 追加 `getEmpWithCircuitBreaker`

```java
package com.atguigu.spring.cloud.api;

import com.atguigu.spring.cloud.entity.Employee;
import com.atguigu.spring.cloud.util.ResultEntity;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;

import java.util.List;

/**
 * `@FeignClient` 注解表示当前接口和一个 Provider 对应, 注解中 value 属性指定要调用的 Provider 的微服务名称
 *
 * @author chenjianglin
 * @date 2022/8/15 09:00
 */
@FeignClient("atguigu-provider")
public interface EmployeeRemoteService {

    /**
     * 远程调用的接口方法
     * 要求 `@RequestMapping` 注解映射的地址一致
     * 要求方法声明一致
     * 用来获取请求参数、`@RequestParam`、`@PathVariable`、`@RequestBody` 不能省略, 两边一致
     *
     * @return
     */
    @RequestMapping("/provider/get/employee/remote")
    Employee getEmployeeRemote();

    @RequestMapping("/provider/get/emp/list/remote")
    List<Employee> getEmpListRemote(@RequestParam("keyword") String keyword);

    @RequestMapping("/provider/get/emp/with/circuit/breaker")
    ResultEntity<Employee> getEmpWithCircuitBreaker(@RequestParam("signal") String signal);

}
```



#### 2.4.3 `common` 工程: `Feign` 接口

- 在 `@FeignClient` 注解中增加 `fallbackFactory` 属性

```java
package com.atguigu.spring.cloud.api;

import com.atguigu.spring.cloud.entity.Employee;
import com.atguigu.spring.cloud.factory.MyFallBackFactory;
import com.atguigu.spring.cloud.util.ResultEntity;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;

import java.util.List;

/**
 * `@FeignClient` 注解表示当前接口和一个 Provider 对应, 
 *      注解中 value 属性指定要调用的 Provider 的微服务名称
 *      注解中 fallbackFactory 属性指定 Provider 不可用时提供备用方案的工厂类型
 * @author chenjianglin
 * @date 2022/8/15 09:00
 */
@FeignClient(value = "atguigu-provider", fallbackFactory = MyFallBackFactory.class)
public interface EmployeeRemoteService {

    /**
     * 远程调用的接口方法
     * 要求 `@RequestMapping` 注解映射的地址一致
     * 要求方法声明一致
     * 用来获取请求参数、`@RequestParam`、`@PathVariable`、`@RequestBody` 不能省略, 两边一致
     *
     * @return
     */
    @RequestMapping("/provider/get/employee/remote")
    Employee getEmployeeRemote();

    @RequestMapping("/provider/get/emp/list/remote")
    List<Employee> getEmpListRemote(@RequestParam("keyword") String keyword);

    @RequestMapping("/provider/get/emp/with/circuit/breaker")
    ResultEntity<Employee> getEmpWithCircuitBreaker(@RequestParam("signal") String signal);

}
```



#### 2.4.4 `consumer` 工程: `FeignHumanResourceHandler` 和 `application.yml`

```java
package com.atguigu.spring.cloud.handler;

import com.atguigu.spring.cloud.api.EmployeeRemoteService;
import com.atguigu.spring.cloud.entity.Employee;
import com.atguigu.spring.cloud.util.ResultEntity;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

/**
 * @author chenjianglin
 * @date 2022/8/15 10:13
 */
@RestController
public class FeignHumanResourceHandler {

    /**
     * 转配调用远程微服务的接口, 后面向调用本地方法一样直接使用
     */
    @Autowired
    private EmployeeRemoteService employeeRemoteService;

    @RequestMapping("/feign/consumer/get/emp")
    public Employee getEmployeeRemote() {
        return employeeRemoteService.getEmployeeRemote();
    }

    @RequestMapping("/feign/consumer/search")
    public List<Employee> getEmpListRemote(String keyword) {
        return employeeRemoteService.getEmpListRemote(keyword);
    }

    @RequestMapping("/feign/consumer/test/fallback")
    public ResultEntity<Employee> testFallBack(@RequestParam("signal") String signal) {
        return employeeRemoteService.getEmpWithCircuitBreaker(signal);
    }

}
feign:
  hystrix:
    enabled: true
```



#### 2.4.5 测试 关闭 `provider` 服务, 测试降级

- 访问: `127.0.0.1:7000/feign/consumer/test/fallback?signal=111`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660631164708-77884776-8b3a-424b-9494-349a5e1ab28b.png)

```plain
{"result":"FAILED","message":"降级机制生效: 拒绝连接 (Connection refused) executing GET http://atguigu-provider/provider/get/emp/with/circuit/breaker?signal=111","data":null}
```



### 2.5 `Hystrix` 监控仪表盘

#### 2.5.1 `provider` 工程

- 依赖

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

- 配置

```yaml
management:
  endpoints:
    web:
      exposure: 
        include: hystrix.stream
```



#### 2.5.2 监控工程

- `pro11-spring-cloud-dashboard`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660654459477-1a131f37-2799-4f5b-88c6-463a220460aa.png)

- 依赖

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-boot-starter-netflix-hystrix-dashboard</artifactId>
    </dependency>
</dependencies>

<build>
    <plugins>
        <!-- 这个插件将 SpringBoot 应用打包成一个可执行的 jar 包 -->
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <executions>
                <execution>
                    <goals>
                        <goal>repackage</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

- 启动 `Hystrix` 仪表盘功能

```java
package com.atguigu.spring.cloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.hystrix.dashboard.EnableHystrixDashboard;

/**
 * `@EnableHystrixDashboard` 启动 Hystrix 仪表盘功能
 * @author chenjianglin
 * @date 2022/8/16 20:56
 */
@EnableHystrixDashboard
@SpringBootApplication
public class AtguiguMainType {

    public static void main(String[] args) {
        SpringApplication.run(AtguiguMainType.class, args);
    }

}
```

- 配置

```yaml
server:
  port: 8000
spring:
  application:
    name: atguigu-dashboard
```



#### 2.5.3 查看监控数据

- 直接查看监控数据本身

  - `http://localhost:1000/actuator/hystrix.stream`

    - 说明1: `http://localhost:1000 `访问的是被监控的 `provider` 工程
    - 说明2: `/actuator/hystrix.stream` 是固定格式
    - 说明3: 如果从 `provider` 启动开始它的方法没有被访问过, 那么显示的数据只有 "`ping`:", 要实际访问一个带熔断功能的方法才会有实际数据

  - \1. 访问 `127.0.0.1:1000/provider/get/emp/with/circuit/breaker?signal=111`
  - \2. 访问 `http://localhost:1000/actuator/hystrix.stream`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660662097985-0e5d2175-380f-4d58-a707-f9cd8aac4f90.png)



- 通过仪表盘工程访问监控数据

  - 第一步: 打开仪表盘工程的首页

    - `http://localhost:8000/hystrix`

  - 第二步: 填入获取监控数据的地址（上面直接查看时使用的地址）

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660659016012-0d10a04b-0f1c-41e5-8320-8e95b4956896.png)

- 填入 `http://localhost:1000/actuator/hystrix.stream`
- 点击按钮 `Monitor Stream`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660662233486-d2f2c084-a767-4ea7-8adb-dcf4a957cbbc.png)


## 3. `Zuul`

### 3.1 `Zuul` 简介

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1660663306035-7eae08af-14ce-4c78-b44c-fb581629896d.jpeg)



- 不同的微服务一般不同的网络地址, 而外部的客户端可能需要调用多个服务接口才能完成一个业务需求

  - 比如一个电影购票的手机 App, 可能会调用电影分类微服务, 用户微服务， 支付微服务等
  - 如果客户端直接和微服务进行通信, 会存在以下问题

1. 客户端会多次请求不同微服务, 增加客户端的复杂性
2. 存在跨域请求, 在一定场景下处理相对复杂
3. 认证复杂, 每一个服务都需要独立认证
4. 难以重构, 随着项目的迭代, 可能需要重新划分微服务, 如果客户端直接和微服务通信, 那么重构会难以实施
5. 某些微服务可能使用了其他协议, 直接访问有一定困难



- `Zull` 包含了对请求的**路由**和**过滤**两个最主要的功能

  - 路由功能: 负责对外部请求转发到具体的微服务实例上, 是实现外部访问统一入口的基础
  - 过滤器功能: 负责对请求的处理过程进行干预, 是实现请求校验、服务聚合等功能的基础

- `Zull` 和 `Eureka` 进行整合, 将 `Zull` 自身注册为 `Eureka` 服务治理下的应用, 同时从 `Eureka` 中获取其他微服务的信息, 也既以后的访问微服务都是通过 `Zuul` 跳转后获得
- 总的来说, `Zuul` 提供了**代理**、**路由**和**过滤**的功能

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1660667792171-a0bc9bac-7b22-47d4-90ca-38f47e2a53c8.jpeg)



### 3.2 创建 `Zuul` 工程

- pro12-spring-cloud-zuul

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660671114942-541d1af9-d9ba-4c64-bad5-c5f715c09c7e.png)

- 依赖

```xml
<dependencies>
  <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
  </dependency>
  <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-starter-netflix-zuul</artifactId>
  </dependency>
</dependencies>

<build>
    <plugins>
        <!-- 这个插件将 SpringBoot 应用打包成一个可执行的 jar 包 -->
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <executions>
                <execution>
                    <goals>
                        <goal>repackage</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

- 配置

```yaml
server:
  port: 9000
  
spring:
  application:
    name: zuul-gateway

eureka:
  client:
    serviceUrl:
      defaultZone: http://localhost:5000/eureka
```

- 主启动类

```java
package com.atguigu.spring.cloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.zuul.EnableZuulProxy;

/**
 * `@EnableZuulProxy` 启用 Zuul 代理功能
 * 
 * @author chenjianglin
 * @date 2022/8/17 02:03
 */
@EnableZuulProxy
@SpringBootApplication
public class AtguiguMainType {

    public static void main(String[] args) {
        SpringApplication.run(AtguiguMainType.class, args);
    }

}
```



### 3.3  访问测试

#### 3.3.1 初步访问

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660674029660-1d0d6ed0-298d-405b-aa23-82b87258242c.png)

- 此时: 通过 Zuul 可以访问, 也可以不经过 Zuul 直接访问目标微服务

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660675051733-6129a903-1ca1-44eb-9e7f-4d8659c220d1.png)



#### 3.3.2 使用指定地址代替微服务名称

- 配置

```yaml
zuul:
  routes:
    # 自定义路由规则的名称, 在底层的数据结构中是 Map 的键
    employee:
      # 目标微服务名称, ZuulRoute 类型的一个属性
      service-id: atguigu-feign-consumer
      # 用来代替目标微服务名称的路径
      # /** 表示匹配多层路径, 如果没有加 /**, 则不能匹配后续的多层路径了
      path: /zuul-emp/**
```

- 效果: 使用微服务名称和新配置的地址都可以访问

  - `http://localhost:9000/atguigu-feign-consumer/feign/consumer/get/emp`
  - `http://localhost:9000/zuul-emp/feign/consumer/get/emp`



#### 3.3.3 让用户不能通过微服务名称访问

- 配置

```yaml
zuul:
  ignored-services:
    -atguigu-feign-consumer
```



#### 3.3.4 忽略所有微服务名称

```yaml
zuul:
  # 忽略所有微服务名称
  ignored-services: '*'
```



#### 3.3.5 给访问路径添加统一前缀

```yaml
zuul:
  # 给访问路径添加统一前缀
  prefix: /atguigu
```

- `http://localhost:9000/atguigu/zuul-emp/feign/consumer/get/emp`

#### 3.3.6 加一个 `context-path`

```yaml
server:
  servlet:
    context-path: /xigua
```

- `http://localhost:9000/xigua/atguigu/zuul-emp/feign/consumer/get/emp`



### 3.4 `ZuulFilter` 过滤器功能

- 扩展

  - 转发只允许在一个 Web 应用内部
  - 重定向允许所有



#### 3.4.1 使用 `ZuulFilter`

```java
package com.atguigu.spring.cloud.filter;

import com.netflix.zuul.ZuulFilter;
import com.netflix.zuul.context.RequestContext;
import com.netflix.zuul.exception.ZuulException;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import javax.servlet.http.HttpServletRequest;

/**
 * @author chenjianglin
 * @date 2022/8/17 10:13
 */
@Component
public class MyZuulFilter extends ZuulFilter {

    Logger logger = LoggerFactory.getLogger(MyZuulFilter.class);

    @Override
    public String filterType() {
        // 返回当前过滤器的类型, 决定当前过滤器在什么时候执行
        // pre 表示在目标微服务前执行
        return "pre";
    }

    @Override
    public int filterOrder() {
        return 0;
    }

    /**
     * 判断当前请求是否要进行过滤
     * - 要过滤: 继续执行 run() 方法
     * - 不过滤: 直接放行
     *
     * @return
     */
    @Override
    public boolean shouldFilter() {
        // 获取 RequestContext 对象
        RequestContext requestContext = RequestContext.getCurrentContext();

        // 获取 Request 对象
        HttpServletRequest request = requestContext.getRequest();

        // 判断当前请求参数是否为 signal=hello
        String parameter = request.getParameter("signal");

        return "hello".equals(parameter);
    }

    @Override
    public Object run() throws ZuulException {

        logger.info("当前请求要进行过滤, run() 方法执行了");

        // Current implementation ignores it.
        // 当前实现会忽略这个方法的返回值, 所以返回 null, 不做特殊处理
        return null;
    }
}
```

- 测试: `http://localhost:9000/xigua/atguigu/zuul-emp/feign/consumer/test/fallback?signal=hello`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660703073505-0cbaaaee-bcd7-4b6d-ab4c-289dd2b9f092.png)

## 4 `SpringCloud` 小结

### 4.1 `SpringBoot` 和 `SpringCloud` 关系

- `SpringBoot` 是基础
- `SpringCloud` 要基于 `SpringBoot` 开发



### 4.2 `SpringCloud` 和 `Dubbo` 对比

- 核心

  - `Dubbo` 底层基于 `RPC`
  - `SpringCloud` 底层基于 `RestFul`, 也可以说是基于 `HTTP`

- 其他区别

  - `SpringCloud` 相对于 `Dubbo` 功能更全面
  - `SpringCloud` 是一个一站式解决方案
  - `SpringCloud` 能够天然的基于 `Spring` 全家桶开发



### 4.3 开发业务功能相关程度

| `Eureka`  | ※※※※※ |
| --------- | ----- |
| `Rubbon`  | ※※※   |
| `Feign`   | ※※※※※ |
| `Hystrix` | ※※※   |
| `Zuul`    | ※※※※※ |

- [十五 Feign、Hystrix、Zuul](#十五-feignhystrixzuul)
  - [1. `Feign`](#1-feign)
    - [1.1 `Feign` 用法及介绍](#11-feign-用法及介绍)
      - [1.1.1 `Feign` 介绍](#111-feign-介绍)
      - [1.1.2 `Feign` 的用法](#112-feign-的用法)
    - [1.2 使用 `Fengn` 实战](#12-使用-fengn-实战)
    - [1.2.1 `common` 工程](#121-common-工程)
    - [1.2.2 `provider` 工程](#122-provider-工程)
    - [1.2.3 新建一个 `consumer` 工程](#123-新建一个-consumer-工程)
    - [1.2.4 `Feign` 传参中需要注意的地方](#124-feign-传参中需要注意的地方)
        - [1.2.4.1 如果删除 `Common` 中 `@RequestParam("keyword") `](#1241-如果删除-common-中-requestparamkeyword-)
        - [1.2.4.2 如果删除 `Provider` 中 `@RequestParam("keyword")`](#1242-如果删除-provider-中-requestparamkeyword)
        - [1.2.4.3 如果删除 `Commin、Provider` 中 `@RequestParam("keyword")`](#1243-如果删除-comminprovider-中-requestparamkeyword)
  - [2. `Hystrix`](#2-hystrix)
    - [2.1 分布式系统面临的问题](#21-分布式系统面临的问题)
    - [2.2 `Hystrix` 介绍](#22-hystrix-介绍)
      - [2.2.1 `Hystrix` 有什么用](#221-hystrix-有什么用)
    - [2.3 服务熔断机制](#23-服务熔断机制)
      - [2.3.1 依赖信息(`provider`)](#231-依赖信息provider)
      - [2.3.2 主启动类(`provider`)](#232-主启动类provider)
      - [2.3.3 ResultEntity(`common`)](#233-resultentitycommon)
      - [2.3.4 `handler` 方法(`provider`)](#234-handler-方法provider)
    - [2.4 服务降级机制](#24-服务降级机制)
      - [2.4.1 `common` 工程: 依赖](#241-common-工程-依赖)
      - [2.4.2 `common` 工程: `FallbackFactory`](#242-common-工程-fallbackfactory)
      - [2.4.3 `common` 工程: `Feign` 接口](#243-common-工程-feign-接口)
      - [2.4.4 `consumer` 工程: `FeignHumanResourceHandler` 和 `application.yml`](#244-consumer-工程-feignhumanresourcehandler-和-applicationyml)
      - [2.4.5 测试 关闭 `provider` 服务, 测试降级](#245-测试-关闭-provider-服务-测试降级)
    - [2.5 `Hystrix` 监控仪表盘](#25-hystrix-监控仪表盘)
      - [2.5.1 `provider` 工程](#251-provider-工程)
      - [2.5.2 监控工程](#252-监控工程)
      - [2.5.3 查看监控数据](#253-查看监控数据)
  - [3. `Zuul`](#3-zuul)
    - [3.1 `Zuul` 简介](#31-zuul-简介)
    - [3.2 创建 `Zuul` 工程](#32-创建-zuul-工程)
    - [3.3  访问测试](#33--访问测试)
      - [3.3.1 初步访问](#331-初步访问)
      - [3.3.2 使用指定地址代替微服务名称](#332-使用指定地址代替微服务名称)
      - [3.3.3 让用户不能通过微服务名称访问](#333-让用户不能通过微服务名称访问)
      - [3.3.4 忽略所有微服务名称](#334-忽略所有微服务名称)
      - [3.3.5 给访问路径添加统一前缀](#335-给访问路径添加统一前缀)
      - [3.3.6 加一个 `context-path`](#336-加一个-context-path)
    - [3.4 `ZuulFilter` 过滤器功能](#34-zuulfilter-过滤器功能)
      - [3.4.1 使用 `ZuulFilter`](#341-使用-zuulfilter)
  - [4 `SpringCloud` 小结](#4-springcloud-小结)
    - [4.1 `SpringBoot` 和 `SpringCloud` 关系](#41-springboot-和-springcloud-关系)
    - [4.2 `SpringCloud` 和 `Dubbo` 对比](#42-springcloud-和-dubbo-对比)
    - [4.3 开发业务功能相关程度](#43-开发业务功能相关程度)

# 十五 Feign、Hystrix、Zuul

```
git checkout -b 15.0.0_fergn_hystrix_zuul
```



![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660521409650-deb62b3f-fac4-454d-bbb8-da2914275c75.png)

## 1. `Feign` 

### 1.1 `Feign` 用法及介绍

#### 1.1.1 `Feign` 介绍

- `feign`是声明式的`web service`客户端，它让微服务之间的调用变得更简单了，类似`controller`调用`service`。
- `Spring Cloud`集成了`Ribbon`和`Eureka`，可在使用`Feign`时提供负载均衡的`http`客户端。

#### 1.1.2 `Feign` 的用法

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660524601756-c5fbd39c-5f14-4ca6-997c-0f6ef0dc05b7.png)

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660524616245-dcb9b3d0-47c0-4dd6-877a-840480cea487.png)

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660524722041-2f7c4a71-4b95-439e-8a33-7595c4b98877.png)



### 1.2 使用 `Fengn` 实战

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660531700636-b1256df1-b11d-4a16-9db8-7d379e475025.png)

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1660532017546-fc0ed3a9-cfe7-4938-8376-9db3e2b3af90.jpeg)



### 1.2.1 `common` 工程

- 导入依赖

```xml
<dependencies>
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
  </dependency>
</dependencies>
  
```

- 创建远程调用方法的接口

```java
package com.atguigu.spring.cloud.api;

import com.atguigu.spring.cloud.entity.Employee;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.RequestMapping;

/**
 * `@FeignClient` 注解表示当前接口和一个 Provider 对应, 注解中 value 属性指定要调用的 Provider 的微服务名称
 *
 * @author chenjianglin
 * @date 2022/8/15 09:00
 */
@FeignClient("atguigu-provider")
public interface EmployeeRemoteService {

    /**
     * 远程调用的接口方法
     * 要求 `@RequestMapping` 注解映射的地址一致
     * 要求方法声明一致
     * 用来获取请求参数、`@RequestParam`、`@PathVariable`、`@RequestBody` 不能省略, 两边一致
     * 
     * @return
     */
    @RequestMapping("/provider/get/employee/remote")
    Employee getEmployeeRemote();
    
}
```



### 1.2.2 `provider` 工程

- `EmployeeHandler`

```java
package com.atguigu.spring.cloud.handler;

import com.atguigu.spring.cloud.entity.Employee;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class EmployeeHandler {

    @RequestMapping("/provider/get/employee/remote")
    public Employee getEmployeeRemote() {
        return new Employee(555, "tom555 ", 555.55);
    }

    /*    @RequestMapping("/provider/get/employee/remote")
    public Employee getEmployeeRemote(HttpServletRequest request) {
        // 获取当前 Web 应用的端口号
        int serverPort = request.getServerPort();
        return new Employee(555, "tom555 " + serverPort, 555.55);
    }*/

}
```



### 1.2.3 新建一个 `consumer` 工程

- `pro09-spring-cloud-feign-consumer`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660530448195-015198dd-1f79-4b10-ac8a-5291119d2f38.png)

- `pom.xml`

```xml
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>com.atguigu.spring.cloud</groupId>
            <artifactId>pro07-spring-cloud-common</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- 这个插件将 SpringBoot 应用打包成一个可执行的 jar 包 -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <executions>
                    <execution>
                        <goals>
                            <goal>repackage</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
```

- 主启动类

```java
package com.atguigu.spring.cloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.openfeign.EnableFeignClients;

/**
 * `@EnableFeignClients` 启用 Feign 客户端功能
 *
 * @author chenjianglin
 * @date 2022/8/15 10:11
 */
@EnableFeignClients
@SpringBootApplication
public class AtguiguMainType {

    public static void main(String[] args) {
        SpringApplication.run(AtguiguMainType.class, args);
    }
    
}
```

- applicatoin.yml

```yaml
server:
  port: 7000
spring:
  application:
    name: atguigu-feign-consumer

eureka:
  client:
    serviceUrl:
      defaultZone: http://localhost:5000/eureka
```



- `FeignHumanResourceHandler.java`

```java
package com.atguigu.spring.cloud.handler;

import com.atguigu.spring.cloud.api.EmployeeRemoteService;
import com.atguigu.spring.cloud.entity.Employee;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

/**
 * @author chenjianglin
 * @date 2022/8/15 10:13
 */
@RestController
public class FeignHumanResourceHandler {

    /**
     * 转配调用远程微服务的接口, 后面向调用本地方法一样直接使用
     */
    @Autowired
    private EmployeeRemoteService employeeRemoteService;

    @RequestMapping("/feign/consumer/get/emp")
    public Employee getEmployeeRemote() {
        return employeeRemoteService.getEmployeeRemote();
    }
    
}
```



### 1.2.4 `Feign` 传参中需要注意的地方

- `FeignHumanResourceHandler` - `consumer`

```java
@RequestMapping("/feign/consumer/search")
public List<Employee> getEmpListRemote(String keyword) {
    return employeeRemoteService.getEmpListRemote(keyword);
}
```

- `EmployeeRemoteService` - `common`

```java
@RequestMapping("/provider/get/emp/list/remote")
List<Employee> getEmpListRemote(@RequestParam("keyword") String keyword);
```

- `EmployeeHandler` - `provider`

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

    private Logger logger = LoggerFactory.getLogger(EmployeeHandler.class);
    
    @RequestMapping("/provider/get/emp/list/remote")
    public List<Employee> getEmpListRemote(@RequestParam("keyword") String keyword) {
        
        logger.info("keyword=" + keyword);
        
        List<Employee> empList = new ArrayList<>();
        empList.add(new Employee(33, "empName33", 333.33));
        empList.add(new Employee(44, "empName44", 444.44));
        empList.add(new Employee(55, "empName55", 555.55));
        
        return empList;
    }
```

- 访问

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660535154104-9cf73404-17be-4e3a-9931-4c97ccc63035.png)

- 等待一会就可以了, 服务注册发现需要一点时间

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660534872334-604fb4cf-c39a-4e39-bc84-7b11c709b3c1.png)



##### 1.2.4.1 如果删除 `Common` 中 `@RequestParam("keyword") `

```java
@RequestMapping("/provider/get/emp/list/remote")
List<Employee> getEmpListRemote(String keyword);
```

- 报错信息: 

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660535663703-6b7adec8-c00c-4d72-ac7e-6665bcbe7f0c.png)

- 一个 500; 一个400

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1660536644061-d45d1aee-7058-455a-9b59-4e4b1efd99f2.jpeg)

- 400 `provider` 的报错信息: 参数问题

  - ![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660536227622-9e8dfe61-d71f-4e8b-bb58-af7fc0cd56e2.png)

- 500 

  - ![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660536516800-2b9e2acf-450c-4ea6-acb1-9d6426c87fc2.png)



##### 1.2.4.2 如果删除 `Provider` 中 `@RequestParam("keyword")`

```java
    @RequestMapping("/provider/get/emp/list/remote")
    public List<Employee> getEmpListRemote(String keyword) {

        logger.info("keyword=" + keyword);

        List<Employee> empList = new ArrayList<>();
        empList.add(new Employee(33, "empName33", 333.33));
        empList.add(new Employee(44, "empName44", 444.44));
        empList.add(new Employee(55, "empName55", 555.55));

        return empList;
    }
```

- 访问成功

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660561304169-a795d4bc-42e2-408b-a468-c141895d0339.png)



##### 1.2.4.3 如果删除 `Commin、Provider` 中 `@RequestParam("keyword")`

- 参数获取失败为 `null`


## 2. `Hystrix`

### 2.1 分布式系统面临的问题

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660561731485-3a38b969-c81a-4685-bf41-a69c582caa45.png)



- 在微服务架构体系下, 服务间调用错综复杂, 交织成一张大网
- 如果其中某个节点突然无法正常工作, 则访问它的众多服务都会被卡住, 进而有更多服务被卡住, 系统中的线程、CPU、内存等资源有可能被迅速耗尽、最终整个服务体系崩溃
- 我们称这样的现象叫`**服务雪崩**`
- CAP: CAP 三个里面不能同时都满足

  - C 一致性
  - A 可用性
  - **P 分区容错性**



### 2.2 `Hystrix` 介绍

- `Hystrix` 是一个用于处理分布式系统的延迟和容错的开源库, 在分布式系统里, 许多依赖不可避免的会调用失败, 比如超时、异常等, `Hystriy` 能够保证在一个依赖出问题的情况下, 不会导致整体服务失败, 避免级联故障, 以提高分布式系统的弹性
- "断路器" 本身是一种开关装置, 当某服务单元发生故障之后, 通过断路器的故障检测（类似于熔断保险丝）, 向调用方法返回一个符合预期的、可处理的备选响应（`FallBack`）, 而不是长时间的等待或者抛出调用无法处理的异常, 这样就保证了服务调用方的线程不会被长时间、不必要地占用, 从而避免故障在分布式系统中的蔓延, 乃至雪崩

#### 2.2.1 `Hystrix` 有什么用

`Hystrix`能够提供服务降级、服务熔断、服务限流、接近实时的监控等方面的功能



### 2.3 服务熔断机制

- 熔断机制是应对雪崩效应的一种微服务链路保护机制
- 当扇出链路的某个微服务不可以或者响应时间太长时, 会进行服务的降级、进而熔断该节点微服务的调用, 快速响应错误信息。

- 当检测到该节点微服务调用响应正常后恢复调用链路
  - 在 `SpringCloud` 框架里熔断机制通过 `Hystrix` 实现
  - `Hystrix` 会监控微服务间调用的状况, 当失败的调用到一定阈值, 缺省是 5 秒内 20 次调用失败就会启动熔断机制

- 熔断机制的注解是 `@HystrixCommand`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660564449594-926188ba-b098-4fa9-be4d-9af11427fbe8.png)



#### 2.3.1 依赖信息(`provider`)

```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-netflix-hystrix</artifactId>
</dependency>
```



#### 2.3.2 主启动类(`provider`)

```java
package com.atguigu.spring.cloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.circuitbreaker.EnableCircuitBreaker;

/**
 * ## 1.下面两个注解功能大致相同:
 * ### 1.1 @EnableDiscoveryClient
 * 启用发现服务功能, 不局限于 Eureka 注册中心
 * ### 1.2 @EnableEurekaClient
 * 启用 Eureka 客户端功能, 必须是 Eureka 注册中心
 * 
 * `@EnableCircuitBreaker` 注解开启断路器功能
 */
@EnableCircuitBreaker
@SpringBootApplication
public class AtguiguMainType {

    public static void main(String[] args) {
        SpringApplication.run(AtguiguMainType.class, args);
    }

}
```



#### 2.3.3 ResultEntity(`common`)

```java
package com.atguigu.spring.cloud.util;

/**
 * 整个项目统一使用这个类型作为 Ajax 请求或远程方法调用返回响应的数据格式
 * 
 * @author chenjianglin
 * @date 2022/8/16 10:14
 */
public class ResultEntity<T> {
    
    private String result;
    private String message;
    private T data;

    public ResultEntity() {

    }

    public ResultEntity(String result, String message, T data) {
        super();
        this.result = result;
        this.message = message;
        this.data = data;
    }

    public static final String SUCCESS = "SUCCESS";
    public static final String FAILED = "FAILED";
    public static final String NO_MESSAGE = "NO_MESSAGE";
    public static final String NO_DATA = "NO_DATA";

    /**
     * 操作成功, 不需要返回数据
     * 
     * @return
     */
    public static ResultEntity<String> successWithoutData() {
        return new ResultEntity<String>(SUCCESS, NO_MESSAGE, NO_DATA);
    }

    /**
     * 操作成功, 需要返回数据
     * 
     * @param data
     * @param <E>
     * @return
     */
    public static <E> ResultEntity<E> successWithData(E data) {
        return new ResultEntity<>(SUCCESS, NO_MESSAGE, data);
    }

    /**
     * 操作失败, 返回错误数据
     * 
     * @param message
     * @param <E>
     * @return
     */
    public static <E> ResultEntity<E> failed(String message) {
        return new ResultEntity<>(FAILED, message, null);
    }

    @Override
    public String toString() {
        return "ResultEntity{" +
                "result='" + result + '\'' +
                ", message='" + message + '\'' +
                ", data=" + data +
                '}';
    }

    public String getResult() {
        return result;
    }

    public void setResult(String result) {
        this.result = result;
    }

    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }

    public T getData() {
        return data;
    }

    public void setData(T data) {
        this.data = data;
    }
    
}
```



#### 2.3.4 `handler` 方法(`provider`)

```java
/**
 * `@HystrixCommand` 注解通过 fallbackMethod 属性指定断路情况下要调用的备份方法
 * `@HystrixCommand` 注解指定当前方法出问题时调用的备份方法（使用 fallbackMethod 属性指定）
 *
 * @param signal
 * @return
 */
@HystrixCommand(fallbackMethod="getEmpWithCircuitBreakerBackup")
@RequestMapping("/provider/get/emp/with/circuit/breaker")
public ResultEntity<Employee> getEmpWithCircuitBreaker(@RequestParam("signal") String signal) throws InterruptedException {

    if("quick-bang".equals(signal)) {
        throw new RuntimeException();
    }

    if("slow-bang".equals(signal)) {
        Thread.sleep(5000);
    }

    return ResultEntity.successWithData(new Employee(666, "empName666", 666.66));
}

public ResultEntity<Employee> getEmpWithCircuitBreakerBackup(@RequestParam("signal") String signal) {
    return ResultEntity.failed("方法执行出现问题, 执行断路 signal: " + signal);
}
```

- 正常 `127.0.0.1:1000/provider/get/emp/with/circuit/breaker?signal=22`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660625534881-47a37806-d2b6-4816-b60a-b4b4034d57c1.png)

- 异常 `127.0.0.1:1000/provider/get/emp/with/circuit/breaker?signal=quick-bang`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660625606875-ecd42c01-5334-4432-8c54-d7aeb0842f8e.png)

- 超时`127.0.0.1:1000/provider/get/emp/with/circuit/breaker?signal=slow-bang`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660625824498-ca3dca15-dfed-4c23-84e5-8202483cba0b.png)



### 2.4 服务降级机制

- 服务降级处理是在客户端（`Consumer` 端）实现完成的, 与服务端（`Provider` 端）没有关系
- 当某个 `Consumer` 访问一个 `Provider` 却迟迟等不到响应时执行预先设定好的一个解决方案, 而不是一直等待

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1660627763409-40cc9257-29c4-4a4b-8d43-50efad8d2261.jpeg)



#### 2.4.1 `common` 工程: 依赖

```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-netflix-hystrix</artifactId>
</dependency>
```



#### 2.4.2 `common` 工程: `FallbackFactory`

- 请注意自动扫描包的规则
- 比如: `feign-consumer` 工程需要使用 `MyFallBackFactory`, 

  - 那么 `MyFallBackFactory` 应该在 `feign-consumer` 工程的主启动类所在包或它的子包下
  - 简单来说: 哪个工程用这个类, 哪个工程必须想办法扫描到这个类

```java
package com.atguigu.spring.cloud.factory;

import com.atguigu.spring.cloud.api.EmployeeRemoteService;
import com.atguigu.spring.cloud.entity.Employee;
import com.atguigu.spring.cloud.util.ResultEntity;
import feign.hystrix.FallbackFactory;
import org.springframework.stereotype.Component;

import java.util.List;

/**
 * 实现 Consumer 端服务降级功能
 * 实现 FallbackFactory 接口时要传入 @FeignClient 接口类型
 * 在 create() 方法中返回 @FeignClient 注解标记的接口类型对象, 当 Provider 调用失败后, 会执行这个对象的对应方法
 * 这个类必须使用 @Component 注解将当前的对象加入 IOC 容器, 当然当前类必须能够被扫描到
 *
 * @author chenjianglin
 * @date 2022/8/16 13:41
 */
@Component
public class MyFallBackFactory implements FallbackFactory<EmployeeRemoteService> {
    // cause 对象是失败原因对于的异常对象
    @Override
    public EmployeeRemoteService create(Throwable cause) {
        return new EmployeeRemoteService() {

            @Override
            public Employee getEmployeeRemote() {
                return null;
            }

            @Override
            public List<Employee> getEmpListRemote(String keyword) {
                return null;
            }

            @Override
            public ResultEntity<Employee> getEmpWithCircuitBreaker(String signal) {
                return ResultEntity.failed("降级机制生效: " + cause.getMessage());
            }
        };
    }
}
```



- `EmployeeRemoteService` 追加 `getEmpWithCircuitBreaker`

```java
package com.atguigu.spring.cloud.api;

import com.atguigu.spring.cloud.entity.Employee;
import com.atguigu.spring.cloud.util.ResultEntity;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;

import java.util.List;

/**
 * `@FeignClient` 注解表示当前接口和一个 Provider 对应, 注解中 value 属性指定要调用的 Provider 的微服务名称
 *
 * @author chenjianglin
 * @date 2022/8/15 09:00
 */
@FeignClient("atguigu-provider")
public interface EmployeeRemoteService {

    /**
     * 远程调用的接口方法
     * 要求 `@RequestMapping` 注解映射的地址一致
     * 要求方法声明一致
     * 用来获取请求参数、`@RequestParam`、`@PathVariable`、`@RequestBody` 不能省略, 两边一致
     *
     * @return
     */
    @RequestMapping("/provider/get/employee/remote")
    Employee getEmployeeRemote();

    @RequestMapping("/provider/get/emp/list/remote")
    List<Employee> getEmpListRemote(@RequestParam("keyword") String keyword);

    @RequestMapping("/provider/get/emp/with/circuit/breaker")
    ResultEntity<Employee> getEmpWithCircuitBreaker(@RequestParam("signal") String signal);

}
```



#### 2.4.3 `common` 工程: `Feign` 接口

- 在 `@FeignClient` 注解中增加 `fallbackFactory` 属性

```java
package com.atguigu.spring.cloud.api;

import com.atguigu.spring.cloud.entity.Employee;
import com.atguigu.spring.cloud.factory.MyFallBackFactory;
import com.atguigu.spring.cloud.util.ResultEntity;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;

import java.util.List;

/**
 * `@FeignClient` 注解表示当前接口和一个 Provider 对应, 
 *      注解中 value 属性指定要调用的 Provider 的微服务名称
 *      注解中 fallbackFactory 属性指定 Provider 不可用时提供备用方案的工厂类型
 * @author chenjianglin
 * @date 2022/8/15 09:00
 */
@FeignClient(value = "atguigu-provider", fallbackFactory = MyFallBackFactory.class)
public interface EmployeeRemoteService {

    /**
     * 远程调用的接口方法
     * 要求 `@RequestMapping` 注解映射的地址一致
     * 要求方法声明一致
     * 用来获取请求参数、`@RequestParam`、`@PathVariable`、`@RequestBody` 不能省略, 两边一致
     *
     * @return
     */
    @RequestMapping("/provider/get/employee/remote")
    Employee getEmployeeRemote();

    @RequestMapping("/provider/get/emp/list/remote")
    List<Employee> getEmpListRemote(@RequestParam("keyword") String keyword);

    @RequestMapping("/provider/get/emp/with/circuit/breaker")
    ResultEntity<Employee> getEmpWithCircuitBreaker(@RequestParam("signal") String signal);

}
```



#### 2.4.4 `consumer` 工程: `FeignHumanResourceHandler` 和 `application.yml`

```java
package com.atguigu.spring.cloud.handler;

import com.atguigu.spring.cloud.api.EmployeeRemoteService;
import com.atguigu.spring.cloud.entity.Employee;
import com.atguigu.spring.cloud.util.ResultEntity;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

/**
 * @author chenjianglin
 * @date 2022/8/15 10:13
 */
@RestController
public class FeignHumanResourceHandler {

    /**
     * 转配调用远程微服务的接口, 后面向调用本地方法一样直接使用
     */
    @Autowired
    private EmployeeRemoteService employeeRemoteService;

    @RequestMapping("/feign/consumer/get/emp")
    public Employee getEmployeeRemote() {
        return employeeRemoteService.getEmployeeRemote();
    }

    @RequestMapping("/feign/consumer/search")
    public List<Employee> getEmpListRemote(String keyword) {
        return employeeRemoteService.getEmpListRemote(keyword);
    }

    @RequestMapping("/feign/consumer/test/fallback")
    public ResultEntity<Employee> testFallBack(@RequestParam("signal") String signal) {
        return employeeRemoteService.getEmpWithCircuitBreaker(signal);
    }

}
feign:
  hystrix:
    enabled: true
```



#### 2.4.5 测试 关闭 `provider` 服务, 测试降级

- 访问: `127.0.0.1:7000/feign/consumer/test/fallback?signal=111`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660631164708-77884776-8b3a-424b-9494-349a5e1ab28b.png)

```plain
{"result":"FAILED","message":"降级机制生效: 拒绝连接 (Connection refused) executing GET http://atguigu-provider/provider/get/emp/with/circuit/breaker?signal=111","data":null}
```



### 2.5 `Hystrix` 监控仪表盘

#### 2.5.1 `provider` 工程

- 依赖

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

- 配置

```yaml
management:
  endpoints:
    web:
      exposure: 
        include: hystrix.stream
```



#### 2.5.2 监控工程

- `pro11-spring-cloud-dashboard`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660654459477-1a131f37-2799-4f5b-88c6-463a220460aa.png)

- 依赖

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-boot-starter-netflix-hystrix-dashboard</artifactId>
    </dependency>
</dependencies>

<build>
    <plugins>
        <!-- 这个插件将 SpringBoot 应用打包成一个可执行的 jar 包 -->
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <executions>
                <execution>
                    <goals>
                        <goal>repackage</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

- 启动 `Hystrix` 仪表盘功能

```java
package com.atguigu.spring.cloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.hystrix.dashboard.EnableHystrixDashboard;

/**
 * `@EnableHystrixDashboard` 启动 Hystrix 仪表盘功能
 * @author chenjianglin
 * @date 2022/8/16 20:56
 */
@EnableHystrixDashboard
@SpringBootApplication
public class AtguiguMainType {

    public static void main(String[] args) {
        SpringApplication.run(AtguiguMainType.class, args);
    }

}
```

- 配置

```yaml
server:
  port: 8000
spring:
  application:
    name: atguigu-dashboard
```



#### 2.5.3 查看监控数据

- 直接查看监控数据本身

  - `http://localhost:1000/actuator/hystrix.stream`

    - 说明1: `http://localhost:1000 `访问的是被监控的 `provider` 工程
    - 说明2: `/actuator/hystrix.stream` 是固定格式
    - 说明3: 如果从 `provider` 启动开始它的方法没有被访问过, 那么显示的数据只有 "`ping`:", 要实际访问一个带熔断功能的方法才会有实际数据

  - \1. 访问 `127.0.0.1:1000/provider/get/emp/with/circuit/breaker?signal=111`
  - \2. 访问 `http://localhost:1000/actuator/hystrix.stream`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660662097985-0e5d2175-380f-4d58-a707-f9cd8aac4f90.png)



- 通过仪表盘工程访问监控数据

  - 第一步: 打开仪表盘工程的首页

    - `http://localhost:8000/hystrix`

  - 第二步: 填入获取监控数据的地址（上面直接查看时使用的地址）

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660659016012-0d10a04b-0f1c-41e5-8320-8e95b4956896.png)

- 填入 `http://localhost:1000/actuator/hystrix.stream`
- 点击按钮 `Monitor Stream`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660662233486-d2f2c084-a767-4ea7-8adb-dcf4a957cbbc.png)


## 3. `Zuul`

### 3.1 `Zuul` 简介

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1660663306035-7eae08af-14ce-4c78-b44c-fb581629896d.jpeg)



- 不同的微服务一般不同的网络地址, 而外部的客户端可能需要调用多个服务接口才能完成一个业务需求

  - 比如一个电影购票的手机 App, 可能会调用电影分类微服务, 用户微服务， 支付微服务等
  - 如果客户端直接和微服务进行通信, 会存在以下问题

1. 客户端会多次请求不同微服务, 增加客户端的复杂性
2. 存在跨域请求, 在一定场景下处理相对复杂
3. 认证复杂, 每一个服务都需要独立认证
4. 难以重构, 随着项目的迭代, 可能需要重新划分微服务, 如果客户端直接和微服务通信, 那么重构会难以实施
5. 某些微服务可能使用了其他协议, 直接访问有一定困难



- `Zull` 包含了对请求的**路由**和**过滤**两个最主要的功能

  - 路由功能: 负责对外部请求转发到具体的微服务实例上, 是实现外部访问统一入口的基础
  - 过滤器功能: 负责对请求的处理过程进行干预, 是实现请求校验、服务聚合等功能的基础

- `Zull` 和 `Eureka` 进行整合, 将 `Zull` 自身注册为 `Eureka` 服务治理下的应用, 同时从 `Eureka` 中获取其他微服务的信息, 也既以后的访问微服务都是通过 `Zuul` 跳转后获得
- 总的来说, `Zuul` 提供了**代理**、**路由**和**过滤**的功能

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1660667792171-a0bc9bac-7b22-47d4-90ca-38f47e2a53c8.jpeg)



### 3.2 创建 `Zuul` 工程

- pro12-spring-cloud-zuul

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660671114942-541d1af9-d9ba-4c64-bad5-c5f715c09c7e.png)

- 依赖

```xml
<dependencies>
  <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
  </dependency>
  <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-starter-netflix-zuul</artifactId>
  </dependency>
</dependencies>

<build>
    <plugins>
        <!-- 这个插件将 SpringBoot 应用打包成一个可执行的 jar 包 -->
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <executions>
                <execution>
                    <goals>
                        <goal>repackage</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

- 配置

```yaml
server:
  port: 9000
  
spring:
  application:
    name: zuul-gateway

eureka:
  client:
    serviceUrl:
      defaultZone: http://localhost:5000/eureka
```

- 主启动类

```java
package com.atguigu.spring.cloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.zuul.EnableZuulProxy;

/**
 * `@EnableZuulProxy` 启用 Zuul 代理功能
 * 
 * @author chenjianglin
 * @date 2022/8/17 02:03
 */
@EnableZuulProxy
@SpringBootApplication
public class AtguiguMainType {

    public static void main(String[] args) {
        SpringApplication.run(AtguiguMainType.class, args);
    }

}
```



### 3.3  访问测试

#### 3.3.1 初步访问

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660674029660-1d0d6ed0-298d-405b-aa23-82b87258242c.png)

- 此时: 通过 Zuul 可以访问, 也可以不经过 Zuul 直接访问目标微服务

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660675051733-6129a903-1ca1-44eb-9e7f-4d8659c220d1.png)



#### 3.3.2 使用指定地址代替微服务名称

- 配置

```yaml
zuul:
  routes:
    # 自定义路由规则的名称, 在底层的数据结构中是 Map 的键
    employee:
      # 目标微服务名称, ZuulRoute 类型的一个属性
      service-id: atguigu-feign-consumer
      # 用来代替目标微服务名称的路径
      # /** 表示匹配多层路径, 如果没有加 /**, 则不能匹配后续的多层路径了
      path: /zuul-emp/**
```

- 效果: 使用微服务名称和新配置的地址都可以访问

  - `http://localhost:9000/atguigu-feign-consumer/feign/consumer/get/emp`
  - `http://localhost:9000/zuul-emp/feign/consumer/get/emp`



#### 3.3.3 让用户不能通过微服务名称访问

- 配置

```yaml
zuul:
  ignored-services:
    -atguigu-feign-consumer
```



#### 3.3.4 忽略所有微服务名称

```yaml
zuul:
  # 忽略所有微服务名称
  ignored-services: '*'
```



#### 3.3.5 给访问路径添加统一前缀

```yaml
zuul:
  # 给访问路径添加统一前缀
  prefix: /atguigu
```

- `http://localhost:9000/atguigu/zuul-emp/feign/consumer/get/emp`

#### 3.3.6 加一个 `context-path`

```yaml
server:
  servlet:
    context-path: /xigua
```

- `http://localhost:9000/xigua/atguigu/zuul-emp/feign/consumer/get/emp`



### 3.4 `ZuulFilter` 过滤器功能

- 扩展

  - 转发只允许在一个 Web 应用内部
  - 重定向允许所有



#### 3.4.1 使用 `ZuulFilter`

```java
package com.atguigu.spring.cloud.filter;

import com.netflix.zuul.ZuulFilter;
import com.netflix.zuul.context.RequestContext;
import com.netflix.zuul.exception.ZuulException;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import javax.servlet.http.HttpServletRequest;

/**
 * @author chenjianglin
 * @date 2022/8/17 10:13
 */
@Component
public class MyZuulFilter extends ZuulFilter {

    Logger logger = LoggerFactory.getLogger(MyZuulFilter.class);

    @Override
    public String filterType() {
        // 返回当前过滤器的类型, 决定当前过滤器在什么时候执行
        // pre 表示在目标微服务前执行
        return "pre";
    }

    @Override
    public int filterOrder() {
        return 0;
    }

    /**
     * 判断当前请求是否要进行过滤
     * - 要过滤: 继续执行 run() 方法
     * - 不过滤: 直接放行
     *
     * @return
     */
    @Override
    public boolean shouldFilter() {
        // 获取 RequestContext 对象
        RequestContext requestContext = RequestContext.getCurrentContext();

        // 获取 Request 对象
        HttpServletRequest request = requestContext.getRequest();

        // 判断当前请求参数是否为 signal=hello
        String parameter = request.getParameter("signal");

        return "hello".equals(parameter);
    }

    @Override
    public Object run() throws ZuulException {

        logger.info("当前请求要进行过滤, run() 方法执行了");

        // Current implementation ignores it.
        // 当前实现会忽略这个方法的返回值, 所以返回 null, 不做特殊处理
        return null;
    }
}
```

- 测试: `http://localhost:9000/xigua/atguigu/zuul-emp/feign/consumer/test/fallback?signal=hello`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1660703073505-0cbaaaee-bcd7-4b6d-ab4c-289dd2b9f092.png)

## 4 `SpringCloud` 小结

### 4.1 `SpringBoot` 和 `SpringCloud` 关系

- `SpringBoot` 是基础
- `SpringCloud` 要基于 `SpringBoot` 开发



### 4.2 `SpringCloud` 和 `Dubbo` 对比

- 核心

  - `Dubbo` 底层基于 `RPC`
  - `SpringCloud` 底层基于 `RestFul`, 也可以说是基于 `HTTP`

- 其他区别

  - `SpringCloud` 相对于 `Dubbo` 功能更全面
  - `SpringCloud` 是一个一站式解决方案
  - `SpringCloud` 能够天然的基于 `Spring` 全家桶开发



### 4.3 开发业务功能相关程度

| `Eureka`  | ※※※※※ |
| --------- | ----- |
| `Rubbon`  | ※※※   |
| `Feign`   | ※※※※※ |
| `Hystrix` | ※※※   |
| `Zuul`    | ※※※※※ |

## 5. 确保 `github` 上项目结构的完整

```bash
find . \( -type d -empty \) -exec touch {}/.gitxxx \;
git status
git add .
git commit -m '项目结构'
git push
```

