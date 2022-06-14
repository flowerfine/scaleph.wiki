# Flink集群管理

## release 管理

* 查看 release 列表
* 加载 release
* 上传 release
* 下载 release

## 集群和任务

集群根据资源和部署方式

standalone，yarn，native kubernetes

session，per-job，application

集群状态。运行中，停止

集群配置和根据实例拉起的集群

任务信息：配置，jar，sql+udf

任务实例。

### 集群

#### 资源管理

管理 Standalone，YARN，Native kubernetes 资源模式下所需要的资源连接信息。

* YARN。需要通过 `HADOOP_HOME` 或 `HADOOP_CONF_DIR` 配置 hadoop 连接地址。
* Native Kubernetes。需提供 kubeconfig 文件信息连接到 kubernetes。

除了配置文件，flink 也支持一些通用的配置信息来代替 `core-site.xml` 和 `hdfs-site.xml` 等配置文件中的内容

* [YARN](https://nightlies.apache.org/flink/flink-docs-release-1.15/docs/deployment/config/#yarn)
* [Kubernetes](https://nightlies.apache.org/flink/flink-docs-release-1.15/docs/deployment/config/#kubernetes)

资源管理功能如下：

* 资源列表
* 上传资源
* 下载资源
* 删除资源

#### 配置管理

除了配置文件，flink 也支持一些通用的配置信息来代替 `core-site.xml` 和 `hdfs-site.xml` 等配置文件中的内容：

* [YARN](https://nightlies.apache.org/flink/flink-docs-release-1.15/docs/deployment/config/#yarn)
* [Kubernetes](https://nightlies.apache.org/flink/flink-docs-release-1.15/docs/deployment/config/#kubernetes)

除了上面 YARN 或 Kubernetes 相关的信息外，还可以配置：

* [Checkpointing](https://nightlies.apache.org/flink/flink-docs-release-1.15/docs/deployment/config/#checkpointing)
* [Checkpoints and State Backends](https://nightlies.apache.org/flink/flink-docs-release-1.15/docs/deployment/config/#checkpoints-and-state-backends)
* [High Availability](https://nightlies.apache.org/flink/flink-docs-release-1.15/docs/deployment/config/#high-availability)
* [Fault Tolerance](https://nightlies.apache.org/flink/flink-docs-release-1.15/docs/deployment/config/#fault-tolerance)
* [Memory Configuration](https://nightlies.apache.org/flink/flink-docs-release-1.15/docs/deployment/config/#memory-configuration)
* [Execution](https://nightlies.apache.org/flink/flink-docs-release-1.15/docs/deployment/config/#execution)
* [Pipeline](https://nightlies.apache.org/flink/flink-docs-release-1.15/docs/deployment/config/#pipeline)
* [Metrics](https://nightlies.apache.org/flink/flink-docs-release-1.15/docs/deployment/config/#metrics)
* [JVM and Logging Options](https://nightlies.apache.org/flink/flink-docs-release-1.15/docs/deployment/config/#jvm-and-logging-options)

配置管理功能如下：

* 配置列表
* 添加配置
* 修改配置
* 删除配置

#### 集群管理

根据资源，部署模式和配置信息，拉起一个集群，关闭集群等

## 配置管理

管理功能。支持版本管理

* 新增配置。支持默认配置
* 修改配置。
* 删除配置。

配置内容：

* checkpoint & savepoint
* 内存
* ha，重启
* 日志

## jar 任务管理

* 创建任务
* 修改任务
* 提交任务
* 停止任务
* savepoint。创建，销毁
* 删除任务

## sql 任务管理

