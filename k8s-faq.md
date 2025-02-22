# Primer

## Shotcuts

```shell

kubectl get nodes
kubectl config get-contexts
kubectl apply -f hellonode_pod.yaml
kubectl get pods
kubectl describe pod hello-node
kubectl apply -f hellonode_svc.yaml
kubectl get svc
kubectl delete pod hello-node
kubectl delete svc hello-node-svc

```

## how to create a pod from image
* refer to https://github.com/cloudnativedevops/demo/tree/main/hello
```
# build and push image
docker image build -t hellogo .
docker image tag hellogo walterfan/hellogo
docker login
docker image push walterfan/hellogo
# run a pod for the image
kubectl run demo --image=walterfan/hellogo --port=9999 --labels app=demo
kubectl port-forward pod/demo 9999:8888
curl -v http://localhost:9999/
kubectl delete pod demo
```

## how to get deploments

```
kubectl get deployments --all-namespaces
```

## 如何查看所有 namespace 中的所有 Services?

要查看Kubernetes集群中所有命名空间（namespaces）里的所有服务（Services），你可以使用`kubectl`命令行工具。以下是具体的步骤和命令：

1. **查看所有命名空间中的Services**：
   使用`kubectl`命令的`--all-namespaces`选项来列出所有命名空间中的Services。命令如下：
   ```sh
   kubectl get services --all-namespaces
   ```

   这个命令会返回集群中所有命名空间的Services列表。

2. **使用更详细的输出**：
   如果你想获取更详细的信息，比如每个Service的状态和类型，可以使用`-o wide`选项：
   ```sh
   kubectl get services --all-namespaces -o wide
   ```

3. **过滤特定命名空间的Services**：
   如果你只想查看特定命名空间中的Services，可以省略`--all-namespaces`选项，并指定命名空间：
   ```sh
   kubectl get services -n <namespace>
   ```

   其中`<namespace>`是你想要查看的命名空间名称。

4. **使用标签过滤**：
   如果你想要基于标签过滤Services，可以使用`-l`选项：
   ```sh
   kubectl get services --all-namespaces -l <label-selector>
   ```

   其中`<label-selector>`是用于匹配的标签选择器。

5. **查看Services的详细信息**：
   要获取特定Service的详细信息，可以使用`describe`命令：
   ```sh
   kubectl describe services --all-namespaces
   ```

这些命令将帮助你查看Kubernetes集群中所有命名空间中的所有服务。记得在使用这些命令之前，确保你的`kubectl`配置正确，并且你有足够的权限来访问集群。

## How to get pods info

在Kubernetes（k8s）集群上查看运行的服务通常涉及几个步骤，这里提供一些基本的命令和方法：

1. **查看所有Pods**：
   Pods是Kubernetes中运行应用的最小单元。可以通过以下命令查看所有Pods的状态：
   ```sh
   kubectl get pods
   ```
   或者，如果你想查看特定命名空间下的Pods，可以使用：
   ```sh
   kubectl get pods -n <namespace>
   ```

2. **查看所有Deployments**：
   Deployments负责Pods的声明式更新。可以通过以下命令查看所有Deployments：
   ```sh
   kubectl get deployments
   ```
   同样，你可以指定命名空间：
   ```sh
   kubectl get deployments -n <namespace>
   ```

3. **查看所有Services**：
   Services定义了访问应用的方式。可以通过以下命令查看所有Services：
   ```sh
   kubectl get services
   ```
   指定命名空间：
   ```sh
   kubectl get services -n <namespace>
   ```

4. **查看所有Ingress**：
   如果你使用了Ingress来管理外部访问，可以通过以下命令查看：
   ```sh
   kubectl get ingress
   ```
   指定命名空间：
   ```sh
   kubectl get ingress -n <namespace>
   ```

5. **查看特定资源的详细信息**：
   使用`describe`命令可以查看特定资源的详细信息，例如：
   ```sh
   kubectl describe pod <pod-name>
   kubectl describe deployment <deployment-name>
   kubectl describe service <service-name>
   kubectl describe ingress <ingress-name>
   ```

6. **查看事件**：
   查看集群中发生的事件，这有助于诊断问题：
   ```sh
   kubectl get events
   ```

7. **使用Dashboard**：
   Kubernetes Dashboard是一个基于Web的用户界面，用于管理集群资源。你可以通过以下命令启动Dashboard：
   ```sh
   kubectl dashboard
   ```
   然后，在浏览器中访问`http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/`。

8. **使用命令行工具（kubectl）**：
   如果你安装了kubectl，并且配置了正确的kubeconfig文件，你可以直接在命令行中使用上述命令。

确保在使用这些命令之前，你已经安装了kubectl，并且你的kubeconfig配置正确，这样你才能与Kubernetes集群进行通信。如果你在集群上没有足够的权限，某些命令可能会失败。

## How to get nodes info

```
# on ubuntu
sudo snap install kubectl --classic
sudo kubectl get nodes
```

## When and How to Use Kubectl Proxy to Access the Kubernetes API
https://loft.sh/blog/when-and-how-to-use-kubectl-proxy

## how to install kubectl from mirror site

```
sudo apt-get update && sudo apt-get install -y apt-transport-https
curl -fsSL https://mirrors.aliyun.com/kubernetes-new/core/stable/v1.28/deb/Release.key |
 sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://mirrors.aliyun.com/kubernetes-new/core/stable/v1.28/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update && sudo apt-get install -y kubelet kubeadm kubectl
```
