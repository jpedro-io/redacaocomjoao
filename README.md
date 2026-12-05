# ✍️ Redação com João — Guia Completo e Corretor para o ENEM

<p align="center">
  <a href="https://redacaocomjoao.vercel.app/">
    <img src="https://img.shields.io/badge/Acessar%20Plataforma-redacaocomjoao.vercel.app-2563EB?style=for-the-badge&logo=vercel&logoColor=white" alt="Demo Online" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-ES6+%20Modules-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/HTML5-Sem%C3%A2ntico-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-Design%20Tokens-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/WebGL-Shader%204KB-990000?style=for-the-badge&logo=webgl&logoColor=white" alt="WebGL" />
  <img src="https://img.shields.io/badge/Node.js-Test%20Suite-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Python-Build%20%26%20QA-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Vercel-Deploy-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
</p>

> Plataforma gratuita, independente e sem necessidade de cadastro para estudo do **ENEM**: reúne as **5 competências oficiais**, esqueleto de 30 linhas, **32 temas com 96 textos motivadores**, **13 redações modelo nota 1000 comentadas**, guia com **80+ conteúdos das 4 áreas** e um **corretor automático heurístico** calibrado pelas cartilhas oficiais Inep/FGV.

---

## 🎯 Sobre o Projeto

Desenvolvido de forma autoral a partir da experiência prática de duas notas **920** na redação do ENEM (2023 e 2024), o **Redação com João** nasceu para resolver uma dor comum de quem estuda sozinho ou na escola pública: materiais espalhados, cursinhos caros e corretores genéricos que jogam uma nota na tela sem mostrar **onde** o texto perdeu pontos.

> ⚠️ **Aviso de transparência:** Este projeto **não possui vínculo institucional com o Inep**. As redações analisadas são modelos didáticos originais construídos no padrão nota 1000, e a correção automática é **heurística** (baseada nas regras públicas das cartilhas de capacitação), servindo como apoio de estudo e não como substituta da correção humana dupla oficial.

---

## ✨ Funcionalidades Principais

| Seção | O que entrega ao estudante |
| :--- | :--- |
| **1. Competências (C1–C5)** | Explicação detalhada dos 6 níveis oficiais (`0, 40, 80, 120, 160, 200`), o que o avaliador procura, exemplos fraco × forte, regras de nota zero e tangenciamento. |
| **2. Estrutura (30 linhas)** | Distribuição ideal das 30 linhas nos 4 parágrafos (Introdução, D1, D2 e Conclusão) + checklist dos **5 elementos da proposta de intervenção** (Agente, Ação, Meio/Modo, Finalidade e Detalhamento). |
| **3. Ler o Tema** | Guia prático para interpretar **11 tipos de comandos recorrentes** (*desafios, caminhos, estigma, invisibilidade, democratização, valorização*, etc.) sem cair em tangenciamento. |
| **4. Banco de Temas** | **32 propostas completas** (13 temas oficiais de 2014 a 2026 + 19 temas inéditos de treino), filtráveis por eixo, com recorte, núcleo temático, repertórios sugeridos e **96 textos motivadores**. |
| **5. Redações Nota 1000** | **13 redações modelo comentadas parágrafo a parágrafo** + 1 estudo de caso de fuga ao tema, com marcação colorida por função argumentativa (*repertório, tese, argumento, coesão, proposta*). |
| **6. Corretor Automático** | Editor lado a lado com a proposta escolhida. Devolve nota total em faixa realista, nota por competência, **evidência exata no texto**, o que faltou para chegar aos 200 pontos e prioridades de revisão. |
| **7. Guia das 4 Áreas** | **17 disciplinas e 80+ conteúdos** de Linguagens, Ciências Humanas, Ciências da Natureza e Matemática, com resumos, fórmulas, "o que mais cai", questões oficiais comentadas e videoaulas. |
| **8. Sisu, Prouni e FIES** | Comparativo direto de regras, critérios de renda, notas de corte e funcionamento dos três programas de acesso ao ensino superior. |

---

## 🔄 Arquitetura do Motor Heurístico de Correção

```mermaid
flowchart LR
    A[Texto + Tema Selecionado] --> B[montarContexto<br/>js/engine/texto.js & estilo.js]
    B --> C[Avaliadores C1 a C5<br/>js/engine/competencias.js]
    C --> D[Travas da Cartilha<br/>Nota Zero · Tangenciamento · Teto por Amostra]
    D --> E[converterParaOficial<br/>Degraus 0 · 40 · 80 · 120 · 160 · 200 + Faixa]
    E --> F[Diagnóstico Pedagógico<br/>js/engine/explicar.js + Histórico Local]
```

- **Gramática por contexto real (`js/db/lexico.js`):** em vez de apenas caçar palavras isoladas, combina bases léxicas (166 desvios de acentuação, 40 regências, marcas de oralidade e clichês) com expressões regulares Unicode para flagrar erros de crase, concordância e vírgula entre sujeito e verbo.
- **Notas fiéis à grade oficial (`js/db/cartilhas.js` & `niveis.js`):** avalia internamente em 11 degraus de diagnóstico e converte sempre para os **6 níveis oficiais da banca (`0, 40, 80, 120, 160, 200`)** acompanhados da faixa de divergência natural entre dois corretores.

---

## 🛠️ Linguagens, Ferramentas e Tecnologias Utilizadas

Cada linguagem e ferramenta foi escolhida para manter a plataforma ultrarrápida em celulares simples, gratuita de hospedar e rigorosamente testada:

| Linguagem / Ferramenta | Categoria | Para que foi usada no projeto |
| :--- | :--- | :--- |
| **JavaScript (ES6+ Modules)** | Linguagem Principal | Implementação integral do motor heurístico de correção (`js/engine/`), bancos de temas, léxico e cartilhas (`js/db/`), roteamento SPA leve (`js/navegacao.js`) e interface reativa sem frameworks pesados. |
| **HTML5** | Marcação Semântica | Estrutura acessível da aplicação (`index.html`), organização de leitores de tela, navegação por teclado e geração da versão offline de arquivo único (`standalone.html`). |
| **CSS3 (Design Tokens + Glass UI)** | Estilização | Sistema visual modular com variáveis CSS, layout responsivo *mobile-first*, destaques coloridos das redações comentadas e suporte nativo a `prefers-reduced-motion`. |
| **WebGL (GLSL Puro)** | Gráficos / UI | Renderização do plano de fundo fluido de ~4 KB (`js/bg.js`) acelerado por GPU, com *fallback* automático em CSS estático para dispositivos modestos ou modo de economia de movimento. |
| **Web Storage API (`localStorage`)** | Persistência Local | Gravação automática do histórico de redações corrigidas e do progresso nos 80+ conteúdos (`js/progresso-local.js`), incluindo exportação e importação de backup em `.json` sem exigir conta ou banco externo. |
| **Node.js (`node:assert/strict`)** | Testes Automatizados | Execução da suíte de regressão e calibragem do motor (`test/*.js`), somando mais de **3.800 verificações** de gramática, acentuação, níveis da cartilha, explicações e integridade dos conteúdos. |
| **Python 3 + Playwright** | Build & QA Visual | Script empacotador (`tools/build-standalone.py`) que compila todo o projeto em um único `standalone.html` offline, servidor HTTP de desenvolvimento e scripts de inspeção visual responsiva (`test/visual_*.py`). |
| **Vercel** | Hospedagem & CI/CD | Publicação estática global com deploy automático a cada `git push` (`vercel.json`). |

---

## 🚀 Como Usar e Rodar Localmente

### Acesso imediato (sem instalar nada)
Acesse direto pelo navegador (computador ou celular): **[redacaocomjoao.vercel.app](https://redacaocomjoao.vercel.app/)**

### Rodando no seu computador

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/jpedro-io/redacaocomjoao.git
   cd redacaocomjoao
   ```

2. **Inicie o servidor local** (requer Python 3 ou Node.js):
   ```bash
   npm start
   # equivalente a: python3 -m http.server 8000 --bind 0.0.0.0
   ```
   Depois, abra **`http://localhost:8000`** no navegador.

3. **Rodar a suíte de testes automatizados** (requer Node.js 18+):
   ```bash
   # Teste rápido do motor principal:
   npm test

   # Suíte completa (casos, redações, explicações, níveis, acentos, calibragem, gramática, conteúdos e progresso):
   npm run test:completo
   ```

4. **Gerar a versão offline em arquivo único (`standalone.html`):**
   ```bash
   npm run build
   ```

---

## 📂 Estrutura do Projeto

```text
redacaocomjoao/
├── index.html                  # Entrada principal da aplicação web
├── standalone.html             # Versão completa empacotada para uso 100% offline
├── js/
│   ├── engine/                 # Motor heurístico (corrigir, competencias, texto, estilo, explicar)
│   ├── db/                     # Bases de dados (cartilhas, léxico, 32 temas, 96 motivadores, redações, 4 áreas)
│   ├── ui.js / ui-conteudos.js # Renderização das telas, editor de redação e cadernos de estudo
│   ├── progresso-local.js      # Persistência em localStorage + exportar/importar JSON
│   └── bg.js / glass.js        # Background em WebGL puro e efeitos visuais conscientes
├── tools/
│   └── build-standalone.py     # Empacotador Python que gera o standalone.html
├── test/                       # Suíte de testes de regressão (Node.js) e validação visual (Python)
├── package.json                # Scripts de servidor local, build e testes
└── vercel.json                 # Configuração de publicação na Vercel
```

---

## 👤 Autor

Desenvolvido por **João Pedro Campos Rocha** ([`@jpedro-io`](https://github.com/jpedro-io)) · Estudante de Sistemas de Informação no **IFBA — Campus Vitória da Conquista**.
