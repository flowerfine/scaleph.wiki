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

