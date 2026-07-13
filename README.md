# Install Prometheus:
--------------------------------------------
1. create one EC2 instance with: t3.medium

2. gor to 

   cd /opt/
3. Directly download on the Linux terminal by using wget

   wget https://github.com/prometheus/prometheus/releases/download/v3.13.1/prometheus-3.13.1.linux-amd64.tar.gz

4. Need to extract the file
  
   tar -xf tar -xf prometheus-3.13.1.linux-amd64.tar.gz

5. Change the name of the file:
   
   mv prometheus-3.13.1.linux-amd64 Prometheus

6. Now got to Prometheus folder and see Prometheus files.


# Note: But we will do systemctl also: search google like Prometheus system service file

[Unit]
Description=Prometheus Server
Documentation=https://prometheus.io/docs/introduction/overview/
After=network-online.target

[Service]
Restart=on-failure
ExecStart=/opt/prometheus/prometheus --config.file=/opt/prometheus/prometheus.yml

[Install]
WantedBy=multi-user.target


1. how to create systemctl:
   
   vim /etc/systemd/system/Prometheus.service

   enter in keyboard 'i' it means insert mode and after that copy the service file, and again enter 'esc' (escape mode), enter ':' finally enter 'wq!'

2. systemctl start prometheus
   
          or
   if you want to restart the Prometheus use below cmd
   
   systemctl daemon-reload

3. systemctl status Prometheus

4. systemctl enable Prometheus

5. The below CMD show which port is opend:

   netstat -lntp

6. Take promethus public IP address and Prometheus port number: 9090

   ex: 32.236.42.9:9090  (search in google)