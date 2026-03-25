# Persisting Data in Kubernetes

## Project Overview

This project demonstrates how to achieve data persistence in Kubernetes using three different approaches:

1. **Raw EBS Volume** — directly attaching an AWS EBS volume to a pod
2. **PersistentVolume (PV) and PersistentVolumeClaim (PVC)** — dynamic volume provisioning using StorageClass
3. **ConfigMap** — persisting configuration files across pod restarts

The project runs on an **Amazon EKS** cluster with the **EBS CSI Driver** installed for volume management.

---

## Prerequisites

- AWS CLI configured with appropriate permissions
- `eksctl` installed
- `kubectl` installed
- Docker Hub account (optional)

---

## Project Structure

```
persistance_in_kubernetes/
├── README.md
├── screenshots/          # Evidence screenshots for each step
└── yaml_files/           # All Kubernetes manifest files
    ├── nginx-deployment.yaml           # Baseline nginx deployment (no volume)
    ├── nginx-deployment-ebs.yaml       # Nginx with raw EBS volume attached
    ├── nginx-deployment-mounted.yaml   # Nginx with EBS volume mounted
    ├── nginx-deployment-pvc.yaml       # Nginx using PVC for persistence
    ├── nginx-deployment-plain.yaml     # Plain nginx for ConfigMap demo
    ├── nginx-deployment-cm.yaml        # Nginx using ConfigMap
    ├── nginx-pvc.yaml                  # PersistentVolumeClaim manifest
    └── nginx-configmap.yaml            # ConfigMap with index.html content
```

---

## Part 0 — EKS Cluster Setup

### Install eksctl

```bash
# Linux/WSL
curl --silent --location \
  "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" \
  | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin

# Verify installation
eksctl version
```

### Install kubectl

```bash
curl -LO "https://dl.k8s.io/release/v1.28.0/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/

# Verify installation
kubectl version --client
```

### Create EKS Cluster

```bash
eksctl create cluster \
  --name my-eks-cluster \
  --region us-east-1 \
  --nodegroup-name worker-nodes \
  --node-type t3.medium \
  --nodes 3 \
  --nodes-min 1 \
  --nodes-max 4 \
  --managed
```

> This takes approximately 15-20 minutes to complete.

### Update kubeconfig

```bash
aws eks update-kubeconfig \
  --name my-eks-cluster \
  --region us-east-1
```

### Verify Cluster is Ready

```bash
kubectl get nodes
```

![Screenshot 1 - kubectl get nodes showing all nodes Ready](screenshots/Screenshot_1.png)

### Install EBS CSI Driver

```bash
# Install the addon
aws eks create-addon \
  --cluster-name my-eks-cluster \
  --addon-name aws-ebs-csi-driver \
  --region us-east-1

# Get the node IAM role
NODE_ROLE=$(aws eks describe-nodegroup \
  --cluster-name my-eks-cluster \
  --nodegroup-name worker-nodes \
  --region us-east-1 \
  --query 'nodegroup.nodeRole' \
  --output text | cut -d'/' -f2)

echo $NODE_ROLE

# Attach the required IAM policy
aws iam attach-role-policy \
  --role-name $NODE_ROLE \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy
```

### Verify EBS CSI Driver is Running

```bash
kubectl get pods -n kube-system | grep ebs
```

![Screenshot 2 - EBS CSI driver pods running 6/6](screenshots/Screenshot_2.png)

> You should see `ebs-csi-controller` pods showing `6/6 Running` and `ebs-csi-node` pods showing `3/3 Running`.

---

## Part 1 — Deploy Nginx Without a Volume (Baseline)

This establishes the baseline — a stateless nginx deployment with no persistent storage.

### Deploy

```bash
kubectl apply -f yaml_files/nginx-deployment.yaml
```

### Verify Pods are Running and Check Logs

```bash
# Task 1 - Verify pods are running
kubectl get pods -o wide

# Task 2 - Check logs
kubectl logs <pod-name>
```

![Screenshot 3 and 4 - kubectl get pods and kubectl logs output](screenshots/Screenshot_3_and_4.png)

### Exec into Pod and Check Nginx Config

```bash
# Task 3 and 4 - Exec in and navigate to nginx config
kubectl exec -it <pod-name> -- bash

# Inside the pod
ls /etc/nginx/conf.d
cat /etc/nginx/conf.d/default.conf
exit
```

![Screenshot 5 and 6 - nginx config directory and default.conf content](screenshots/Screenshot_5_and_6.png)

**Key observation:** The nginx configuration and HTML files live inside the container. If the pod is deleted and recreated, all changes are lost.

---

## Part 2 — Attach Raw EBS Volume

This demonstrates directly attaching a manually created EBS volume to a pod.

### Find the Node Availability Zone

```bash
# Get the node name from the pods output
kubectl get pods -o wide

# Check which AZ the node is in
kubectl describe node <node-name> | grep topology.kubernetes.io/zone
```

![Screenshot 7 - Node AZ label output](screenshots/Screenshot_7.png)

### Create EBS Volume in the Same AZ

```bash
# Replace us-east-1a with your actual AZ from the previous step
aws ec2 create-volume \
  --availability-zone us-east-1a \
  --size 10 \
  --volume-type gp2 \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=nginx-ebs-volume}]'
```

![Screenshot 8 commandline - EBS volume creation output](screenshots/Screenshot_8_commandline.png)

![Screenshot 8 AWS EBS console - Volume showing Available status](screenshots/Screenshot_8_aws_ebs_console.png)

> **Important:** The EBS volume MUST be in the same Availability Zone as the node running the pod. If the AZs do not match, the pod will stay in `ContainerCreating` state indefinitely.

### Deploy Nginx with EBS Volume (No Mount Yet)

Update `yaml_files/nginx-deployment-ebs.yaml` with your Volume ID, then:

```bash
kubectl apply -f yaml_files/nginx-deployment-ebs.yaml
kubectl get pods -o wide
```

![Screenshot 9 - EBS pod running](screenshots/Screenshot_9.png)

```bash
# Describe both pod and deployment to see volume attached
kubectl describe pod <ebs-pod-name>
kubectl describe deployment nginx-deployment-ebs
```

![Screenshot 10 and 11 - describe pod and deployment showing volume section](screenshots/Screenshot_10.png)

![Screenshot 11 - describe deployment showing volume config](screenshots/Screenshot_11.png)

> **Note:** At this point the volume is **attached** to the pod but NOT **mounted** inside the container. The nginx HTML directory is still ephemeral.

---

## Part 3 — Add volumeMount (Demonstrate the 403/404 Problem)

This step mounts the EBS volume onto the nginx HTML directory to demonstrate a key problem with raw EBS volumes.

### Delete the Previous EBS Deployment First

```bash
# EBS volumes support ReadWriteOnce - only one pod can use it at a time
kubectl delete deployment nginx-deployment-ebs
```

### Deploy with volumeMount

```bash
kubectl apply -f yaml_files/nginx-deployment-mounted.yaml
kubectl get pods -o wide
```

![Screenshot 12 - Mounted pod running](screenshots/Screenshot_12.png)

### Port-Forward and Show the Error

```bash
kubectl port-forward pod/<mounted-pod-name> 8080:80
```

Open browser at `http://localhost:8080`

![Screenshot 13 - Browser showing 403/404 error](screenshots/Screenshot_13.png)

> **Why the 403/404 error?**
> Mounting an empty EBS volume onto `/usr/share/nginx/` **wipes all existing files** in that directory, including `index.html`. This is expected behavior and demonstrates a key limitation of raw EBS volumes — you must pre-populate them with data before mounting, otherwise the existing content is erased.

### Clean Up Before Next Step

```bash
kubectl delete deployment nginx-deployment-mounted
```

---

## Part 4 — PVC Approach (Dynamic Provisioning)

This is the recommended approach. Kubernetes automatically creates and manages the EBS volume through a StorageClass — no manual AWS console steps required.

### Check Available StorageClass

```bash
kubectl get storageclass
kubectl describe storageclass gp2
```

![Screenshot 14 - kubectl get storageclass showing gp2 default](screenshots/Screenshot_14.png)

![Screenshot 15 - kubectl describe storageclass showing WaitForFirstConsumer](screenshots/Screenshot_15.png)

> **WaitForFirstConsumer** means Kubernetes waits until a pod actually needs the volume before creating the EBS volume in AWS. This automatically ensures the volume is created in the same AZ as the pod — solving the manual AZ matching problem from Part 2.

### Create the PVC

```bash
kubectl apply -f yaml_files/nginx-pvc.yaml
kubectl get pvc
```

![Screenshot 16 - kubectl get pvc showing Pending](screenshots/Screenshot_17.png)

```bash
kubectl describe pvc nginx-volume-claim
```

![Screenshot 17 - kubectl describe pvc showing WaitForFirstConsumer message](screenshots/Screenshot_18.png)

> The PVC is in `Pending` state because no pod has claimed it yet. This is normal and expected.

### Deploy Nginx Using the PVC

```bash
kubectl apply -f yaml_files/nginx-deployment-pvc.yaml
kubectl get pods -o wide -w
```

![Screenshot 18 - Pod running with PVC](screenshots/Screenshot_19.png)

### Verify PVC is Bound and PV was Dynamically Created

```bash
kubectl get pvc
kubectl get pv
```

![Screenshot 19, 20, 21 and 22 - PVC Bound and PV dynamically created](screenshots/Screenshot_21_and_22.png)

> **Key difference from raw EBS:** You never touched the AWS console, never created a volume manually, and never copied a Volume ID. Kubernetes handled everything automatically through the StorageClass. The EBS volume was also created in the correct AZ automatically.

### Verify in AWS Console

Go to EC2 → Elastic Block Store → Volumes in the AWS console. You will see a new volume was automatically created.

![EKS Console showing dynamically provisioned volume](screenshots/aws_eks_console.png)

### Clean Up

```bash
kubectl delete deployment nginx-deployment-pvc
kubectl delete pvc nginx-volume-claim
```

---

## Part 5 — ConfigMap Approach

ConfigMaps are used to persist **configuration files**, not application data. The key advantage is that changes to a ConfigMap propagate to running pods automatically without restarting.

### Deploy Plain Nginx and Verify Default Page

```bash
kubectl apply -f yaml_files/nginx-deployment-plain.yaml
kubectl get pods
kubectl port-forward deployment/nginx-deployment 8080:80
```

![Screenshot 23 - Browser showing default Welcome to nginx page](screenshots/Screenshot_23.png)

### Get the Default index.html Content

```bash
kubectl exec -it <pod-name> -- bash
cat /usr/share/nginx/html/index.html
exit
```

![Screenshot 23 commandline - cat index.html inside pod](screenshots/Screenshot_23_commandline.png)

### Create the ConfigMap

```bash
kubectl apply -f yaml_files/nginx-configmap.yaml
kubectl get cm
```

![Screenshot 25 - kubectl get cm showing website-index-file](screenshots/Screenshot_25.png)

### Deploy Nginx Using the ConfigMap

```bash
kubectl apply -f yaml_files/nginx-deployment-cm.yaml
kubectl get pods
```

### Verify the Symlink Inside the Pod

```bash
kubectl exec -it <new-pod-name> -- bash
ls -ltr /usr/share/nginx/html
exit
```

![Screenshot 26 - ls -ltr showing index.html symlink to ..data/index.html](screenshots/Screenshot_26.png)

> The `index.html -> ..data/index.html` symlink is how Kubernetes enables live updates to ConfigMap-mounted files without restarting the pod. When the ConfigMap is updated, Kubernetes swaps the symlink target automatically.

### Update the ConfigMap (Live Update)

```bash
kubectl edit cm website-index-file
```

This opens vim. Change the HTML content to the STEGHUB.COM version:

- Update `<title>` to `Welcome to STEGHUB.COM!`
- Update `<h1>` to `Welcome to STEGHUB.COM!`
- Update body text

Save with `:wq`

![Screenshot 27 kubectl edit - configmap edit command output](screenshots/Screenshot_27_kubectl_edit_command_line_commands.png)

![Screenshot 27 web - Updated index.html content in configmap](screenshots/Screenshot_27_web_inde.html.png)

### Verify Page Updates Without Restarting

Wait 30 seconds, then:

```bash
kubectl port-forward deployment/nginx-deployment 8080:80
```

![Screenshot 28 - Browser showing STEGHUB.COM page without pod restart](screenshots/Screenshot_28.png)

> **This is the power of ConfigMap** — the file inside the container was updated automatically without restarting the pod.

### Restart the Deployment and Verify Changes Persist

```bash
kubectl rollout restart deploy nginx-deployment
kubectl get pods -w

# Wait until new pod is Running, then port-forward
kubectl port-forward deployment/nginx-deployment 8080:80
```

![Screenshot 29 - Browser showing STEGHUB.COM page still showing after restart](screenshots/Screenshot_29_browser.png)

> Changes persist across pod restarts because the content lives in the ConfigMap object in Kubernetes, not inside the container filesystem.

---

## Clean Up

```bash
# Delete all Kubernetes resources
kubectl delete deployment --all
kubectl delete pvc --all
kubectl delete pv --all
kubectl delete configmap website-index-file
kubectl delete svc --all

# Verify everything is deleted
kubectl get all
kubectl get pvc
kubectl get pv

# Delete leftover EBS volumes
aws ec2 describe-volumes \
  --filters "Name=status,Values=available" \
  --query 'Volumes[*].{ID:VolumeId,Name:Tags[?Key==`Name`].Value|[0]}' \
  --output table

# Delete each volume (replace with your actual volume ID)
aws ec2 delete-volume --volume-id <volume-id>

# Delete the EKS cluster (takes 10-15 minutes)
eksctl delete cluster --name my-eks-cluster --region us-east-1 --wait

# Verify cluster is deleted
aws eks list-clusters --region us-east-1
```

---

## Key Concepts Learned

| Concept                   | Description                                                                        |
| ------------------------- | ---------------------------------------------------------------------------------- |
| **Ephemeral Storage**     | Data inside a container is lost when the pod is deleted                            |
| **Raw EBS Volume**        | Manual approach — must create volume in same AZ as node, hardcode Volume ID        |
| **PersistentVolumeClaim** | Kubernetes-managed storage — automatically creates EBS volume in correct AZ        |
| **StorageClass**          | Defines how PVs are dynamically provisioned (gp2 = AWS EBS SSD)                    |
| **WaitForFirstConsumer**  | PV is only created when a pod actually needs it, ensuring correct AZ placement     |
| **ConfigMap**             | Stores configuration files in Kubernetes — mounted as files, supports live updates |
| **volumeMount**           | Tells Kubernetes WHERE inside the container to mount the volume                    |
| **ReadWriteOnce**         | EBS volumes can only be attached to one node at a time                             |

---

## Comparison of Approaches

| Approach               | Use Case                       | Pros                                 | Cons                                          |
| ---------------------- | ------------------------------ | ------------------------------------ | --------------------------------------------- |
| **Raw EBS**            | Learning only                  | Simple to understand                 | Manual, hardcoded Volume ID, AZ mismatch risk |
| **PVC + StorageClass** | Application data, databases    | Automatic, AZ-aware, no manual steps | Volume locked to one AZ                       |
| **ConfigMap**          | Config files, HTML, nginx.conf | Live updates, no storage cost        | Not for large data or secrets                 |

---

## Troubleshooting

### Pod stuck in ContainerCreating

```bash
kubectl describe pod <pod-name>
# Look at Events section at the bottom
```

Common causes:

- **FailedAttachVolume** → EBS volume is in a different AZ than the node
- **Multi-Attach error** → Volume already attached to another pod (EBS is ReadWriteOnce)
- **CSI driver not running** → Check `kubectl get pods -n kube-system | grep ebs`

### EBS CSI Controller CrashLoopBackOff

```bash
kubectl logs -n kube-system <ebs-csi-controller-pod> -c csi-provisioner
```

Almost always an IAM permissions issue. Fix:

```bash
aws iam attach-role-policy \
  --role-name <node-role-name> \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy
```

### PVC stuck in Pending

```bash
kubectl describe pvc <pvc-name>
```

- `WaitForFirstConsumer` → Normal, apply the deployment to trigger PV creation
- `no persistent volumes available` → StorageClass not configured correctly

### ConfigMap changes not reflecting in browser

- Wait 30-60 seconds — Kubernetes syncs ConfigMap changes periodically
- Force it: `kubectl rollout restart deploy nginx-deployment`

---

## References

- [Kubernetes Volumes Documentation](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [EKS EBS CSI Driver](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html)
- [AWS EBS Volume Types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-volume-types.html)

---

_This project is part of the DevOps/Cloud Engineering curriculum at StegHub._
