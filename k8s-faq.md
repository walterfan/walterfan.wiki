# Primer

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