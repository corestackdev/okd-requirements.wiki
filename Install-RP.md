```
This article describes about the installation of report portal application 
on a kubernetes cluster
```

# Report Portal Installation on Kubernetes

[TOC]

<img src="https://raw.githubusercontent.com/corestackdev/images/main/image-20201015140421462.png" alt="image-20201015140421462" style="zoom: 80%;" />

## Minikube Installation

Install minikube binary

```shell
curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-amd64 \  && chmod +x minikube
```

Here’s an easy way to add the Minikube executable to your path:

```shell
sudo mv minikube /usr/local/bin
```

Create an alias

```shell
alias kubectl='minikube kubectl --'
```

## Starting Minikube

Start Minikube with the options:

```shell
minikube --memory 4096 --cpus 2 start
```

Install the Ingress plugin:

```shell
minikube addons enable ingress
```

## Create Namespace

```shell
kubectl create ns reportportal
```

## Installing Pre-requisites

#### Git Clone

```shell
git clone https://github.com/reportportal/kubernetes.git
cd kubernetes/reportportal/v5
```

#### Rabbitmq

```shell
helm install cs-rabbitmq --set rabbitmqUsername=rabbitmq,rabbitmqPassword=rabbitmq,replicaCount=1 charts/rabbitmq-ha-1.18.0.tgz
```

#### Postgresql

```shell
helm install cs-postgresql -n reportportal --set postgresqlUsername=rpuser,postgresqlPassword=postgresql,postgresqlDatabase=reportportal,postgresqlPostgresPassword=postgresql charts/postgresql-8.6.2.tgz
```

###### Install additional extensions as required

```shell
$ minikube ssh
$ docker run -it --rm jbergknoff/postgresql-client postgresql://user:pass@host:5432/db
reportportal=# create extension pgcrypto;
reportportal=# create extension ltree;
reportportal=# create extension pg_trgm;
```

#### Minio

```shell
helm install cs-minio --set resources.requests.memory=1Gi minio/minio -n reportportal
```

#### Elasticsearch

```shell
kubectl create -f es-statefulset.yaml -n reportportal
```

## Install ReportPortal

```shell
helm install cs-reportportal . -n reportportal
```

##### Create required mounts and system settings

```shell
minikube ssh
sudo mkdir /mnt/data/db -p
sudo mkdir /mnt/data/console -p
sudo mkdir /mnt/data/elastic -p
sudo sysctl -w vm.max_map_count=262144
```

##### Monitor the services

```shell
kubectl get all -n reportportal
kubectl logs <pod> -n reportportal
kubectl get events -n reportportal
```