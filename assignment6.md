Goal: Orchestration of Airavata Components:

[pull request](https://github.com/apache/airavata/pull/142)

[jira story](https://issues.apache.org/jira/browse/AIRAVATA-2562)

install kubernetes management plane and make sure kubernetes is running properly

Use the link to install kubenetes using kubeadm

I have 3 slave nodes with 1 master

deploy airavata using kubenrnetes

login into master node

git clone https://github.com/satyamsah/airavata.git

cd airavata

git checkout orchestration

cd dev-tools/orchestration/kubernetes/airavata-setup/

kubectl create -f rmq-rc.yml

kubectl create -f mq-svc.yml

kubectl create -f mariadb-rc.yml

kubectl create -f zookeeper-rc.yml

kubectl create -f airavata-base.yml

kubectl create -f airavata-all-rc.yml

kubectl create -f airavata-all-svc.yml