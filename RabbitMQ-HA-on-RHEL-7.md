step 1: install rpm

[root@ost5ha1 ~]# yum install erlang
[root@ost5ha1 ~]# yum install rabbitmq-server

[root@ost5ha2 ~]# yum install erlang
[root@ost5ha2 ~]# yum install rabbitmq-server

step 2: 

[root@ost5ha1 ~]# service rabbitmq-server restart
Redirecting to /bin/systemctl restart  rabbitmq-server.service

[root@ost5ha2 ~]# service rabbitmq-server restart
Redirecting to /bin/systemctl restart  rabbitmq-server.service

step 3:

[root@ost5ha1 ~]# scp /var/lib/rabbitmq/.erlang.cookie root@ost5ha2:/var/lib/rabbitmq/.erlang.cookie

[root@ost5ha2 ~]# **rabbitmqctl stop_app**<br>
[root@ost5ha2 ~]# **rabbitmqctl join_cluster rabbit@ost5ha1**<br>
[root@ost5ha2 ~]# **rabbitmqctl start_app**<br>
[root@ost5ha2 ~]# **rabbitmqctl cluster_status**<br>
[root@ost5ha2 ~]# **rabbitmqctl set_policy HA '^(?!amq\.).*' '{"ha-mode": "all"}'**<br>


[root@ost5ha2 ~]# rabbitmqctl cluster_status
Cluster status of node rabbit@ost5ha2 ...
[{nodes,[{disc,[rabbit@ost5ha1,rabbit@ost5ha2]}]},
 {running_nodes,[rabbit@ost5ha1,rabbit@ost5ha2]},
 {partitions,[]}]
...done.
[root@ost5ha2 ~]

[root@ost5ha1 ~]# rabbitmqctl cluster_status
Cluster status of node rabbit@ost5ha1 ...
[{nodes,[{disc,[rabbit@ost5ha1,rabbit@ost5ha2]}]},
 {running_nodes,[rabbit@ost5ha2,rabbit@ost5ha1]},
 {partitions,[]}]
...done.
[root@ost5ha1 ~]# 

step  4 :
chkconfig rabbitmq-server on

vim /etc/security/limits.conf 
rabbitmq        -       nofile  102400

su rabbitmq -s /bin/sh -c 'ulimit -n'

