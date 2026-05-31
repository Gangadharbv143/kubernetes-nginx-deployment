# Kubernetes Nginx Deployment

## Project Overview

This project demonstrates deploying an Nginx application on Kubernetes using Minikube.

## Tools Used

- Kubernetes
- Minikube
- Docker
- kubectl
- Linux

## Features

- Deployment with 5 replicas
- NodePort Service exposure
- Pod scaling
- High availability

## Architecture

Browser
↓
NodePort Service
↓
Deployment
↓
5 Nginx Pods

## Commands Used

kubectl apply -f deployment.yaml

kubectl apply -f service.yaml

kubectl get pods

kubectl get deployments

kubectl get svc

kubectl scale deployment nginx-deployment --replicas=5

## Learning Outcomes

- Kubernetes Pods
- Deployments
- Services
- Scaling
- YAML Manifests
- Minikube
