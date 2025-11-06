# School-Docker-Swarm-Cluster

- install ssh
  - ```BASH
    apt install openssh-server -y
    ```
- install curl
  - ```BASH
    apt install curl -y
    ```
- install docker
  - ```BASH
    curl -fsSL https://get.docker.com -o get-docker.sh
    sh get-docker.sh
    ```
- repeat on all nodes

- install docker swarm on master node
  - ```BASH
    docker swarm init --advertise-addr <MANAGER-IP>
    ```
- add worker nodes
  - ```BASH
    docker swarm join --token SWMTKN-1-<token> <MANAGER-IP>:2377
    ```
