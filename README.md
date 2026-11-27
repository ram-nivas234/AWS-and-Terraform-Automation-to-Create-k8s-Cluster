# AWS Kubernetes Cluster with Terraform, kubeadm, and Ansible

This repository automates a small, self-managed Kubernetes cluster on AWS. Terraform provisions the EC2 instances and security groups, shell scripts install the container runtime and Kubernetes components, and Ansible transfers the kubeadm join command from the control-plane node so the workers can join the cluster.

> **Project status:** Learning/demo project. Review the security rules, AMI, software versions, instance sizing, and Kubernetes networking before using it. The current configuration is not hardened for production.

## What it creates

- One Kubernetes control-plane EC2 instance (`t2.medium` by default)
- Two worker EC2 instances (`t2.micro` by default; configurable)
- A Terraform-managed EC2 key pair
- Separate security groups for the control plane and workers
- Containerd, kubeadm, kubelet, and kubectl installed by the bootstrap scripts
- A kubeadm cluster with Weave Net pod networking
- A fetched `kubeadm join` command used to connect each worker

The defaults in `variables.tf` target `ap-south-1` and use the same AMI ID for both node roles. Confirm that the AMI exists in your selected region, is Ubuntu x86_64, and supports the `ubuntu` SSH account before deploying. The default `t2.micro` workers have limited memory; increase their size if Kubernetes components or workloads are evicted or fail to start.

## How the automation works

1. Terraform creates the security groups, EC2 key pair, and control-plane instance.
2. `master.sh` configures the host, installs containerd and Kubernetes v1.32 packages, initializes kubeadm, installs Weave Net, and creates a worker join command.
3. The Ansible playbook fetches that join command to the machine running Terraform.
4. Terraform creates the worker instances. `worker.sh` installs the node components, then each worker runs the fetched join command.
5. Terraform prints the public IP addresses of the control plane and workers.

## Repository files

| File | Purpose |
| --- | --- |
| `provider_aws.tf` | AWS provider and provider version |
| `variables.tf` | AWS region, AMIs, instance types, and worker count defaults |
| `key_pair.tf` | Imports the local public key into EC2 |
| `security_group.tf` | Control-plane and worker network rules |
| `cluster_ec2.tf` | EC2 instances and SSH/file/remote/local provisioners |
| `master.sh` | Control-plane host setup and `kubeadm init` |
| `worker.sh` | Worker host setup |
| `playbook.yml` | Fetches the kubeadm join command from the control plane |
| `ansible.cfg` | Ansible connection defaults |
| `outputs.tf` | Public IP outputs |

## Prerequisites

Install and configure these on the computer where you run Terraform:

- Terraform CLI
- AWS CLI with credentials for an AWS account that can create EC2 instances, key pairs, and security groups
- Ansible
- OpenSSH client (`ssh-keygen` and `ssh`)

Check that AWS credentials work before starting:

```bash
aws sts get-caller-identity
```

Also confirm that your account has enough EC2 capacity and quota for one control-plane instance and the configured number of workers. AWS charges apply while the instances and related resources exist.

## Before the first deployment

### 1. Create a local SSH key pair

The repository intentionally does not include a private key. From the repository root, generate a key pair whose filenames match the Terraform configuration:

```bash
ssh-keygen -t ed25519 -f aws_key -N ""
chmod 600 aws_key
```

Terraform uploads `aws_key.pub` to EC2 and uses `aws_key` for SSH provisioning. Keep the private key out of Git and do not share it.

### 2. Review the defaults

Edit `variables.tf` before deployment as needed:

- `region`: AWS region (default: `ap-south-1`)
- `ami`: AMI IDs for the control plane and workers; AMI IDs are region-specific
- `instance_type`: EC2 sizes for each role
- `worker_node_count`: number of worker nodes (default: `2`)

The installation scripts currently pin Kubernetes packages to the v1.32 repository and pin containerd, runc, CNI plugins, and `crictl` versions. Check that these versions and the Weave Net manifest remain available and compatible before running the project.

### 3. Restrict network access

The current security groups allow SSH and several Kubernetes ports from `0.0.0.0/0` (and, in some rules, `::/0`). Restrict SSH to your public IP and limit the Kubernetes API to trusted administrator IPs. Review the etcd, kubelet, CNI, and NodePort rules as well; allow node-to-node traffic only from the cluster nodes where possible. Do not expose etcd or kubelet to the public internet.

## Deploy

Run the following commands from the directory containing the `.tf` files:

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan
terraform apply
```

Review the plan and type `yes` when Terraform asks for confirmation. The apply process also runs SSH provisioning and an Ansible command locally, so keep the generated private key available and ensure your computer can reach the EC2 public IPs over SSH.

When the apply completes, Terraform prints the control-plane and worker public IPs. Check the output again at any time with:

```bash
terraform output
```

## Verify the cluster

Connect to the control-plane node:

```bash
ssh -i aws_key ubuntu@<CONTROL_PLANE_PUBLIC_IP>
```

Then check the Kubernetes nodes and system pods:

```bash
kubectl get nodes -o wide
kubectl get pods -A
```

It can take a few minutes for all nodes to become `Ready` while the CNI and system pods start.

## Clean up AWS resources

When finished, run this from the same project directory and Terraform workspace used for deployment:

```bash
terraform destroy
```

Review the destroy plan and confirm it. This removes the Terraform-managed EC2 instances and related infrastructure. Check the AWS console afterward for any resources created manually or left outside Terraform state.

## Security and state notes

- Never commit `aws_key`, Terraform state files, `.terraform/`, generated `join-command.sh`, or secret-bearing `.tfvars` files.
- Terraform state can contain infrastructure details and sensitive values. Store it securely; use a remote backend with access controls and encryption for team use.
- Rotate and replace any private key that has ever been pushed to a public or shared repository. Removing a key in a later commit does not remove it from Git history.
- The kubeadm join command contains a bootstrap token. Treat the generated file as sensitive and delete it after use.
- A single control-plane node has no control-plane high availability. Plan for backups, upgrades, monitoring, and recovery before production use.

## Useful Terraform commands

```bash
terraform state list
terraform state show <RESOURCE_ADDRESS>
terraform output
terraform workspace list
terraform workspace new <WORKSPACE_NAME>
terraform workspace select <WORKSPACE_NAME>
```

Use `terraform plan -destroy` to preview resource deletion. Avoid `terraform state rm` or targeted destroy commands unless you understand how they affect Terraform state and dependent resources.
