# Kubernetes Task

## 1. Cluster Setup

- **Environment:**  
  **Virtualization:** Oracle VirtualBox  
- **VM Configuration:**  
  - Master Node: `192.168.56.101`  
  - Worker Node: `192.168.56.102`  
  - 2 CPU, 2 GB RAM for each Node
- **OS:** CentOS Stream 10  
- **Kubernetes Distribution:** K3s  
- **Network Setup:** Host-Only Adapter   
  - Allows host machine to access nodes  
  - Internal communication between nodes without external internet dependency


- **Steps to Create Cluster:**
  1. Install K3s on the master node:
     ```bash
     curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--node-ip 192.168.56.101" sh -
     ```
  2. Retrieve the master join token:
     ```bash
     sudo cat /var/lib/rancher/k3s/server/node-token
     ```
  3. Install K3s agent on the worker node:
     ```bash
     curl -sfL https://get.k3s.io | K3S_URL=https://192.168.56.101:6443 K3S_TOKEN=<TOKEN> INSTALL_K3S_EXEC="--node-ip 192.168.56.102" sh -
     ```
  4. Verify nodes:
     ```bash
     sudo k3s kubectl get nodes -o wide
     ```

- **Access Restriction:**
  - Configured firewall to allow API access only from the master IP:
    ```bash
    sudo firewall-cmd --permanent --remove-port=6443/tcp
    sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.56.101" port protocol="tcp" port="6443" accept'
    sudo firewall-cmd --reload
    ```
- **Issues Faced and How I Solved Them**
  - Worker Node Join Issue:
    - Error in logs: Node password rejected, duplicate hostname
    - Cause: Worker & Master both named vbox
    - Solution:
    - Reinstalled k3s agent with --with-node-id to ensure unique name.


---


