# CodeAlpha_NetworkIDS

## 📌 Overview
This project is part of the **CodeAlpha Cyber Security Internship**.  
**Task 4: Network Intrusion Detection System (NIDS)**  

We set up **Suricata** as a network-based intrusion detection system to:  
- Capture & analyze live traffic  
- Detect malicious activities (e.g., ICMP pings, SSH brute-force, HTTP requests)  
- Generate alerts when suspicious behavior occurs  
- Monitor traffic continuously  
- (Optional) Visualize results with dashboards such as Kibana/Grafana  

---

## 🛠 Setup  

### 1. Install Suricata
```bash
sudo apt update && sudo apt install suricata -y
```
### 2. Configure Suricata

The main configuration file is: 
```bash 
  /etc/suricata/suricata.yaml
```

We modified the following:

HOME_NET → set to your local network (e.g., 192.168.1.0/24)

default-rule-path → points to /etc/suricata/rules

rule-files → added local.rules for custom rules

af-packet / interface → changed to the correct network interface (find it with ifconfig or ip a)

### 3. Create Local Rules
create the file 
```bash
sudo vim /etc/suricata/rules/local/rules
```

Exemple rules : 

```bash
# Detect ICMP (ping)
alert icmp any any -> any any (msg:"ICMP Ping detected"; sid:1000001; rev:1;)

# Detect HTTP traffic
alert tcp any any -> any 80 (msg:"HTTP traffic detected"; sid:1000002; rev:1;)

# Detect SSH connection attempts
alert tcp any any -> any 22 (msg:"SSH connection attempt"; sid:1000003; rev:1;)

```

### 4. Test Configuration

Run: 

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -v

```
If everything is correct, you’ll see:
```bash

Configuration provided was successfully loaded. Exiting.
```
### 5. Start Suricata

```bash
sudo systemctl start suricata
sudo systemctl enable suricata

```

### 6. Check Alerts

Alerts are stored in:

```bash
/var/log/suricata/fast.log
/var/log/suricata/eve.json
```

## 📊 Elasticsearch Integration (ELK Stack)

To extend the Suricata NIDS with visualization, we integrated it into the **ELK Stack (Elasticsearch, Logstash, Kibana)**.

### Setup
1. **Install Docker & Docker Compose**
  ```bash
      sudo apt update && sudo apt install -y docker.io docker-compose
  ```
2. **Clone this repository and go to the ELK folder**
```bash
    git clone https://github.com/<your-username>/CodeAlpha_NetworkIDS.git
    cd CodeAlpha_NetworkIDS/elk

```
3. **Launch ELK stack**
```bash
    docker-compose up -d

    Elasticsearch → http://localhost:9200
    Kibana → http://localhost:5601
```
4. **Make sure Suricata writes to /var/log/suricata/eve.json**
  In /etc/suricata/suricata.yaml:
  ```yaml
    outputs:
    - eve-log:
        enabled: yes
        filetype: regular
        filename: /var/log/suricata/eve.json
        types:
          - alert
          - dns
          - http
          - tls
          - ssh
  ```