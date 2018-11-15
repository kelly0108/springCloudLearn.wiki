
因外部请求到后端服务的流量都会经过Zuul。故而在生产环境下一般都需要部署**高可用的Zuul以避免单点故障**。
Zuul高可用可分为两种方式：
1. Zull客户端可注册到Eureka上，适用于：各微服务内部调用
这种情况下，Zuul的高可用非常简单，只须将多个Zuul节点注册到Eureka Server上，就可实现Zuul的高可用。此时Zuul的高可用与其他微服务的高可用没什么区别。
如下图，当Zuul客户端也注册到Eureka Server上时，只须部署多个Zuul节点即可实现其高可用。Zuul客户端会自动从Eureka Server中查询Zuul Server的列表，并使用Ribbon负责均衡地请求Zuul集群。
![ZUUL](https://raw.githubusercontent.com/wiki/kelly0108/springCloudLearn/zuul.png)


2.  Zuul客户端无法注册到Eureka Server上，适用于：Zuul直接对外提供服务，如：App、H5 或其他外部系统或服务调用
此种情况，需借助额外的负载均衡器来实现Zuul的高可用，例如Nginx、HAProxy、F5等。
如下图，Zuul客户端请求发送到负载均衡器，负载均衡器将请求转发到其代理的其中一个Zuul节点。这样，就可以实现Zuul的高可用。
![ZUUL1](https://raw.githubusercontent.com/wiki/kelly0108/springCloudLearn/zuul-f5.png)


