Goal: Orchestration of Airavata Components:

[pull request](https://github.com/apache/airavata/pull/142)

[jira story](https://issues.apache.org/jira/browse/AIRAVATA-2562)

Step to build the whole system: [readme.md](https://github.com/satyamsah/airavata/blob/orch_kube/dev-tools/orchestration/kubernetes/README.md). Please do the following step by step.

I have used the dockerized app created by Jeffry. 

Task completed(11/20/2017):

1) Created deployment modules in Kubernetes for airavata-base, zookeeper, mariadb and rabbit mq.

2) The Kubernetes cluster was down. Invested time in rebuilding the cluster.

3) Earlier I was using only pods to do deployment and management which was not scalable solution. 

4) Now I have used `deployment` module for the scalability of airavata and load balancing.



