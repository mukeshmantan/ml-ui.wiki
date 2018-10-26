**Running Connector Cooler Docker**

docker run --name connector-cooler -d -p 0.0.0.0:9001:3330 -v /Users/liule/att/lei-connector-cooler/test:/Users/liule/att/lei-connector-cooler/test 10.138.0.4:8001/connector-cooler_db72eef0-88e8-4541-ac9c-54e77794bfdc:13

**Running UI in Background**

nohup python3 web.py &

**Testing Connector Cooler**

curl -X POST http://0.0.0.0:8081/connector-cooler --header 'Content-Type: application/json' --header 'Accept: application/json' -d  '{ "Image": "https://s3.amazonaws.com/acumos.iot.att/RB_camera_1_2018-09-19_1153.jpg" , "iccid" :123}'

**Load a Docker Tar File**

docker load -i connector-cooler_db72eef0-88e8-4541-ac9c-54e77794bfdc_13.tar

**Check Running Port** 

fuser 8001/tcp

**Kill a Port** 

fuser -k 9000/tcp

**Docker Tomcat**

docker run -it --rm -p 8888:8080  -d -v $(pwd)/webapps:/path/to/tomcat/webapps  tomcat:latest

**SCP Commands**

scp -r  cognitaopr@cognita-dev1-vm01-core:/home/cognitaopr/public_html/* /home/cognitaopr/simplehttp-server

**Memory Stats**

1. Statistics about memory usage on the Linux
cat /proc/meminfo

2.  Free ram
 free ram

3. Top 10 memory consumer
ps -eo pmem,pcpu,vsize,pid,cmd | sort -k 1 -nr | head -10

4. 6  Top CPU consuming processes
ps --sort=-pcpu | head -n 6
ps -Ao user,uid,comm,pid,pcpu,tty --sort=-pcpu | head -n 6

5. Top Memory + CPU consuming processes
 ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu | head