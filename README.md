Guess Game - Kubernetes e Helm

Este projeto é sobre uma aplicação web distribuída que inclui  frontend,  backend e  banco de dados, tudo em contêineres e implantado em um cluster Kubernetes local. 
Utilizando Helm Charts, volumes permanentes e escalador automatico de pods horizontais (HPA), para garantir que tudo funcione perfeitamente.

Projeto:

A arquitetura da aplicação é dividida em três partes:

	Frontend: A aplicação web é servida pelo Nginx, que roda na porta interna 80 e é exposta via NodePort 30080.
	Backend: A API REST é feita em Python, utilizando o Flask, e está configurada para escalonar automaticamente (HPA) entre 2 e 5 réplicas, dependendo do uso da CPU.
	Banco de Dados: O banco de dados é o PostgreSQL com persistência de dados garantida por PersistentVolumeClaim (PVC), utilizando a StorageClass local-path.


Para executar o projeto, necessita das seguintes ferramentas:

	[Docker](https://www.docker.com/), utilizado version 29.3.1
	[k3d](https://k3d.io/), que é usado para gerenciar o cluster kubernetes. Utilizado Client Version: v1.34.5
	[kubectl](https://kubernetes.io/docs/tasks/tools/), uma ferramenta para trabalhar com o kubernetes. Utilizado v1.34.5
	[Helm v3](https://helm.sh/), para gerenciar os pacotes. Utilizado v4.2.3




Aqui está a sequência de passos para subir todo o sistema do jogo de forma automatizada:


1. Criar o Cluster K3d com Mapeamento de Portas

Crie o cluster k3d, garantindo que a porta 30080 (NodePort do Frontend) esteja liberada:

	k3d cluster create meu-cluster -p “30080:30080@server:0"
	
2. Implementar via Helm Charts
	cd k8s
	helm install guess-game-release ./guess_game

3. Verificar o status

Acompanhar a inicializacao
	kubectl get pods,svc,pvc,hpa
	
Acesso ao Guess game
	http://localhost:30080
