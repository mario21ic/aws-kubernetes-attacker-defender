Dependencias
```
brew install eksctl
brew install kubectl
brew install awscli
aws configure
```

Crear k8s cluster:
```
REGION=us-west-2
eksctl create cluster --name k8s-goat --region $REGION --node-type t3.medium --nodes 2
aws eks list-clusters --region $REGION
aws eks update-kubeconfig --name k8s-goat --region $REGION

kubectl cluster-info
kubectl get nodes
```

Instalacion
```
git clone https://github.com/madhuakula/kubernetes-goat.git
cd kubernetes-goat/

bash setup-kubernetes-goat.sh
kubectl get pods

bash access-kubernetes-goat.sh
```

Navegar http://localhost:1234/
