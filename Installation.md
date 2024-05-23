A complete pDNSSOC deployment requires: 
  * A collector on the DNS server
  * The correlation solution (pDNSSOC)

## Collector 
_**!!! Installed in both the DNS sensor (pDNSSOC client) and pDNSSOC (pDNSSOC server) !!!**_
1. Create the user that will run the service:
    ```sh
    sudo useradd --system --no-create-home --shell /usr/sbin/nologin dnscollector
    ```
2. Define the version of the `go-dnscollector` that you want to install:

    A. Get the latest version:
    ```sh
    GO_DNSCOLLECTOR_VERSION=$(curl -s https://api.github.com/repos/dmachard/go-dnscollector/releases/latest | grep '"tag_name":' | sed -E 's/.*"([^"]+)".*/\1/' | sed 's/^v//')
    ```

    B. Manually check https://github.com/dmachard/go-dnscollector/releases/ and define the variable:
    ```sh
    GO_DNSCOLLECTOR_VERSION=X.X.X
    ```

3. Install `go-dnscollector`
    ```sh
    curl -LO  "https://github.com/dmachard/go-dnscollector/releases/download/v${GO_DNSCOLLECTOR_VERSION}/go-dnscollector_${GO_DNSCOLLECTOR_VERSION}_linux_amd64.tar.gz" && \
    tar xvf "go-dnscollector_${GO_DNSCOLLECTOR_VERSION}_linux_amd64.tar.gz" && \
    mv go-dnscollector /usr/bin/
    ```
4. Adjust the permissions for the user to be able to run go-dnscollector:
    ```sh
    chown dnscollector:dnscollector /usr/bin/go-dnscollector
    chmod +x /usr/bin/go-dnscollector
    chcon -t bin_t /usr/bin/go-dnscollector
    ```
5. Adjust the configuration file, which is automatically generated as config.yml using the following templates:

    A. For the DNS sensor (pDNSSOC client) use the [client template](../tree/main/files/configuration/dnscollector/client.yml).

    B. For pDNSSOC (pDNSSOC server) use the [server template](../tree/main/files/configuration/dnscollector/server.yml). You also need to create the directories and files:
    ```sh
    mkdir -p /etc/dnscollector/ /var/dnscollector/matches /var/dnscollector/alerts /etc/pdnssoccli
    touch /var/dnscollector/alerts/matches.json /var/dnscollector/misp_ips.txt /var/dnscollector/misp_domains.txt
    chown -R dnscollector:dnscollector /etc/dnscollector/ /var/dnscollector
    ```

6. Create the directory with the correct permissions and move the configuration file into it.
    ```sh
    mkdir /etc/dnscollector
    mv config.yml /etc/dnscollector
    chown -R dnscollector:dnscollector /etc/dnscollector
    ```
7. Execute the collector:

    A. Configure the [collector as a service](../tree/main/files/configuration/dnscollector/dnscollector.service):
    ```sh
    vim /etc/systemd/system/dnscollector.service
    systemctl daemon-reload
    systemctl start dnscollector
    systemctl enable dnscollector
    systemctl status dnscollector
    journalctl -u dnscollector
    ```
    B. Start the collector manually:
    ```sh
    go-dnscollector -c /etc/dnscollector/config.yml
    ```

## Correlator 
!!! Installed in the pDNSSOC instance (pDNSSOC server) !!!

### Direct
<!---
0. Ensure the following requirements are installed:
  * python3
  * supervisor
  * superfsmon
-->


1. Copy the [postrotate script](../tree/main/files/configuration/dnscollector/postrotate_query.sh) to `/var/dnscollector/postrotate_query.sh`
2. Ensure that the collecting port set in the previous step is accessible and the port open. For exmaple:
    ```sh
    sudo firewall-cmd --zone=public --add-port=7001/tcp --permanent
    sudo firewall-cmd --zone=public --add-port=7001/udp --permanent
    sudo firewall-cmd --reload
    ```
3. Install `pdnssoc-cli`
    ```sh
    sudo yum install python3-pip
    pip3 install pdnssoc-cli
    ```
4. Create the pdnssoccli configuration file (`pdnssoccli.yml`) under `/etc/pdnssoccli` and modify it based on the [pdnssoccli template](../tree/main/files/configuration/pdnssoccli/pdnssoccli.yml). For details, see the [configuration documentation](./configuration).

<!---
(Create the pdnssoccli configuration file (`pdnssoccli.yml`) under `/etc/pdnssoccli` or any preferred location. If you choose a different location, specify the path when using the command later (refer [here](https://github.com/CERN-CERT/pdnssoc-cli#usage)). Modify the configuration file based on the [pdnssoccli template](../tree/main/files/configuration/pdnssoccli/pdnssoccli.yml). For details, see the [configuration documentation](./configuration).)
-->

5. Install `supervisor` tooling
    ```sh
    pip3 install supervisor superfsmon
    ```
6.  Create the supervisord configuration file (`supervisord.conf`) under `/etc/pdnssoccli` and modify it based on the [template](../tree/main/files/configuration/supervisor/supervisord.conf). Finally, launch `supervisord`.
    ```ssh
    supervisord -c /etc/pdnssoccli/supervisord.conf
    ```
7. That's it. Alerts can be found at `/var/dnscollector/alerts`.

### Docker
All of the previous steps for the server part can be automated using the dockerized pdnssoc version:

1. Install `docker`, `docker-compose` and `git`.
2. Define the version of the `pdnssoc` that you want to install:
  * Manually check https://github.com/CERN-CERT/pDNSSOC/releases/ and define the variable:
    ```sh
    LATEST_RELEASE_TAG=X.X.X
    ```

  * Get the latest version:
    ```sh
    LATEST_RELEASE_TAG=$(curl -s https://api.github.com/repos/CERN-CERT/pDNSSOC/releases/latest | grep '"tag_name":' | sed -E 's/.*"([^"]+)".*/\1/' | sed 's/^v//')
    ```
3. Fetch pdnssoc:
    ```sh
    git clone --depth 1 --branch v$LATEST_RELEASE_TAG https://github.com/CERN-CERT/pDNSSOC.git
    ```
4. `cd files/docker`
5. Populate `pdnssoccli.yml` according to the [configuration documentation](./configuration).
6. Run `docker-compose up`

In case you need to re-build the image, please use the following (after adjusting the tags to match the latest dependency versions):
```sh
cd files/docker
docker build . -t pdnssoc --build-arg GO_DNSCOLLECTOR_VERSION="0.35.0" --build-arg PDNSSOC_CLI_VERSION="v0.0.2"
```

## Important directories
* `/var/dnscollector/queries/`: One of the default flows for the receiving dns collector is compressing and storing the unfiltered DNS traffic for future correlation. In this directory you will find multiple archives per day hosting the aggregated received DNS traffic.
* `/var/dnscollector/matches/`: DNS log entries matching the IOC lists defined during ingestion. These files are afterwards enriched with threat intelligence data and stored in `/var/dnscollector/alerts/`.
* `/var/dnscollector/alerts/`: JSON files ready to be ingested in logging and alerting systems (e.g. Opensearch) or consumed by tools to generate notifications.
* `/var/dnscollector/misp_domains.txt`: New-line separated file with malicious domains fetched by MISP servers defined in `/etc/dnscollector/pdnssoccli.yml`. Those are used for DNS request correlation.
* `/var/dnscollector/misp_domains.txt`: New-line separated file with malicious IPs fetched by MISP servers defined in `/etc/dnscollector/pdnssoccli.yml`. Those are used for DNS response correlation.
