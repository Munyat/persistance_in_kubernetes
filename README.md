# 📦 Persisting Data in Kubernetes (EKS)

## 📌 Overview

This project demonstrates **data persistence in Kubernetes** using AWS EKS. We explore:

- Ephemeral storage (default behavior)
- Manual AWS EBS volume attachment
- Volume mounting (overwrites container files)
- PersistentVolumeClaim (PVC) with dynamic provisioning
- ConfigMaps for configuration persistence

We also troubleshoot real‑world issues like missing EBS CSI driver permissions and learn how to fix them.

---

# 🚀 1. Environment Setup

## 🔧 Install Required Tools

```bash
# AWS CLI
sudo apt update
sudo apt install awscli -y

# kubectl
curl -LO "https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/

# eksctl
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
```

## 🔐 Configure AWS

```bash
aws configure
```

## ☁️ Create EKS Cluster

```bash
eksctl create cluster \
  --name my-eks-cluster \
  --region us-east-1 \
  --nodegroup-name standard-workers \
  --node-type t3.medium \
  --nodes 2
```

![EKS Console](screenshots/aws_eks_console.png)

## 🔗 Connect kubectl

```bash
aws eks update-kubeconfig --name my-eks-cluster --region us-east-1
kubectl get nodes
```

![Nodes Ready](screenshots/Screenshot_1.png)

The EBS CSI driver pods may initially crash due to missing IAM permissions – we'll fix that later.

![EBS CSI Pods](screenshots/Screenshot_2.png)

---

# 🧪 2. Part 1 – Nginx Without Volume (Ephemeral)

```bash
kubectl apply -f yaml_files/nginx-deployment.yaml
kubectl get pods -o wide
```

![Pods Running](screenshots/Screenshot_3_and_4.png)

```bash
kubectl exec -it <pod-name> -- bash
ls /etc/nginx/conf.d
cat /etc/nginx/conf.d/default.conf
```

![Nginx Config](screenshots/Screenshot_5_and_6.png)

---

# 🧪 3. Part 2 – Raw AWS EBS Volume (Manual)

Find a node’s availability zone:

```bash
kubectl get pods -o wide
kubectl describe node <node-name> | grep -i "topology.kubernetes.io/zone"
```

![Node AZ](screenshots/Screenshot_7.png)

Create an EBS volume in that AZ:

```bash
aws ec2 create-volume --availability-zone us-east-1a --size 10 --volume-type gp2
```

![EBS CLI](screenshots/Screenshot_8_commandline.png)
![EBS Console](screenshots/Screenshot_8_aws_ebs_console.png)

Deploy a deployment that uses this volume (without mount):

```bash
kubectl apply -f yaml_files/nginx-deployment-ebs.yaml
kubectl get pods -o wide
```

![EBS Pod](screenshots/Screenshot_9.png)

```bash
kubectl describe pod <pod-name>
kubectl describe deployment nginx-deployment-ebs
```

![Describe Pod](screenshots/Screenshot_10.png)
![Describe Deployment](screenshots/Screenshot_11.png)

---

# 🧪 4. Part 3 – Volume Mount (Breaking Nginx)

Now we mount the volume to `/usr/share/nginx/html`, which erases the original Nginx welcome page.

```bash
kubectl apply -f yaml_files/nginx-deployment-mounted.yaml
kubectl get pods -o wide
```

![Mounted Pod](screenshots/Screenshot_12.png)

Port‑forward and access the page:

```bash
kubectl port-forward pod/<pod-name> 8080:80
```

![403 Error](screenshots/Screenshot_13.png)

---

# 🧪 5. Part 4 – PersistentVolumeClaim (PVC) with Dynamic Provisioning

## 🔧 Fix EBS CSI Driver (if needed)

On a fresh EKS cluster, the EBS CSI driver may not have IAM permissions, causing controller pods to crash.

```bash
# Create IAM service account with required permissions
eksctl create iamserviceaccount \
  --name ebs-csi-controller-sa \
  --namespace kube-system \
  --cluster my-eks-cluster \
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy \
  --approve \
  --override-existing-serviceaccounts

# (Re)install the add-on
eksctl create addon --cluster my-eks-cluster --name aws-ebs-csi-driver
```

After a few minutes, check the controller pods:

```bash
kubectl get pods -n kube-system | grep ebs-csi
```

All should be `Running`.

## ✅ Create a PVC

```bash
kubectl apply -f yaml_files/nginx-pvc.yaml
kubectl get pvc
kubectl describe pvc nginx-volume-claim
```

![PVC Pending](screenshots/Screenshot_17.png)
![No PV Yet](screenshots/Screenshot_18.png)

## 🔗 Create a Deployment that uses the PVC

```bash
kubectl apply -f yaml_files/nginx-deployment-pvc.yaml
kubectl get pods -o wide
```

![PVC Pod](screenshots/Screenshot_19.png)

Check the PVC and PV status:

```bash
kubectl get pvc
kubectl get pv
```

![PVC Bound + PV Created](screenshots/Screenshot_21_and_22.png)

Now test the volume (403):

```bash
POD=$(kubectl get pods -l tier=frontend -o jsonpath='{.items[0].metadata.name}')
kubectl exec -it $POD -- rm /usr/share/nginx/html/index.html
kubectl port-forward pod/$POD 8080:80
```

The browser shows **403 Forbidden** – the volume is mounted and writable.

---

# 🧪 6. Part 5 – ConfigMap (Configuration Persistence)

First, deploy a plain Nginx deployment (without volume) to see the default page:

```bash
kubectl apply -f yaml_files/nginx-deployment-plain.yaml
kubectl port-forward deployment/nginx-deployment 8080:80
```

![Default Nginx](screenshots/Screenshot_23.png)
![Command Line](screenshots/Screenshot_23_commandline.png)

Create a ConfigMap containing an `index.html` file:

```bash
kubectl apply -f yaml_files/nginx-configmap.yaml
kubectl get cm
```

![ConfigMap Created](screenshots/Screenshot_25.png)

Update the deployment to use the ConfigMap as a volume:

```bash
kubectl apply -f yaml_files/nginx-deployment-cm.yaml
```

Now exec into the pod and see that `index.html` is a symlink to the ConfigMap data:

```bash
kubectl exec -it <pod-name> -- ls -ltr /usr/share/nginx/html
```

![Symlink](screenshots/Screenshot_26.png)

Edit the ConfigMap to change the HTML content:

```bash
kubectl edit cm website-index-file
```

![Edit Command](screenshots/Screenshot_27_kubectl_edit_command_line_commands.png)

After a short delay, the page updates automatically (no pod restart needed):

![Updated Page](screenshots/Screenshot_27_web_inde.html.png)

If you wish to restart the deployment (e.g., to force an immediate update):

```bash
kubectl rollout restart deploy nginx-deployment
```

![After Restart](screenshots/Screenshot_28.png)
![Page After Restart](screenshots/Screenshot_29_browser.png)

---

# 🧠 7. Key Learnings

| Concept | Takeaway |
|--------|----------|
| **Ephemeral storage** | Container files are lost when the pod is recreated. |
| **Volume mount** | Mounting an empty volume overwrites existing directory content (leads to 403 if it's the web root). |
| **Manual EBS** | Requires manual AZ matching and volume ID, error‑prone. |
| **PVC + StorageClass** | `WaitForFirstConsumer` ensures volume is created in the pod’s AZ; dynamic provisioning eliminates manual steps. |
| **EBS CSI Driver** | Must have IAM permissions (via service account) to call AWS APIs. |
| **ConfigMap** | Allows live configuration updates without rebuilding images; mounted files are read‑only and update automatically. |
| **Cleanup** | Deleting Kubernetes objects does not always delete underlying cloud resources (EBS volumes). Always verify. |

---

# 🧹 8. Cleanup (Important)

## 🔹 Delete Kubernetes Resources

```bash
kubectl delete deployment --all
kubectl delete pvc --all
kubectl delete pv --all
kubectl delete svc --all
kubectl delete cm --all
```

> **Note**: PVC deletion may trigger PV deletion (reclaim policy `Delete`).

## 🔹 Delete EKS Cluster

```bash
eksctl delete cluster --name my-eks-cluster --region us-east-1
```

This removes worker nodes, control plane, and associated networking (takes 10–15 minutes).

## 🔹 Delete Leftover EBS Volumes

Manually created volumes are **not** deleted automatically.

```bash
# List volumes
aws ec2 describe-volumes --filters "Name=status,Values=available" --query 'Volumes[*].VolumeId' --output text

# Delete each
aws ec2 delete-volume --volume-id <volume-id>
```

## 🔹 Verify Cleanup

```bash
aws eks list-clusters --region us-east-1
aws ec2 describe-volumes --filters "Name=status,Values=available" --query 'Volumes[*].VolumeId' --output text
```

---

# 🎯 Conclusion

This project demonstrated how Kubernetes separates:

- **Compute** (Pods)
- **Storage** (Volumes / PVC)
- **Configuration** (ConfigMap)

By understanding these abstractions and the underlying AWS integration (EBS CSI driver), you can build **scalable, stateful applications** on Kubernetes.

---

# 👤 Author

**Brian Cheruiyot**  
DevOps/Cloud Engineering Student  
[GitHub](https://github.com/brianmunyat)