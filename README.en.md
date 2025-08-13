# lzh-1.8-async-spring-boot-starter

A starter component for simplifying asynchronous task processing in Spring Boot. It provides asynchronous execution capabilities and thread pool management for applications.

## Features

- Provides a configurable asynchronous task thread pool.
- Supports custom thread pool parameters, such as core pool size, maximum pool size, queue size, etc.
- Maintains unchanged request context during asynchronous execution.
- Integrates Spring's `@EnableAsync` annotation to simplify configuration of asynchronous method calls.

## Module Structure

- `LzhAsyncTaskConfig`: Configuration class that enables asynchronous task support and defines the thread pool Bean.
- `LzhAsyncTaskProperties`: Property configuration class used to read thread pool-related configurations from `application.properties` or `application.yml`.
- `LzhThreadPoolTaskExecutor`: Custom thread pool task executor that extends Spring's `ThreadPoolTaskExecutor`.
- `RequestContextAwareCallable` & `RequestContextAwareRunnable`: Wrapper classes that ensure the request context is preserved during asynchronous task execution.
- `RequestContextAwarePoolExecutor`: Thread pool executor integrated with request context support.

## Installation

1. Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>com.lzh</groupId>
    <artifactId>lzh-1.8-async-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```

2. Configure asynchronous task-related parameters, for example in `application.yml`:

```yaml
lzh:
  async-task:
    core-pool-size: 5
    max-pool-size: 10
    queue-size: 100
    thread-name-prefix: async-task-
    keep-alive-time: 60
```

## Usage

Ensure that your Spring Boot main class or configuration class is annotated with `@EnableAsync`. Then you can use the `@Async` annotation to mark methods for asynchronous execution.

```java
@Service
public class MyAsyncService {

    @Async
    public void asyncMethod() {
        // Logic to be executed asynchronously
    }
}
```

## Contributor Guide

- Fork this repository.
- Create a new branch (`git checkout -b feature/your-feature-name`)
- Commit changes (`git commit -am 'Add some feature'`)
- Push the branch (`git push origin feature/your-feature-name`)
- Create a new Pull Request

## License

This project is licensed under the MIT License. Please refer to the `LICENSE` file in the repository for more information.

## Contact

If you have any questions or suggestions, please submit an Issue on Gitee or contact the author.

---

Please update the specific details in the configuration and usage sections according to the actual project documentation and code.