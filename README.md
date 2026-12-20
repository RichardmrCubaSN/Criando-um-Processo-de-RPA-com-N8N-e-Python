# Assistente de Empresas de TI com RPA e IA Generativa

## Descrição

Este projeto adapta o pipeline de automação inteligente combinando **RPA (Robotic Process Automation)** em Python com workflows no **N8N** para coletar dados de **20 empresas fictícias do setor de TI**, cruzar suas informações com soluções recomendadas e gerar mensagens personalizadas de abordagem comercial.

## Objetivo do Projeto

1. **Coletar dados de empresas de TI** de uma página web simulada (`docs/index.html`) usando Python e BeautifulSoup.
2. **Processar as informações** através de um workflow no N8N via Webhook.
3. **Cruzar a área de atuação de cada empresa** com a base de soluções (`docs/data.csv`).
4. **Gerar mensagens personalizadas** com foco no perfil e porte de cada empresa.

## Dados Coletados

- **Nome da empresa**
- **Cidade**
- **E-mail**
- **Capital de giro**
- **Especificação da área de TI** (`Software`, `Celular`, `Computadores`, `Automação`, `Projetos`)
- **Data de fundação**

## Arquitetura do Projeto

```mermaid
flowchart LR
  subgraph GH["GitHub Pages"]
    A["Empresas de TI<br>(docs/index.html)"]
    E["Soluções por Área<br>(docs/data.csv)"]
  end

  subgraph PY["RPA (Python)"]
    B["Extrair Empresas"]
  end

  subgraph N8["N8N (Workflow)"]
    C["Webhook<br>(Entrada)"]
    D["Cruzar Dados<br>(Empresas x Soluções)"]
    M["Gerar Mensagem<br>(Template/LLM)"]
    C --> D --> M
  end

  subgraph OUT["Saída"]
    O["Mensagens Personalizadas"]
  end

  A <-->|HTTP| B --> C
  E <-->|HTTP| D
  M --> O
```

## Estrutura do Repositório

```
assistente-empresas-ti-rpa-n8n/
├── README.md
├── src/
│   └── extrair_empresas.ipynb   # Notebook Python (BeautifulSoup + envio ao Webhook)
├── n8n/
│   └── workflow.json            # Workflow N8N pronto para importar
└── docs/
    ├── index.html               # Página com as 20 empresas fictícias de TI
    └── data.csv                 # Soluções recomendadas por área de TI
```

## Como Executar

1. **Publique no GitHub Pages:** Suba este repositório para o GitHub e ative o GitHub Pages apontando para a pasta `docs/`.
2. **Importe o Workflow no N8N:** No N8N, importe o arquivo `n8n/workflow.json`. No nó **Ler Soluções (CSV)**, atualize a URL com o seu usuário do GitHub.
3. **Execute o RPA:** Abra `src/extrair_empresas.ipynb` no Google Colab (ou localmente), atualize `URL_PAGINA` e `N8N_WEBHOOK_URL` e execute as células.
