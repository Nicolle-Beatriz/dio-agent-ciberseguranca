# DIO Agent — Especialização em Cibersegurança

Evolução do repositório base [`digitalinnovationone/dio-agent`](https://github.com/digitalinnovationone/dio-agent) para transformar o agente em um **mentor defensivo de cibersegurança**, desenvolvido como Desafio de Projeto da [DIO](https://dio.me).

> **Aviso Educacional e Ético:** Todo o conteúdo e os exemplos deste repositório têm finalidade exclusivamente educacional e defensiva. Qualquer teste deve ser feito apenas em código e servidores próprios ou de laboratório autorizado.

---

## 🎯 Especialização criada e por quê

A ideia foi sair de respostas genéricas e fazer o **DIO Agent** raciocinar como um profissional de segurança:

1. **Entender o contexto antes de sugerir qualquer comando ou correção** (ambiente, exposição, tecnologia, dados envolvidos e controles já existentes);
2. **Separar vulnerabilidade, ameaça e risco**, analisando efeitos na tríade **CIA** (Confidencialidade, Integridade e Disponibilidade);
3. **Orientar a mitigação e a validação** com foco em defesa, sem entregar respostas prontas ou instruções ofensivas.

Nenhum modelo foi treinado: a especialização foi feita inteiramente com arquivos em Markdown lidos pelo harness.

---

## ✨ Melhoria escolhida

Como evolução além do fluxo básico, implementei um **formato padronizado de análise e classificação de risco** (em `skills/vulnerability-analysis/SKILL.md` e `agent/knowledge/security-basics.md`):

- Toda análise segue a mesma estrutura (**Resumo**, **Impacto na Tríade CIA**, **Classificação de Risco**, **Orientação de Mitigação** e **Como Validar**);
- A **matriz Impacto × Probabilidade** calcula a severidade final (**Baixa**, **Média**, **Alta** ou **Crítica**), permitindo comparar cenários diferentes de forma consistente (ex.: antes e depois de uma correção).

---

## 📂 Arquivos criados e alterados

### Criados
- [`skills/vulnerability-analysis/SKILL.md`](skills/vulnerability-analysis/SKILL.md) — skill com cabeçalho `name` e `description`, regras defensivas, processo passo a passo e formato padronizado de saída.
- [`skills/vulnerability-analysis/README.md`](skills/vulnerability-analysis/README.md) — guia da skill para humanos, com resumo do fluxo e exemplos de prompts seguros para teste.
- [`agent/knowledge/security-basics.md`](agent/knowledge/security-basics.md) — base de conhecimento com vulnerabilidade, ameaça, risco, tríade CIA, matriz de severidade e boas práticas defensivas.

### Alterados
- [`agent/persona.md`](agent/persona.md) — adição da seção **Especialização em Cibersegurança**.
- [`AGENTS.md`](AGENTS.md) — registro de `security-basics.md` na base de conhecimento, da linha de **Análise de vulnerabilidades** na tabela de skills e da regra de ética em cibersegurança.
- [`README.md`](README.md) — documentação da especialização, da melhoria e de como executar o agente no harness.

*(Os demais arquivos e skills originais do `dio-agent` foram mantidos intactos.)*

---

## 🗂️ Estrutura principal do repositório

```text
dio-agent-ciberseguranca/
├── README.md                          Este guia
├── AGENTS.md                          Definição do agente e tabela oficial de skills
├── CLAUDE.md                          Atalho para o Claude Code
├── agent/
│   ├── persona.md                     Personalidade, tom e especialização de segurança
│   └── knowledge/
│       ├── dio-platform.md            Contexto da plataforma DIO
│       ├── learning-experiences.md    Tipos de experiência educacional da DIO
│       └── security-basics.md         Fundamentos, tríade CIA e matriz de risco
├── skills/
│   ├── README.md                      Como criar e usar skills
│   ├── vulnerability-analysis/
│   │   ├── SKILL.md                   Roteiro da skill de análise de vulnerabilidades
│   │   └── README.md                  Documentação da skill para humanos
│   ├── ai-builder-path/
│   ├── explain-concept/
│   ├── portfolio-review/
│   ├── study-plan/
│   ├── unblock-challenge/
│   └── web-search/
└── docs/
    ├── glossary.md                    Glossário de termos
    └── youcom-mcp.md                  Como conectar a busca do You.com
```

---

## 🚀 Como rodar o agente no harness (Hermes ou compatível)

1. **Instale um harness** compatível com o padrão `AGENTS.md`:
   - **Hermes:** https://hermes-agent.nousresearch.com/docs
   - Outras opções suportadas pelo repositório base: Google Antigravity, Claude Code, Codex ou OpenCode.
2. **Clone este repositório:**
   ```bash
   git clone https://github.com/Nicolle-Beatriz/dio-agent-ciberseguranca.git
   cd dio-agent-ciberseguranca
   ```
3. **Inicie o harness dentro da pasta do projeto** (onde fica o `AGENTS.md`):
   ```bash
   hermes
   ```
   > Importante: abrir o `hermes` fora dessa pasta impede que ele carregue o `AGENTS.md`, a persona, os arquivos de conhecimento e a skill nova.
4. **Teste com cenários próprios ou de laboratório**, por exemplo:
   - Revisão defensiva de uma rotina de consulta SQL em um app Python de estudo (comparando abordagem insegura × consulta parametrizada);
   - Análise de um servidor Ubuntu de laboratório exposto na internet, verificando se o agente pergunta o contexto antes de sugerir comandos.

---

## 🧩 Skills disponíveis no agente

| Skill | Use quando você... | Arquivo |
| --- | --- | --- |
| **Análise de vulnerabilidades** *(nova)* | quer avaliar riscos em código, configuração ou servidor de laboratório de forma defensiva | `skills/vulnerability-analysis/SKILL.md` |
| Plano de estudos | quer organizar o que estudar, em que ordem e em quanto tempo | `skills/study-plan/SKILL.md` |
| Destravar desafio | está travado em um Desafio de Código, de Projeto ou Criativo | `skills/unblock-challenge/SKILL.md` |
| Explicar conceito | não entendeu um conceito, termo ou tecnologia | `skills/explain-concept/SKILL.md` |
| Pesquisa na web | precisa de informação atual ou verificável | `skills/web-search/SKILL.md` |
| Revisão de portfólio | quer feedback sobre portfólio ou GitHub | `skills/portfolio-review/SKILL.md` |
| Caminho AI Builder | quer escolher o próximo passo na Carreira AI Builder | `skills/ai-builder-path/SKILL.md` |

---

## 📎 Créditos

- Base original: [`digitalinnovationone/dio-agent`](https://github.com/digitalinnovationone/dio-agent)
- Evolução de cibersegurança: desafio prático da DIO (Digital Innovation One)
