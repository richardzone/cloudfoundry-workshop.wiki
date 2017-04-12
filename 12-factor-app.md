# Introduction
In the modern era, software is commonly delivered as a service: called web apps, or software-as-a-service. **The twelve-factor app is a methodology for building software-as-a-service apps** that:

- Use declarative formats for setup automation, to minimize time and cost for new developers joining the project;
- Have a clean contract with the underlying operating system, offering maximum portability between execution environments;
- Are suitable for deployment on modern cloud platforms, obviating the need for servers and systems administration;
- Minimize divergence between development and production, enabling continuous deployment for maximum agility;
- And can scale up without significant changes to tooling, architecture, or development practices.

The twelve-factor methodology can be applied to apps written in any programming language, and which use any combination of backing services (database, queue, memory cache, etc).

Reference: [https://12factor.net/](https://12factor.net/)

---
I. Codebase
One codebase tracked in revision control, many deploys
II. Dependencies
Explicitly declare and isolate dependencies
III. Config
Store config in the environment
IV. Backing services
Treat backing services as attached resources
V. Build, release, run
Strictly separate build and run stages
VI. Processes
Execute the app as one or more stateless processes
VII. Port binding
Export services via port binding
VIII. Concurrency
Scale out via the process model
IX. Disposability
Maximize robustness with fast startup and graceful shutdown
X. Dev/prod parity
Keep development, staging, and production as similar as possible
XI. Logs
Treat logs as event streams
XII. Admin processes
Run admin/management tasks as one-off processes

•  基准代码:一份基准代码，多份部署 
•  依赖:显示申明依赖关系 
•  配置: 在环境中存储配置 
•  后端服务:把后端服务当成附加资源 
•  构建、发布和运行:严格分离构建和运行  •  进程: 以一个或多个无状态的进程运行应用 
•  端口绑定:通过端口绑定提供服务 
•  并发:通过进程模型进行扩展 
•  易处理:快速启动和优雅终止可以最大化健壮性 
•  开发环境和线上环境等价:尽可能保持开发，预发布，线上环境相同  •  日志:把日志当着事件流 
•  管理进程:后台管理任务当作一次性进程运行 