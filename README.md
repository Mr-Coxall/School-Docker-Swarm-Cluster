# School-Docker-Swarm-Cluster

1. install ssh
  - ```BASH
    apt install openssh-server -y
    ```
2. install curl
  - ```BASH
    apt install curl -y
    ```
3. install docker
  - ```BASH
    curl -fsSL https://get.docker.com -o get-docker.sh
    sh get-docker.sh
    ```
4. repeat steps 1 to 3 on all nodes

5. install docker swarm on manager node
  - ```BASH
    docker swarm init --advertise-addr <MANAGER-IP>
    ```
6. add worker nodes
  - ```BASH
    docker swarm join --token SWMTKN-1-<token> <MANAGER-IP>:2377
    ```
