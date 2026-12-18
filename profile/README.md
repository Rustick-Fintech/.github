<!-- Logo institucional: inserir aqui quando estiver disponível. -->

# Rustick Financial Technologies

### **R U S**afe / s**U**re / s**W**ift / s**O**lid? — *"Rust do Tick ao Money"*

**RUStick** (*Resilient Unified System for Trading, Investments, Capital & Keys*) é um ecossistema de trading algorítmico de baixa latência, construído em **Rust**, com a plataforma aberta para traders de varejo e componentes proprietários para clientes institucionais. O objetivo é dar liberdade e transparência ao trader, eliminando plataformas caixa-preta, pausas de Garbage Collector e controles de risco fragmentados.

🌐 [Site oficial](https://rustick.traders.systems) · 📍 Brasília, DF — Brasil · 🦀 Feito em Rust

[![Rust](https://img.shields.io/badge/Rust-stable-orange?logo=rust&logoColor=white)](https://www.rust-lang.org/)
![Licença da camada aberta](https://img.shields.io/badge/camada%20aberta-MIT%20%7C%20Apache--2.0-blue)

---

## Arquitetura do ecossistema (taxonomia oficial v2.1)

Uma arquitetura determinística, da ingestão de dados de mercado à auditoria criptográfica:

| Camada | Nome | Papel |
| :--- | :--- | :--- |
| **Ecossistema** | **RUStick** | Plataforma guarda-chuva e base de protocolos abertos (`traders.systems`), aberta para o varejo. |
| **Motor de execução** | **systRUSt** (crates `systrust-*`) | Motor de execução headless e sem GC, com gestão integrada de riscos (`systrust-risk-gate`) para uso institucional. |
| **eDSL de estratégias** | **RUStalk** (crates `rustalk-*`) | DSL embarcada em Rust para estratégias L2/L3 determinísticas, compiladas em artefatos `.rstkbot` (WASM AOT) verificáveis, com paridade entre backtest e operação real. |
| **Copiloto técnico** | **thRUSt** (crates `thrust-*`) | Assistente cognitivo **somente leitura**, fluente em RUStalk, para síntese de teses, auditoria estática/lógica de código e testes de estresse de estratégias. |
| **Cockpit & auditoria** | **Cockpit** | Interface operacional web/desktop leve, com PnL líquido real e **provas de Merkle** para trilhas de execução à prova de adulteração. |

---

## Nossos quatro pilares

- **R U Safe?** — Segurança de memória sem Garbage Collection, filtro de risco obrigatório e controle soberano das chaves (**BYOK**).
- **R U Sure?** — Matemática determinística em ponto fixo (`i64`), execução sem caixa-preta e trilhas de auditoria criptográfica verificáveis (`rustick-audit-verify`).
- **R U Swift?** — Dados de mercado em memória compartilhada sem locks, hot path sem alocação e arquitetura nativa para a B3 PUMA (`UMDF` / `EntryPoint`).
- **R U Solid?** — Máquinas de estado de risco explícitas (`AuctionGuard`, *Self-Trade Prevention*, *Dual-Lane Throttler* e `Reconciling` estrito quando o resultado de uma ordem é desconhecido). Parar sempre zera a posição.

---

## Modelo transparente: aberto para o varejo, proprietário para o institucional

Declaramos nossas fronteiras de licenciamento com clareza desde o primeiro dia:

| Camada | Escopo | Licença |
| :--- | :--- | :--- |
| **Aberta — plataforma RUStick para o varejo (operação local)** | `rustick-core`, `rustick-protocol`, `rustick-audit-verify`, `rustalk-*` e o componente **`BasicRiskGate`** (filtro de risco aberto para operação local de traders de varejo) | **MIT OR Apache-2.0** |
| **Proprietária — componentes institucionais** | **systRUSt**: `systrust-*`, incluindo `systrust-risk-gate` (gestão integrada de riscos), gestão de capital em camadas / múltiplas contas e sessão binária com a B3; e **thRUSt**: `thrust-*` | **Comercial proprietária** |
| **Estratégias da comunidade** | Estratégias `.rstkbot` de terceiros | **100% do autor** |

> **Nota de nomenclatura:** `BasicRiskGate` é o nome de um **componente/tipo em Rust** (`PascalCase`), e não de um repositório ou crate. Repositórios e crates seguem `kebab-case` — o `BasicRiskGate` fica dentro de `rustick-core` ou, se for separado no futuro, em uma crate `rustick-*` em `kebab-case`.

> A camada aberta nunca depende da camada proprietária nem de SDKs proprietários, e nenhuma dependência copyleft (`GPL`/`LGPL`/`AGPL`) é aceita.

### Status dos repositórios

Os repositórios da organização estão em **fase de estruturação privada**. Todo repositório novo começa privado e só é aberto ao público quando atingir maturidade e houver autorização explícita. Os nomes acima identificam crates e componentes do ecossistema, e não repositórios públicos já disponíveis.

---

## Contribuições e fluxo amigável a IA (BYOAI + MCP)

Recebemos engenheiros Rust, pesquisadores quantitativos e especialistas em microestrutura de mercado.

- **RFCs de arquitetura:** as decisões centrais de design ficam em `docs/`, como RFCs versionadas em Markdown (compatíveis com Obsidian).
- **Bring Your Own AI (BYOAI):** cada repositório traz um `AGENTS.md` (com `CLAUDE.md` e `GEMINI.md` apontando para ele), para que colaboradores usem a ferramenta de IA que preferirem sobre protocolos abertos (**MCP**).
- **CLA:** contribuições externas às crates open source exigem um Contributor License Agreement, para manter juridicamente sólidas tanto a base aberta quanto a camada comercial.

---

## Avisos legais e de marca

- **Aviso sobre o software:** RUStick, systRUSt, RUStalk e thRUSt são **ferramentas de engenharia de software e infraestrutura**. Nada em nossos repositórios, documentação ou saídas do copiloto constitui recomendação de investimento, gestão de carteira ou garantia de retorno financeiro. Operar derivativos financeiros envolve risco substancial de perda.
- **Aviso sobre a marca Rust:** este ecossistema é construído com a linguagem de programação Rust e **não** é afiliado, patrocinado nem endossado pela Rust Foundation.
