pull request : https://github.com/apache/airavata/pull/132

jira story: https://issues.apache.org/jira/browse/AIRAVATA-2562


deploy airavata using kubenrnetes

git clone https://github.com/satyamsah/airavata.git

cd airavata

git checkout orchestration

cd dev-tools/orchestration/kubernetes/airavata-setup/

kubectl create -f airavata-mq.yml

kubectl create -f airavata-base.yml

kubectl create -f airavata-all-rc.yml

kubectl create -f airavata-all-svc.yml