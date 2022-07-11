# Flink 集群

flink 的部署和运行模式非常灵活，支持 Standalone、YARN 和 Native Kubernetes 作为资源提供者，任务可以以 Session、Per-Job 和 Application 模式运行

## 资源管理

对于 YARN 和 Kubernetes 资源提供录入功能，以支持 flink 任务提交

## 集群和任务配置

对于 Per-Job 和 Application 模式，每次提交任务都会新建一个集群，而 Session 模式下，集群是预先创建的

因此集群配置在 Per-Job 和 Application 模式下，是和任务配置一起的，而 Session 模式下，二者是分离的

## 集群和任务状态同步

通过调度任务，轮询 flink 集群和任务状态，实时更新、展示 flink 集群和任务信息

