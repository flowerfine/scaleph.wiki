# Flink配置

## hadoop

在向 YARN 提交 flink 任务时，需提供 `$HADOOP_HOME` 或 `$HADOOP_CONF_DIR` 环境变量，从而 flink-yarn 客户端可以获取到 YARN 和 HDFS 的连接地址。

通过下面的配置可以在提交任务时指定配置路径，而无需指定环境变量，好处是可以支持多个 hadoop 集群。

```
CoreOptions#FLINK_HADOOP_CONF_DIR
CoreOptions#FLINK_YARN_CONF_DIR
CoreOptions#FLINK_HBASE_CONF_DIR
```

## kubernetes

在向 Kubernetes 提交 flink 任务时，同样需要提供 Kubernetes 的连接信息。flink-kubernetes 客户端是默认读取 `${HOME}/.kube/config` 文件，context 使用默认配置中的默认 context。

通过下面的配置就可以指定 kubeconfig 和 context，从而灵活地支持向多个 Kubernetes 集群提交任务。

```
KubernetesConfigOptions#KUBE_CONFIG_FILE
KubernetesConfigOptions#CONTEXT
```

有意思的是下面这个选项，可以让 flink 任务在 Kubernetes 中直接使用存储在 ConfigMap 中的 hadoop 配置文件。

```
KubernetesConfigOptions#HADOOP_CONF_CONFIG_MAP
```

## log

为了不让系统运行在黑盒状态下，用户无法查看系统内部运行细节的尴尬场景下，可观测性的重要性越来越高。

flink 的 web ui 是可以直接查看 flink 集群节点的运行日志的，这种方式相比流行的 ELK 系统来说，就少了日志检索的功能，另外当集群运行在 YARN 或 Kubernetes 中，集群崩溃日志信息也会跟着丢失。

采集 flink 集群日志信息也成为 flink 基础设施运维的重要一环。

下面 2 个参数只支持对应的环境变量，定义只是为了说明。

```
CoreOptions#FLINK_LOG_DIR
CoreOptions#FLINK_LOG_MAX
```

而主要改变 flink 日志输出的手段还是修改位于 `$FLINK_HOME/conf` 的日志配置文件。

## jvm 参数

flink 使用 java 语言实现，运行在 JVM 上，调整 flink 组件在 JVM 上的运行参数是有必要的

```
CoreOptions#FLINK_JVM_OPTIONS
CoreOptions#FLINK_JM_JVM_OPTIONS
CoreOptions#FLINK_TM_JVM_OPTIONS
CoreOptions#FLINK_HS_JVM_OPTIONS
CoreOptions#FLINK_CLI_JVM_OPTIONS
```

## 内存参数

合理分配 flink 在 JVM 上的内存使用可以提高工作负载，减少系统陷入 OOM 的风险。

详细信息参考 [Set up Flink’s Process Memory](https://nightlies.apache.org/flink/flink-docs-release-1.15/docs/deployment/memory/mem_setup/#set-up-flinks-process-memory)

注意：内存参数的调整也会受到 jvm 参数的影响。

## checkpoint，state backends and savepoints

