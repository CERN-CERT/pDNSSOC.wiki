<p align="center">
  <img src="https://github.com/CERN-CERT/pDNSSOC/assets/1295367/a4173633-820e-4da3-9d81-19f222b67ae3" width="30%" height="30%" />
</p>

pDNSSOC is a minimalistic component allowing DNS data to be centrally collected, and correlated with malicious domains / IPs from a MISP instance.

## Installation overview

A complete pDNSSOC deployment requires: 
  * Access to a MISP instance (URL + API key are needed)
  * A source of DNS data, for example:
    - `dnstap` files (typically rsync'ed of SSH)
    - a DNS server with a `go-dnscollector` sender 
  * A pDNSSOC server: a `go-dnscollector` receiver + pDNSSOC 

## pDNSSOC server

### go-dnscollector receiver

1. Create the user that will run the service:
    ```sh
    sudo useradd --system --no-create-home --shell /usr/sbin/nologin dnscollector
    ```
2. Define the version of the `go-dnscollector` that you want to install:

Get the latest version of `go-dnscollector`:

   ```sh
    GO_DNSCOLLECTOR_VERSION=$(curl -s https://api.github.com/repos/dmachard/go-dnscollector/releases/latest | grep '"tag_name":' | sed -E 's/.*"([^"]+)".*/\1/' | sed 's/^v//')
   ```

3. Install `go-dnscollector`

    ```sh
    curl -LO  "https://github.com/dmachard/go-dnscollector/releases/download/v${GO_DNSCOLLECTOR_VERSION}/go-dnscollector_${GO_DNSCOLLECTOR_VERSION}_linux_amd64.tar.gz" && \
    tar xvf "go-dnscollector_${GO_DNSCOLLECTOR_VERSION}_linux_amd64.tar.gz" && \
    mv go-dnscollector /usr/bin/
    ```
4. Adjust the permissions for the user and create the directories needed to be able to run `go-dnscollector`:

    ```sh
    chmod +x /usr/bin/go-dnscollector
    chcon -t bin_t /usr/bin/go-dnscollector
    mkdir /etc/dnscollector
    mkdir /var/dnscollector
    chown dnscollector:dnscollector /usr/bin/go-dnscollector
    chown -R root:dnscollector /etc/dnscollector
    chown root:dnscollector /var/dnscollector
    mkdir -p /var/dnscollector/alerts /var/dnscollector/queries /var/dnscollector/matches
    touch /var/dnscollector/alerts/matches.json /var/dnscollector/misp_ips.txt /var/dnscollector/misp_domains.txt /var/dnscollector/queries/queries.json /var/dnscollector/alerts_db.txt /var/dnscollector/matches/matches_domains.json /var/dnscollector/matches/matches_ips.json
    chown -R dnscollector:dnscollector /var/dnscollector/ && sudo chmod -R u+rw /var/dnscollector/

    setcap cap_net_raw=eip /usr/bin/go-dnscollector
    ```

5. Adjust the configuration file, which is automatically generated as config.yml using the following templates:

    ```sh
    curl -o /etc/dnscollector/config.yml https://raw.githubusercontent.com/CERN-CERT/pDNSSOC/main/files/configuration/dnscollector/server.yml
    vi /etc/dnscollector/config.yml
    chown -R dnscollector:dnscollector /etc/dnscollector/ && sudo chmod -R u+rw /etc/dnscollector/
    ```
 
6. Test the configuration file to make sure it doesn't have typos:

    ```sh
    go-dnscollector -config /etc/dnscollector/config.yml -test-config
    ```
7. Execute the collector:

Configure the [collector as a service](../tree/main/files/configuration/dnscollector/dnscollector.service):

   ```sh
    curl -o /etc/systemd/system/dnscollector.service https://raw.githubusercontent.com/CERN-CERT/pDNSSOC/main/files/configuration/dnscollector/dnscollector.service
    systemctl daemon-reload
    systemctl start dnscollector
    systemctl enable dnscollector
   ```

For debugging purposes, it is possible to start `go-dnscollector` manually 

   ```sh
    go-dnscollector -config /etc/dnscollector/config.yml
   ```

8. Ensure that the collecting port set in the [configuration file](../tree/main/files/configuration/dnscollector/server.yml) is accessible and the port open. For example:
    ```sh
    sudo firewall-cmd --zone=public --add-port=7001/tcp --permanent
    sudo firewall-cmd --zone=public --add-port=7001/udp --permanent
    sudo firewall-cmd --reload
    ```
### pDNSSOC

<!---
0. Ensure the following requirements are installed:
  * python3
  * python3-pip
-->

1. Create the pdnssoc directory with the right permissions.
    ```sh
    mkdir /etc/pdnssoccli
    chown root:dnscollector /etc/pdnssoccli 
    ```

2. Install `pdnssoc-cli`
    ```sh
    pip3 install git+https://github.com/safer-trust/pdnssoc-cli.git@topic/packaging
    ```
3. Create the pdnssoccli configuration file (`pdnssoccli.yml`) under `/etc/pdnssoccli` and modify it based on the [pdnssoccli template](../tree/main/files/configuration/pdnssoccli/pdnssoccli.yml). For details, see the [configuration documentation](./configuration).

     ```sh
     curl -o /etc/pdnssoccli/pdnssoccli.yml https://raw.githubusercontent.com/CERN-CERT/pDNSSOC/main/files/configuration/pdnssoccli/pdnssoccli.yml
     vi /etc/pdnssoccli/pdnssoccli.yml
    
     ```
<!---
(Create the pdnssoccli configuration file (`pdnssoccli.yml`) under `/etc/pdnssoccli` or any preferred location. If you choose a different location, specify the path when using the command later (refer [here](https://github.com/CERN-CERT/pdnssoc-cli#usage)). Modify the configuration file based on the [pdnssoccli template](../tree/main/files/configuration/pdnssoccli/pdnssoccli.yml). For details, see the [configuration documentation](./configuration).)
-->
4. Create the cronjob to automate correlation and alerting:
     ```sh
     curl -o /etc/cron.d/pdnssoccli.cron https://raw.githubusercontent.com/CERN-CERT/pDNSSOC/main/files/configuration/pdnssoccli/pdnssoccli.cron
     chown -R dnscollector:dnscollector /etc/pdnssoccli/ && chmod -R u+rw /etc/pdnssoccli/
     systemctl restart crond
     ```

## go-dnscollector sender (DNS server side)

1. Create the user that will run the service:
    ```sh
    sudo useradd --system --no-create-home --shell /usr/sbin/nologin dnscollector
    ```
2. Define the version of the `go-dnscollector` that you want to install:

Get the latest version of `go-dnscollector`:
    ```sh
    GO_DNSCOLLECTOR_VERSION=$(curl -s https://api.github.com/repos/dmachard/go-dnscollector/releases/latest | grep '"tag_name":' | sed -E 's/.*"([^"]+)".*/\1/' | sed 's/^v//')
    ```

3. Install `go-dnscollector`
    ```sh
    curl -LO  "https://github.com/dmachard/go-dnscollector/releases/download/v${GO_DNSCOLLECTOR_VERSION}/go-dnscollector_${GO_DNSCOLLECTOR_VERSION}_linux_amd64.tar.gz" && \
    tar xvf "go-dnscollector_${GO_DNSCOLLECTOR_VERSION}_linux_amd64.tar.gz" && \
    mv go-dnscollector /usr/bin/
    ```
4. Adjust the permissions for the user and create the directories needed to be able to run `go-dnscollector`:
    ```sh
    chmod +x /usr/bin/go-dnscollector
    chcon -t bin_t /usr/bin/go-dnscollector
    mkdir /etc/dnscollector
    mkdir /var/dnscollector
    chown dnscollector:dnscollector /usr/bin/go-dnscollector
    chown -R root:dnscollector /etc/dnscollector
    chown root:dnscollector /var/dnscollector
    touch /var/dnscollector/queries.json
    setcap cap_net_raw=eip /usr/bin/go-dnscollector
    ```

5. Adjust the configuration file, which is automatically generated as config.yml using the following templates:

    ```sh
    mkdir /etc/dnscollector
    curl -o /etc/dnscollector/config.yml https://raw.githubusercontent.com/CERN-CERT/pDNSSOC/main/files/configuration/dnscollector/client.yml
    vi /etc/dnscollector/config.yml
    ```
 
6. Test the configuration file to make sure it doesn't have typos:
    ```sh
    go-dnscollector -config /etc/dnscollector/config.yml -test-config
    ```
7. Execute the collector:

Configure the [collector as a service](../tree/main/files/configuration/dnscollector/dnscollector.service):
    ```sh
    curl -o /etc/systemd/system/dnscollector.service https://raw.githubusercontent.com/CERN-CERT/pDNSSOC/main/files/configuration/dnscollector/dnscollector.service
    systemctl daemon-reload
    systemctl start dnscollector
    systemctl enable dnscollector
    ```

For debugging purposes, it is possible to start `go-dnscollector` manually 
    ```sh
    go-dnscollector -config /etc/dnscollector/config.yml
    ```

## Testing and debugging pDNSSOC

* Check if the service is running and its logs:

```sh
# systemctl status dnscollector
# journalctl -u dnscollector -f
```

* Check if the process is running:
```sh
# ps -aux | grep dnscollector
dnscoll+   37571  0.0  1.1 1395372 40108 ?       Ssl  May23   2:03 /usr/bin/go-dnscollector -c /etc/dnscollector/config.yml
```
* Check if the connection has been established. We will use the port [7001](../tree/main/files/configuration/dnscollector/server.yml#L21) as example:

    A. From the DNS sensor:
    ```sh
    # netstat -putan | grep 7001
    tcp        0      0 IP_DNS:59450            IP_PDNSSOC:7001         ESTABLISHED 37571/go-dnscollect 
    ```
    B. From pDNSSOC:
    ```sh
    # netstat -putan | grep 7001
    tcp6       0      0 :::7001                 :::*                    LISTEN      19378/go-dnscollect 
    tcp6       0      0 IP_PDNSSOC:7001         IP_DNS:59450            ESTABLISHED 19378/go-dnscollect
    ```
* Check if the pDNSSOC collector is receiving logs:
```sh
# tail /var/dnscollector/queries.json
# tcpdump -i eth0 -A port 7001
```

* Check the location where pDNSSOC was installed:
```sh
# pip show pdnssoc-cli
```
* Verify that the pDNSSOC command line tool works
```sh
# pdnssoc-cli fetch-iocs
# pdnssoc-cli correlate
# pdnssoc-cli alert
```
* Verify that pdnssoccli.yml has a right format
```sh
# pip install yamllint
# yamllint /etc/pdnssoccli/pdnssoccli.yml
```
* Check if the IOCs could be fetched from MISP
```sh
# tail /var/dnscollector/misp_domains.txt 
# tail /var/dnscollector/misp_ips.txt 
```
* Test a malicious domain resolution to check that the alerts are created. You can use any domain from the misp_domains.txt, 
```sh
# dig @IP_DNS maliciousdomain.com
# cat /var/dnscollector/queries.json | grep maliciousdomain.com
```

### DNS Server (for testing)

To set up a test environment, you can easily deploy a Bind9 DNS server by following the steps outlined below. Please note that the provided template and installation instructions are intended for testing purposes only and are **NOT** suitable for a production environment. For best practices and production setups, please refer to the [Official Documentation](https://kb.isc.org/docs/bind-best-practices-recursive).

1. Install Bind9 
    ```sh
    dnf copr enable isc/bind
    yum install isc-bind
    ```
2. Create log directory and edit the `name.conf` file using the [template](../tree/main/files/configuration/test_lab/named.conf)
    ```sh
    mkdir -p /var/log/named 
    chown named:named /var/log/named 
    curl -o /etc/opt/isc/scls/isc-bind/named.conf https://raw.githubusercontent.com/CERN-CERT/pDNSSOC/main/files/configuration/test_lab/named.conf
    vim /etc/opt/isc/scls/isc-bind/named.conf
    chown named:named /etc/opt/isc/scls/isc-bind/named.conf
    sudo -u named /opt/isc/isc-bind/root/usr/bin/named-checkconf /etc/opt/isc/scls/isc-bind/named.conf
    ```
3. Start and enable the DNS service
    ```sh
    systemctl start isc-bind-named
    systemctl enable isc-bind-named
    systemctl status isc-bind-named
    ```
4. Open the internal firewall if you want to resolve domains from other instances
    ```sh
    systemctl start firewalld
    systemctl enable firewalld
    firewall-cmd --permanent --add-service=dns
    firewall-cmd --reload
    firewall-cmd --list-all
    ```
### Test installation

* Check that the DNS can resolve domains. 
```sh
host1# dig @IP_DNS maliciousdomain.com
dns# /opt/isc/isc-bind/root/usr/bin/dnstap-read /var/log/named/dnstap.log 
27-May-2024 17:57:01.255 CQ IP_HOST1:47263 -> IP_DNS:53 UDP 49b maliciousdomain.com/IN/A
```
