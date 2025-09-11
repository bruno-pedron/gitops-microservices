# Projeto 3: GitOps na Prática com Kubernetes e ArgoCD

Este repositório documenta a implementação de um fluxo de trabalho GitOps para implantar uma aplicação de microserviços ("Online Boutique") em um ambiente Kubernetes local. O projeto utiliza o Git como para a infraestrutura e as aplicações, com o ArgoCD automatizando o processo de deploy de forma segura e auditável.

<div align="center">
    <img src="https://skillicons.dev/icons?i=kubernetes,github,git,docker" />
    <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/argo-cd.svg" width=40px />
</div>

## Tabela de Conteúdo

1.  [Visão Geral do Projeto](#1-visão-geral-do-projeto)
2.  [Pré-requisitos](#2-pré-requisitos)
3.  [Etapa 1: Configuração do Repositório Git](#3-etapa-1-configuração-do-repositório-git)
4.  [Etapa 2: Instalação do ArgoCD no Cluster](#4-etapa-2-instalação-do-argocd-no-cluster)
5.  [Etapa 3: Acesso à Interface do ArgoCD](#5-etapa-3-acesso-à-interface-do-argocd)
6.  [Etapa 4: Deploy da Aplicação com ArgoCD](#6-etapa-4-deploy-da-aplicação-com-argocd)
7.  [Etapa 5: Validação e Acesso ao Frontend](#7-etapa-5-validação-e-acesso-ao-frontend)

---

## 1. Visão Geral do Projeto

O desenvolvimento moderno de aplicações exige entregas rápidas, seguras e escaláveis. Este projeto oferece uma imersão prática em como grandes empresas operam em ambientes cloud-native, utilizando Kubernetes para orquestrar contêineres e a prática de GitOps para gerenciar os deployments.

O objetivo principal é executar a aplicação de microserviços "Online Boutique" em um cluster Kubernetes local (provisionado pelo Rancher Desktop), com todo o ciclo de vida gerenciado pelo ArgoCD, que se baseia em um repositório Git público.

* **Kubernetes:** Utilizado para entender como aplicações são executadas em ambientes distribuídos, escalar cargas, lidar com falhas e automatizar o ciclo de vida dos serviços.
* **GitOps (com ArgoCD):** Usa o Git como fonte para toda a infraestrutura e aplicações. Permite fazer deploys de forma automatizada e segura com um simples `git push`, trazendo mais controle e rastreabilidade.

---

## 2. Pré-requisitos

Antes de começar, garanta que os seguintes softwares estão instalados e configurados corretamente:

* Rancher Desktop instalado (com Kubernetes habilitado)
* `kubectl` configurado e funcionando (o comando `kubectl get nodes` deve funcionar)
* Git instalado na sua máquina local
* Docker funcionando localmente
* Uma conta no GitHub com um repositório público preparado

---

## 3. Etapa 1: Configuração do Repositório Git

Nesta etapa, preparamos o repositório que o ArgoCD irá monitorar.

1.  **Faça um Fork do Repositório Oficial:**
    * Acesse e crie um fork do repositório `GoogleCloudPlatform/microservices-demo` para a sua conta.
    * URL: `https://github.com/GoogleCloudPlatform/microservices-demo`

2.  **Crie um Novo Repositório Público no GitHub:**
    * Este será o seu repositório de configuração.

3.  **Adicione o Manifesto do Kubernetes:**
    * No seu **novo** repositório, crie a seguinte estrutura de pastas e arquivos:
        ```
        gitops-microservices/
        └── k8s/
            └── online-boutique.yaml
        ```
    * Copie todo o conteúdo do arquivo `release/kubernetes-manifests.yaml` (do repositório que você fez o fork) e cole dentro do seu arquivo `online-boutique.yaml`.

---

## 4. Etapa 2: Instalação do ArgoCD no Cluster

Com o cluster Kubernetes em execução, instale o ArgoCD.

1.  Crie o namespace dedicado para o ArgoCD:
    ```bash
    kubectl create namespace argocd
    ```
2.  Aplique o manifesto de instalação oficial do ArgoCD:
    ```bash
    kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
    ```

---

## 5. Etapa 3: Acesso à Interface do ArgoCD

Para configurar a aplicação, acesse a interface web do ArgoCD.

1.  **Exponha a Porta do Servidor:**
    * Em um terminal, execute o comando de `port-forward`. Mantenha este terminal em execução.
    ```bash
    kubectl port-forward svc/argocd-server -n argocd 8080:443
    ```

2.  **Obtenha a Senha de Administrador:**
    * O usuário padrão é `admin`. A senha inicial é gerada automaticamente. Para obtê-la, abra **outro terminal** e execute:
    ```bash
    kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
    ```

3.  **Faça Login:**
    * Acesse `https://localhost:8080` no seu navegador.
    * Faça login com o usuário `admin` e a senha obtida.

---

## 6. Etapa 4: Deploy da Aplicação com ArgoCD

Agora, vamos conectar o repositório Git e criar a aplicação no ArgoCD.

1.  **Crie um Vínculo com o Repositório do GitHub**:
    * Na interface do ArgoCD, vá em **Settings > Repositories**.
    * Clique em **CONNECT REPO USING HTTPS**, insira a URL do **seu** repositório de configuração (criado na Etapa 1) e conecte-o. Por ser público, não são necessárias credenciais.

2.  **Crie o App no ArgoCD**:
    * Na página inicial, clique em **+ NEW APP**.
    * Preencha os campos:
        * **Application Name:** `online-boutique`
        * **Project Name:** `default`
        * **Sync Policy:** `Manual`
        * **Repository URL:** Selecione o repositório que você acabou de conectar.
        * **Revision:** `HEAD`
        * **Path:** `k8s` (a pasta que contém o seu arquivo `.yaml`).
        * **Cluster URL:** `https://kubernetes.default.svc` (o cluster local).
        * **Namespace:** `default`(ou você pode criar um novo, como `online-boutique`).
    * Clique em **CREATE**.

3.  **Sincronize a Aplicação:**
    * O card da aplicação aparecerá com o status `OutOfSync`. Clique nele.
    * Clique no botão **SYNC** e depois em **SYNCHRONIZE** para iniciar o deploy.
    * Aguarde até que o status mude para `Healthy` e `Synced`, indicando que todos os pods estão rodando corretamente.

---

## 7. Etapa 5: Validação e Acesso ao Frontend

Por fim, acesse a loja online para confirmar que o deploy foi bem-sucedido.

1.  **Exponha a Porta do Frontend:**
    * O serviço do frontend é do tipo `ClusterIP`, então é preciso fazer um `port-forward` para acessá-lo externamente.
    ```bash
    kubectl port-forward svc/frontend-external 8081:80 -n default
    ```

2.  **Acesse a Aplicação:**
    * Abra o seu navegador e acesse `http://localhost:8081`. A página da "Online Boutique" deve carregar.

---
