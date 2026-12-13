# **Eksctl Installation & EKS Cluster Setup Steps**

### **Step 1: Check whether the AWS CLI is installed and configured on your EC2 instance**

* **Amazon Linux:** The AWS CLI is already installed by default. Configure it by running:
  ```bash
  aws configure
  ```

* **Ubuntu:** Install the AWS CLI first (see Step 2), then configure it by running:
  ```bash
  aws configure
  ```

---

### **Step 2: Install Unzip and AWS CLI (Ubuntu)**

Install `unzip` first:
```bash
sudo apt install unzip -y
```

Install the AWS CLI:
```bash
curl -fsSL https://amazonaws.com | sudo bash -s -- --system
```

Verify the installation:
```bash
aws --version
```

---

### **Step 3: Install eksctl**

Download and extract `eksctl`:
```bash
curl --silent --location "https://github.com(uname -s)_amd64.tar.gz" | tar xz -C /tmp
```

Move the binary to `/usr/local/bin`:
```bash
sudo mv /tmp/eksctl /usr/local/bin
```

Verify the version:
```bash
eksctl version
```

---

### **Step 4: Install kubectl**

Download the `kubectl` binary:
```bash
curl -LO "https://k8s.io"
```

Make it executable and move it to `/usr/local/bin/`:
```bash
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

Verify the client version:
```bash
kubectl version --client
```

---

### **Step 5: Create EKS Cluster (Without Node Group)**

```bash
eksctl create cluster \
  --name vcube \
  --region ap-southeast-1 \
  --version 1.32 \
  --zones ap-southeast-1a,ap-southeast-1b \
  --without-nodegroup
```

---

### **Step 6: Associate the IAM OIDC Provider**

To enable and use AWS IAM roles for Kubernetes service accounts on your EKS cluster, create and associate the OIDC identity provider:

```bash
eksctl utils associate-iam-oidc-provider \
  --cluster vcube \
  --region ap-southeast-1 \
  --approve
```

---

### **Step 7: Check Whether the EKS Cluster Was Created**

Using `eksctl`:
```bash
eksctl get cluster --region ap-southeast-1
```

Or using the AWS CLI:
```bash
aws eks list-clusters --region ap-southeast-1
```

---

### **Step 8: Update the kubeconfig File**

```bash
aws eks update-kubeconfig \
  --region ap-southeast-1 \
  --name vcube
```

---

### **Step 9: Verify the Cluster Connection**

```bash
kubectl cluster-info
```

---

### **Step 10: Create Node Group for the EKS Cluster**

```bash
eksctl create nodegroup \
  --cluster vcube \
  --region ap-southeast-1 \
  --name vcube-ng-public1 \
  --node-type t3.small \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 4 \
  --node-volume-size 20 \
  --ssh-access \
  --ssh-public-key eks \
  --managed \
  --asg-access \
  --external-dns-access \
  --full-ecr-access \
  --appmesh-access \
  --alb-ingress-access
```

---

### **Step 11: Check Whether the Node Group Was Created**

Using `eksctl`:
```bash
eksctl get nodegroup \
  --cluster vcube \
  --region ap-southeast-1
```

Or using the AWS CLI:
```bash
aws eks list-nodegroups \
  --cluster-name vcube \
  --region ap-southeast-1
```

---

### **Step 12: Check Whether Worker Nodes Joined the Cluster**

```bash
kubectl get nodes
```

---

### **Step 13: Get More Node Details**

```bash
kubectl get nodes -o wide
```

---

### **Step 14: Check System Pods**

```bash
kubectl get pods -A
```
