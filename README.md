# 🚀 Cognivia Care - Landing Page

Esta é a página oficial da **Cognivia Care**, desenvolvida para ser leve, moderna e otimizada para conversão. O projeto utiliza uma arquitetura estática moderna para garantir o máximo de performance e segurança.

## 🛠️ Tecnologias e Infraestrutura

O deploy e a infraestrutura deste site seguem os princípios de **GitOps** e **Edge Computing**:

* **Hospedagem:** [Cloudflare Pages](https://pages.cloudflare.com/) (Hospedagem na rede de borda para baixa latência).
* **DNS & Segurança:** [Cloudflare](https://www.cloudflare.com/) com SSL/TLS automático.
* **Domínio:** Gerenciado via Registro.br (`cogniviacare.com.br`).
* **CI/CD:** Integração contínua via GitHub. Cada `push` na branch `main` gera um novo deploy automático.

## 📁 Estrutura do Projeto

```text
├── index.html          # Página principal (Entry point)
├── css/                # Folhas de estilo (SASS/CSS)
├── img/                # Assets, logos e imagens otimizadas
└── js/                 # Scripts e interações (opcional)
