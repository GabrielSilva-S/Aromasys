# 🧴 Sistema de Gestão para Perfumaria (Projeto Flask)

(Status do Projeto: Em desenvolvimento)

## 📝 Descrição

Sistema web completo desenvolvido em Python com o micro-framework Flask. A aplicação gerencia o catálogo de produtos, clientes, carrinho de compras e processamento de pedidos para uma loja de perfumaria online.

O projeto inclui autenticação de usuário (tradicional com e-mail/senha e social com Google OAuth), um painel de administração para gerenciamento de produtos e pedidos, e um fluxo de checkout completo.

Este projeto foi desenvolvido como parte de [Nome da Disciplina ou Projeto Pessoal].

## 👥 Integrantes

* **Gabriel Silva** - ([@seu-github-handle](https://github.com/GabrielSilva-S))
* **Herikles Silva Santos** - ([@github-handle-dele](https://github.com/Heris4X))

## 🛠️ Tecnologias Utilizadas

* **Python 3.10+**
* **Flask**: Micro-framework web para a API e renderização de templates.
* **Flask-SQLAlchemy**: ORM para interação com o banco de dados.
* [cite_start]**MySQL (via PyMySQL)**: Banco de dados relacional[cite: 1, 2].
* [cite_start]**Flask-Login**: Gerenciamento de sessão de usuários (login/logout).
* [cite_start]**Flask-Bcrypt**: Hashing seguro de senhas.
* [cite_start]**Authlib**: Implementação do fluxo de login com Google OAuth[cite: 1, 2].
* [cite_start]**python-dotenv**: Gerenciamento de variáveis de ambiente[cite: 1, 2, 4].
* [cite_start]**Jinja2**: Motor de templates (para renderizar os arquivos HTML).

## 🚀 Como Executar o Projeto

Siga os passos abaixo para rodar a aplicação localmente.

### 1. Pré-requisitos

* Você precisa ter o **Python 3.10+** instalado.
* [cite_start]Você precisa ter um servidor **MySQL** rodando localmente.

### 2. Clonar o Repositório

```bash
git clone [URL-DO-SEU-REPOSITORIO-PERFUMARIA]
cd [NOME-DA-PASTA-DO-PROJETO]

