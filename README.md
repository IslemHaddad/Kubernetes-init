Kubernetes Multi-Node Installation

This repository provides an Ansible-based setup to install Kubernetes on multiple nodes.

⚙️ Configuration

Update the Kubernetes and containerd versions in the playbook /ansible/install-kubernetes.yaml:

kubernetes_version: "1.34.0-00"   # Choose your desired Kubernetes version
containerd_version: "2.2.1"       # Choose your containerd version


Configure your nodes’ IP addresses in ansible/inventory.ini.

🚀 Installing Kubernetes

After running the Ansible playbook, initialize your cluster using kubeadm.

1. Single Control Plane

For a cluster with one control-plane node:

sudo kubeadm init \
  --apiserver-advertise-address=<IP-ADDRESS>

2. High Availability (HA) Cluster

For an HA setup with multiple control-plane nodes:

sudo kubeadm init \
  --apiserver-advertise-address=<IP-ADDRESS> \
  --control-plane-endpoint=<IP-ADDRESS>:<PORT> \
  --upload-certs


⚠️ Note:

--upload-certs uploads control-plane certificates to the cluster for joining new control-plane nodes.

Certificates are only retrievable for 2 hours after initialization. After that, they are no longer available automatically.

🔧 Tips

For HA clusters, make sure to join additional control-plane nodes within 2 hours or manually copy the certificates.

For production, consider storing the certificates securely in a vault or safe location.

In order for pods to communicate to eachother we need a CNI Plugin, ex: use Calico

kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.2/manifests/calico.yaml
 
Run sudo cat /etc/kubernetes/admin.conf
cp the content in /.kube/config to run kubectl

Always verify the cluster status with:

kubectl get nodes
kubectl get pods -A

# Kubernetes-init
