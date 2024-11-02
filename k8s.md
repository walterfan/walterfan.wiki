## Concept
### Node
节点，可以是一台云主机，一台树莓派，一部电脑。上面运行了很多 Pod

### Pod

一个基本的业务单元, 类似于一个豌豆夹, 可以象放豌豆那边放置镜像。
  一般 instance 和 replica 其实都是指 pod 的实例

### Deployment

部署。集群会根据这个资源的定义拉取其中指定的镜像，并创建对应的 Pod，为 Pod 赋予相应的 label 以及其它元数据  
  定义 pod 和容器的 yaml 配置, 定义了要部署多少个 pod 副本等事项
### Service

服务。用于定义由哪一些具备对应 label 的 Pod 来承载这个 Service。同时也定义了这个服务会对外提供哪些端口

### Ingress

用于定义域名与 Service 的关系。外面的请求进来，集群的 Ingress Controller(nginx) 根据请求的域名对应的 Ingress 资源取得所指向的 Service，再通过 Service 定义的 label 筛选出对应的 Pod，并且将请求反代到其中的某个 Pod 上

## FAQ
* [K8S FAQ](k8s-faq)