# Arquitetura em Kubernetes (K8s)

Este projeto consiste na reimplementação da aplicação distribuída do jogo Guess Game (Projeto base para o estudo) utilizando os conceitos de orquestração do Kubernetes, executado em um cluster local K3D.

## Descrição dos Componentes Instalados

A arquitetura do sistema foi desenhada seguindo o modelo de microsserviços na pasta `/k8s`, composta pelos seguintes componentes:

1. **Banco de Dados (`db.yaml`)**:
   * **Deployment (`guess-db-deployment`)**: Gerencia um Pod rodando uma imagem oficial do PostgreSQL (`postgres:15-alpine`), mapeando os dados para persistência.
   * **Service (`guess-db-service`)**: Um serviço do tipo `ClusterIP` que expõe a porta `5432` internamente no cluster, permitindo que apenas o backend se comunique com o banco de dados de forma segura.

2. **Backend API (`app.yaml`)**:
   * **Deployment (`guess-app-deployment`)**: Gerencia os Pods da API Flask em Python, responsável por processar as regras de negócio e persistência. Consome as credenciais e variáveis de ambiente necessárias para conexão .
   * **Services**: 
     * `guess-app-service`: Serviço interno para distribuição de carga.
     * `backend`: Um serviço `ClusterIP` dedicado na porta `5000` para atuar como o DNS interno (`http://backend:5000`) exigido pela configuração de proxy reverso do frontend.

3. **Escalonamento Automático (`hpa.yaml`)**:
   * **HorizontalPodAutoscaler (`guess-app-hpa`)**: Monitora o `guess-app-deployment`. Está configurado para realizar o escalonamento horizontal automático (Autoscale) variando de **1 a 10 réplicas** do backend, disparado sempre que o consumo médio de CPU dos Pods ultrapassar **50%**.

4. **Frontend Interface (`frontend.yaml`)**:
   * **Deployment (`guess-frontend-deployment`)**: Gerencia o Pod da interface gráfica construída em React, empacotada e servida por um servidor web Nginx otimizado.
   * **Service (`guess-frontend-service`)**: Um serviço do tipo `NodePort` mapeado na porta externa **`30080`**, permitindo o acesso direto à interface do usuário a partir do navegador da máquina hospedeira sem a necessidade de um Ingress Controller.

---

## Como Rodar o Projeto

Todos os manifestos necessários para a execução estão localizados na pasta `/k8s`. 

Navegue até o diretório do ambiente:
```bash
cd k8s
```

## 1. Inicializar os Componentes
Aplique os manifestos na ordem abaixo para subir o Banco de Dados, o Backend (Flask), o Autoscale e o Frontend:

```bash
# 1. Subir o banco de dados PostgreSQL
kubectl apply -f db.yaml

# 2. Subir a API Backend (Flask) e seus serviços
kubectl apply -f app.yaml

# 3. Ativar o AutoScale (HPA) para o Backend
kubectl apply -f hpa.yaml

# 4. Subir a interface gráfica (Frontend)
kubectl apply -f frontend.yaml
```

## 2. Verificar o Status do Cluster
Aguarde alguns instantes e certifique-se de que todos os Pods estão com o status Running:
```bash
kubectl get pods
```
Para verificar o status do escalonamento automático:
```bash
kubectl get hpa
```
## Como Acessar e Testar
Como o ambiente está rodando localmente dentro do cluster, utilizamos o redirecionamento de portas (port-forward) para expor os serviços para o navegador a partir do localhost

Abra terminais dedicados para os comandos a seguir:

### 1. Liberar o Frontend
```bash
kubectl port-forward svc/guess-frontend-service 30080:80
```
Acesse no seu navegador: http://localhost:30080
