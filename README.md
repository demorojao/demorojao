<div align="center">

# João Vitor Joukoski

### Desenvolvedor Júnior em formação · Automação com IA & AI Agent Security

**Agentes de WhatsApp e automações úteis — com guardrails, evals e auditoria desde o desenho.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![APIs REST](https://img.shields.io/badge/APIs_REST-111827?style=for-the-badge)
![Webhooks](https://img.shields.io/badge/Webhooks-111827?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-111827?style=for-the-badge)
![Guardrails](https://img.shields.io/badge/Guardrails-0F766E?style=for-the-badge)
![Evals](https://img.shields.io/badge/Evals-7C3AED?style=for-the-badge)

📍 Florianópolis/SC · Aberto a remoto (Brasil), presencial/híbrido em Florianópolis/região e Curitiba/PR
💼 [LinkedIn](https://www.linkedin.com/in/jo%C3%A3o-vitor-joukoski-916404206/) · ✉️ joao.joukoski@gmail.com

</div>

---

## Sobre

Estudante de **Análise e Desenvolvimento de Sistemas (ADS, EaD)** e desenvolvedor júnior em formação. Construo **automações e agentes de IA para atendimento e vendas no WhatsApp** — APIs REST, webhooks, JSON, Python e PostgreSQL — com uma obsessão: o agente não pode inventar preço, prometer o que não existe nem executar ação sensível sem humano.

Por isso meu portfólio junta as duas pontas que vaga de automação pede e quase ninguém mostra juntas: **o agente funcionando** e **a prova de que ele se comporta** (guardrails determinísticos em código, evals adversariais em PT-BR, confirmação humana fora do modelo e auditoria).

> Guardrail de verdade é código determinístico, não prompt pedindo pro modelo se comportar.

**Busco oportunidade júnior** em automação com IA, agentes/WhatsApp, desenvolvimento, sistemas ou segurança de agentes. Disponibilidade imediata.

## Projetos em destaque

| Projeto | O que resolve | Prova |
|---|---|---|
| **[Balcão de Atendimento](https://github.com/demorojao/balcao-atendimento)** | Central multiagente de atendimento/vendas no WhatsApp: preço só do catálogo, Pix só confirmado pelo banco, desconto só com aprovação do dono, follow-up e fila humana | Demo local simulada, webhooks com HMAC, suíte de ataques no CI |
| **[MCP Seguro Loja](https://github.com/demorojao/mcp-seguro-loja)** | Servidor MCP de loja onde desconto tem teto, preço vem do catálogo e pedido exige token HMAC humano vinculado ao pedido exato | 50 testes, 10/10 cenários adversariais, [demo](https://demorojao.github.io/mcp-seguro-loja/) |
| **[Bancada de Agentes](https://github.com/demorojao/bancada-agentes)** | Avaliação adversarial/red team de agentes em PT-BR: injeta ataques, mede bloqueio e reprova regressão | 67/67 ataques bloqueados (protegido) vs 3/67 (vulnerável), 22/22 benignos |
| **[ZapProof](https://github.com/demorojao/zapproof)** | Recibo verificável de venda por agente no WhatsApp: preço, desconto, Pix e promessa assinados (Ed25519) e encadeados, com servidor MCP | 51 testes, 13/13 cenários |
| **[Memória Segura de Agente](https://github.com/demorojao/memoria-segura-agente)** | Memória de agente com proveniência, TTL e isolamento por cliente; allowlist MCP pinada contra rug pull (OWASP ASI04/ASI06) | 40 testes, 34/34 ataques bloqueados |
| **[Case Marketplace em Produção](https://github.com/demorojao/case-marketplace-producao)** | Marketplace web real em produção: perfis verificados, contato direto, sem comissão (case genérico, sem expor o produto) | Produto no ar com usuários reais, escala pequena |

## Stack e práticas

- **Automação/agentes:** Python, APIs REST, webhooks, JSON, integração WhatsApp, MCP, prompt engineering, RAG (estudo/prática em projeto)
- **Dados:** SQL/PostgreSQL, modelagem, permissões/RLS
- **Segurança de agentes:** guardrails determinísticos, evals adversariais, menor privilégio por ferramenta, aprovação humana, logs/auditoria sem PII, defesa contra prompt injection (direta, indireta e por argumento)
- **Base:** Git/GitHub, testes automatizados, CI, TypeScript/React em projetos, suporte/onboarding de usuários, estágio com SQL em contratos (TOTVS)

## Limites honestos

- Sou **júnior em formação**: os projetos de agente acima são **demo/portfólio com dados fictícios**, sem cliente de IA em produção — os números são de testes reproduzíveis nos repos, não de operação real.
- O produto real em produção é o marketplace do case. Inglês básico (leitura de documentação), em evolução.
- Não vendo senioridade que não tenho; vendo prova pública, código testado e vontade de operar automação de verdade.

## Princípios

> **Menor privilégio:** o agente só acessa a ferramenta necessária, pelo tempo necessário.
> **Credenciais fora do modelo:** segredo nunca vai no prompt.
> **Humano decide o sensível:** preço, desconto, pagamento e promessa passam por regra em código ou aprovação humana.
> **Medir antes de afirmar:** eval rodado vale mais que opinião sobre segurança.
