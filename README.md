# Conexão MKT

<div align="center">

![Status](https://img.shields.io/badge/Status-Em%20Produção-success?style=for-the-badge)
![Melhoria](https://img.shields.io/badge/Melhoria-Contínua-blue?style=for-the-badge)
![Versão](https://img.shields.io/badge/Versão-1.0-purple?style=for-the-badge)

**Sistema interno para geração automatizada de títulos de produtos e gestão de processos de marketing para e-commerce, com integração de IA e automação de tarefas em marketplaces.**

*Este é um projeto interno e de código-fonte fechado. Este repositório serve como uma vitrine pública ("case study") para demonstrar sua arquitetura, funcionalidades e o impacto de negócio que ele gerou.*

[Funcionalidades](#principais-funcionalidades) •
[Arquitetura](#arquitetura-técnica) •
[Stack](#stack-de-tecnologias) •
[Resultados](#resultados-e-impacto)

</div>

---

## Preview do Sistema

<div align="center">

![Conexão MKT - Demo](./assets/Conexao_MKT.gif)

</div>

---

## Índice

- [Contexto e Problema](#contexto-e-problema)
- [Solução Proposta](#solução-proposta)
- [Principais Funcionalidades](#principais-funcionalidades)
- [Arquitetura Técnica](#arquitetura-técnica)
- [Stack de Tecnologias](#stack-de-tecnologias)
- [Integrações](#integrações)
- [Resultados e Impacto](#resultados-e-impacto)

---

## Contexto e Problema

O setor de Marketing da empresa enfrentava desafios significativos na gestão de anúncios em marketplaces. A criação de títulos otimizados para SEO, a geração de descrições de produtos e a atualização de anúncios em múltiplas plataformas consumiam tempo excessivo da equipe.

### Principais Dores Identificadas

| Problema | Impacto |
|----------|---------|
| **Criação manual de títulos** | Processo lento e propenso a erros, sem otimização para SEO |
| **Descrições inconsistentes** | Falta de padronização nas descrições de produtos |
| **Atualização de anúncios** | Processo manual e repetitivo em cada marketplace |
| **Falta de variações** | Dificuldade em criar múltiplas variações de títulos para testes A/B |
| **Gestão descentralizada** | Informações de produtos espalhadas em diferentes locais |

---

## Solução Proposta

O **Conexão MKT** foi desenvolvido como uma plataforma centralizada para automatizar e otimizar os processos de marketing digital. O sistema combina geração inteligente de conteúdo com automação de tarefas em marketplaces.

### Diferenciais da Solução

- **Geração Inteligente de Títulos** - Algoritmo combinatório para criar variações otimizadas
- **Integração com IA** - Geração de descrições usando modelos de linguagem (Groq/OpenAI)
- **Automação de Marketplaces** - Bot para atualização automática de anúncios no Tiny ERP
- **Gestão de Catálogo** - Base centralizada de produtos, palavras-chave e aliases
- **Templates Personalizáveis** - Templates de introdução e finalização por categoria

---

## Principais Funcionalidades

### Gerador de Títulos
Sistema inteligente para criação de variações de títulos otimizados para SEO.

**Recursos:**
- Geração combinatória de títulos (nome + marca + modelo + código + palavras-chave)
- Suporte a posicionamento de palavras (prefixo/sufixo)
- Cálculo automático de combinações disponíveis
- Limite configurável de caracteres (60 por padrão)
- Geração em massa (até 1000 títulos por requisição)
- Exportação para uso em marketplaces

**Exemplo de Combinação:**
```
Item: "Placa de Vídeo"
Aliases: ["GPU", "VGA"]
Palavras: ["Gamer", "Performance", "RGB"]
Marca: "NVIDIA"
Modelo: "RTX 4070"
Códigos: ["ABC123", "DEF456"]

→ Gera variações como:
- "Placa de Vídeo Gamer NVIDIA RTX 4070 ABC123"
- "GPU Performance NVIDIA RTX 4070 DEF456"
- "VGA RGB NVIDIA RTX 4070 ABC123"
```

---

### Gestão de Catálogo
Base centralizada de produtos com palavras-chave e aliases.

**Recursos:**
- Cadastro de itens (produtos base)
- Gestão de palavras-chave por item
- Aliases (nomes alternativos) para variações
- Categorização de produtos
- Descrições geradas por IA
- Busca e filtros avançados
- Controle de permissões por usuário

---

### Gerador de Descrições (IA)
Geração automática de descrições de produtos usando inteligência artificial.

**Recursos:**
- Integração com Groq API (LLaMA)
- Geração baseada em nome e categoria do produto
- Templates de introdução personalizáveis
- Templates de finalização por categoria
- Descrições otimizadas para conversão

---

### Automação de Marketplaces
Bot automatizado para atualização de anúncios no Tiny ERP.

**Recursos:**
- Automação via Playwright (browser automation)
- Suporte a múltiplas contas marketplaces (Mercado Livre.)
- Fila de execução com priorização
- Logs em tempo real via Server-Sent Events (SSE)
- Histórico de execuções
- Credenciais criptografadas (Fernet)
- Detecção de execuções travadas (timeout 2h)

**Fluxo de Automação:**
```
Usuário configura → Adiciona à fila → Bot executa → Logs em tempo real → Resultado
```

---

### Gestão de Categorias
Organização de produtos por categorias com templates personalizados.

**Recursos:**
- Criação de categorias de produtos
- Template de finalização por categoria
- Ativação/desativação de categorias
- Vinculação de itens a categorias

---

### Templates de Introdução
Templates reutilizáveis para abertura de descrições.

**Recursos:**
- Criação de templates nomeados
- Conteúdo personalizável
- Ativação/desativação
- Seleção durante geração de descrição

---

### Autenticação e Permissões
Sistema de controle de acesso baseado em funções.

**Cargos Disponíveis:**
| Cargo | Permissões |
|-------|------------|
| `admin` | Acesso total ao sistema |
| `gestor_mkt` | Gestão de itens e automações (permissões configuráveis) |
| `usuario` | Visualização e uso básico |

---

## Arquitetura Técnica

### Estrutura de Módulos (Blueprints Flask)

```
app/
├── auth/                 # Autenticação e login
├── main/                 # Dashboard e rotas principais
│   └── routes.py         # Geração de títulos, categorias, templates
├── api/                  # API REST
│   └── routes.py         # Endpoints para itens, palavras, aliases
├── automation/           # Módulo de automação
│   ├── routes.py         # Rotas de automação
│   ├── models.py         # Models de credenciais e execuções
│   ├── playwright_bot.py # Bot de automação
│   ├── encryption.py     # Criptografia de credenciais
│   └── marketplaces_config.py  # Configuração de marketplaces
├── services/             # Serviços de negócio
│   ├── title_generator.py    # Gerador de títulos
│   ├── openai_service.py     # Integração com IA
│   └── automation_service.py # Serviço de automação
├── models.py             # Models principais (User, Item, Word, Alias, Category)
├── static/               # CSS, JS, imagens
└── templates/            # Templates Jinja2
```

### Modelo de Dados Simplificado

```
┌─────────────────┐     ┌─────────────────┐
│      User       │────<│      Item       │
└─────────────────┘     └─────────────────┘
        │                       │
        │               ┌───────┼───────┐
        │               │       │       │
        │               ▼       ▼       ▼
        │       ┌───────────┐ ┌─────┐ ┌───────┐
        │       │  Category │ │Word │ │ Alias │
        │       └───────────┘ └─────┘ └───────┘
        │
        ▼
┌─────────────────┐     ┌─────────────────┐
│ TinyCredentials │     │AutomationExec.  │
└─────────────────┘     └─────────────────┘
                              │
                              ▼
                        ┌─────────────────┐
                        │AutomationQueue  │
                        └─────────────────┘

┌─────────────────┐
│ IntroTemplate   │
└─────────────────┘
```

---

## Stack de Tecnologias

### Backend
| Tecnologia | Uso |
|------------|-----|
| ![Python](https://img.shields.io/badge/Python_3.11-3776AB?style=for-the-badge&logo=python&logoColor=white) | Linguagem principal |
| ![Flask](https://img.shields.io/badge/Flask_3.0-000000?style=for-the-badge&logo=flask&logoColor=white) | Framework web |
| ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white) | ORM |
| ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white) | Automação de browser |

### Banco de Dados
| Tecnologia | Uso |
|------------|-----|
| ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white) | Banco principal |
| ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) | Banco de desenvolvimento |
### Frontend
| Tecnologia | Uso |
|------------|-----|
| ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) | Estrutura |
| ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white) | Estilização |
| ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) | Interatividade |
| ![Bootstrap](https://img.shields.io/badge/Bootstrap_5-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white) | Framework CSS |

### Infraestrutura
| Tecnologia | Uso |
|------------|-----|
| ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) | Containerização |
| ![Gunicorn](https://img.shields.io/badge/Gunicorn-499848?style=for-the-badge&logo=gunicorn&logoColor=white) | WSGI Server |
| ![Linux](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white) | Sistema Operacional |

### Inteligência Artificial
| Tecnologia | Uso |
|------------|-----|
| ![Groq](https://img.shields.io/badge/Groq_API-FF6B35?style=for-the-badge) | LLM para descrições |

---

## Integrações

### Groq API (IA)
- **Geração de Descrições**: Criação automática de descrições de produtos
- **Modelo**: LLaMA via Groq Cloud
- **Personalização**: Templates de introdução e finalização

### Tiny ERP (Automação)
- **Atualização de Anúncios**: Bot automatizado para atualizar títulos/descrições
- **Múltiplos Marketplaces**: Suporte a diversos canais de venda
- **Credenciais Seguras**: Criptografia Fernet para senhas

### Server-Sent Events (SSE)
- **Logs em Tempo Real**: Acompanhamento da execução de automações
- **Feedback Visual**: Status atualizado sem refresh da página

---

## Resultados e Impacto

A implementação do Conexão MKT transformou a operação de marketing digital da empresa, automatizando tarefas repetitivas e padronizando a criação de conteúdo.

### Benefícios Alcançados

- **Agilidade na Criação** - Geração de centenas de títulos em segundos
- **Padronização** - Descrições consistentes e otimizadas para SEO
- **Automação** - Redução drástica de trabalho manual em marketplaces
- **Escalabilidade** - Capacidade de gerenciar grande volume de produtos
- **Qualidade** - Títulos e descrições otimizados para conversão
- **Centralização** - Base única de produtos e palavras-chave

---

## Licença

Este projeto é proprietário e de código-fonte fechado. Este repositório serve apenas como demonstração pública das capacidades e arquitetura do sistema.

---

<div align="center">

**Desenvolvido para otimizar operações de Marketing Digital**

</div>
