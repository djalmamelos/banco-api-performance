# Banco API Performance – Testes com K6

## 📖 Introdução
Este repositório contém scripts de **testes de performance** desenvolvidos com o [K6](https://k6.io/).
O objetivo é validar comportamento, throughput e escalabilidade da [Banco API](https://github.com/juliodelimas/banco-api) em diferentes cenários de carga, identificando gargalos e pontos de otimização.

> **Importante**: a URL da API sob teste é definida no **arquivo de Config** e reutilizada via **utils/variables** pelos scripts do K6 (não exportamos `BASE_URL` no terminal).

---

## 🛠️ Tecnologias Utilizadas
- **K6** – Execução de testes de carga e performance (JavaScript ES6).
- **k6 Web Dashboard** – Visualização em tempo real e exportação em HTML.
- **Node.js (opcional)** – Apenas se utilizar ferramentas auxiliares/linters no projeto.

---

## 📂 Estrutura do Repositório
```
banco-api-performance/
│
├── config/                       # Definições de configuração do projeto
│   └── config.local.json
│
├── helpers/                       # Definições de configuração do projeto
│   └── config.local.json
|
|
├── helpers/                       # Diretorio para encapsulamento de scripts exemplo: token de autenticação 
│   └── autenticacao.js
├── tests/                        # Scripts de performance por funcionalidade
│   ├── login.test.js
│   ├── transferencias.test.js
│   └── ...
│
│
├── utils/                        # Utilitários compartilhados
│   └── variables.js
│
├── html-report.html                    # Relatórios exportados (HTML/JSON)
└── README.md
```

---

## 🎯 Objetivo de Cada Grupo de Arquivos
- **`tests/`**  
  Contém os **scripts de performance** do K6, normalmente segmentados por domínio/feature (ex.: `login`, `transferencias`). Cada arquivo define **`options`** (carga/cenários) e o **fluxo** de requisições sob teste.

- **`config/`**  
  Centraliza **parâmetros de configuração** do projeto. Aqui você define a **`BASE_URL`** da API (e outros toggles), sem depender de export de variável no terminal.

- **`utils/`**  
  Funções e **constantes reutilizáveis** (ex.: montagem de headers, geração de payloads, parsing de resposta). O arquivo `variables.js` **reexporta** valores do `config/` (ex.: `BASE_URL`).

- **`reports/`**  
  Pasta de **saída** para relatórios gerados pelo K6 (como o `html-report.html` exportado pelo Web Dashboard).

- **`.env.example` (opcional)**  
  Modelo para outras variáveis que você deseje versionar como exemplo (não usamos aqui para `BASE_URL`).

- **`package.json` (opcional)**  
  Caso utilize scripts NPM para automações auxiliares (lint, format, etc.).

---

## ⚙️ Configuração (BASE_URL via Config/Utils)
No **Config**, defina a URL base da API e **reuse** via `utils/variables.js` nos testes.

**`config/index.js`**
```javascript
// Ajuste conforme seu ambiente
export const config = {
  BASE_URL: "http://localhost:3000",
};
```

```

---

## 🚀 Instalação
```
1. Clone o repositório
```bash
git clone https://github.com/djalmamelos/banco-api-performance.git
cd banco-api-performance
```

2. Instale o K6 (siga a doc oficial): https://k6.io/docs/getting-started/installation/

```

```
3. 📝 Criando um Novo Arquivo de Teste com K6

O K6 oferece um comando nativo para gerar rapidamente um arquivo de teste básico, já com a estrutura inicial em JavaScript.

Para criar um novo teste, execute no terminal:

k6 new tests/novoteste.js

```
## ▶️ Execução
Rodar um teste específico (ex.: transferências):
```bash
k6 run tests/transferencias.test.js
```

### 📊 Tempo Real + Exportação do Relatório (Web Dashboard)
Para acompanhar o teste **em tempo real** e **exportar** o HTML ao final:
```bash
K6_WEB_DASHBOARD_EXPORT=html-report.html k6 run tests/transferencias.test.js
```
- O dashboard abre localmente durante a execução.
- O arquivo **`html-report.html`** será salvo (ex.: em `./reports/html-report.html`, se você definir esse caminho).

> Dica: caso deseje padronizar a saída, crie a pasta `reports/` e rode:
> ```bash
> mkdir -p reports && K6_WEB_DASHBOARD_EXPORT=reports/html-report.html k6 run tests/transferencias.test.js
> ```

---

## 🔗 Repositório
[banco-api-performance – main](https://github.com/djalmamelos/banco-api-performance/tree/main)
