# Tips for using this cookbook

## Set up the wrapper roles

``` json
{
  "name": "hadoop2_master_wrapper",
  "description": "Wrapper for Hadoop2 Master Node with YARN, HDFS, ZK, and HBASE",
  "json_class": "Chef::Role",
  "default_attributes": {
    "domain": "chaznet.local",
    "hbase": {
      "hbase_site": {
        "hbase.rootdir": "hdfs://%host.service.hadoop-hdfs-namenode%/hbase",
        "hbase.cluster.distributed": "true",
        "hbase.zookeeper.quorum": "%join(map(host.service.zookeeper-server,'$:2181'),',')%"
      }
    }
  },
  "override_attributes": {

  },
  "chef_type": "role",
  "run_list": [
    "recipe[hadoop_wrapper::kerberos_init]",
    "recipe[hadoop_wrapper::zookeeper_server_init]",
    "recipe[hadoop_wrapper::hadoop_yarn_resourcemanager_init]",
    "recipe[hadoop_wrapper::hbase_master_init]",
    "recipe[hadoop_wrapper::hadoop_hdfs_namenode_init]"
  ],
  "env_run_lists": {

  }
}
```
