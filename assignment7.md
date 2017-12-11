fetching client gateway level logs for apache airavata.

Airavata is being used by many scientist from many university. Each university uses it own client gateway to connecting to api-gatway of airavata server. So ,my task is to analyze/fetch logs related to a particular client.
Here I will used ELK stack combning, Elasic search , logstash and Kibana.


completed task: 
1. deployed kafka caontainer
2. deployed elk stack 
3. Integrated the logs of Airavta(given by Marcus) with ELK Stack via kafka

Step to build the whole system:[readme.md](https://github.com/satyamsah/airavata/blob/elk_stack/dev-tools/elk_stack/README.md). Please do the follow step by step.

research:
1. analyzing airavata code to understand logs
2. Understood class level logs of airavata
3. able to retrieve class level logs using kibana interface
