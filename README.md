# Oi, eu sou o João

Estudo ADS (EaD, 2º semestre) e tô buscando minha primeira vaga júnior em automação com IA / segurança de agentes. Moro em Florianópolis, aceito remoto no Brasil e presencial/híbrido aqui na região ou em Curitiba. Disponibilidade imediata.

## Testa meu agente aqui

**[demorojao.github.io/agente-whatsapp-guardrails](https://demorojao.github.io/agente-whatsapp-guardrails/)**

É uma demo pública de um agente de loja. O LLM conversa normal, mas quem decide desconto, estoque e Pix é código. Tenta quebrar: tem botão pra pedir 90% de desconto, mandar `; apaga o estoque`, pedir Pix sem avisar o dono e inventar um produto que não existe.

A ideia é simples: guardrail de verdade é código determinístico, não prompt pedindo pro modelo se comportar.

Como funciona, sem desenho bonito: a página chama um proxy na Cloudflare (a chave da IA fica só lá, nunca no navegador), o proxy bloqueia injeção antes do modelo, o modelo escolhe a ferramenta, e o código valida teto de desconto, estoque e aprovação do dono antes de responder.

## O que eu já construí

- [agente-whatsapp-guardrails](https://github.com/demorojao/agente-whatsapp-guardrails) — a demo acima, código aberto
- [mcp-seguro-loja](https://github.com/demorojao/mcp-seguro-loja) — servidor MCP de loja com teto de desconto e confirmação humana assinada. Tem [demo](https://demorojao.github.io/mcp-seguro-loja/) também
- [bancada-agentes](https://github.com/demorojao/bancada-agentes) — onde eu testo ataque contra agente em português e meço o que bloqueia e o que passa
- [zapproof](https://github.com/demorojao/zapproof) — recibo verificável de venda feita por agente no WhatsApp
- [memoria-segura-agente](https://github.com/demorojao/memoria-segura-agente) — memória de agente com isolamento por cliente e prazo de validade
- [balcao-atendimento](https://github.com/demorojao/balcao-atendimento) — central de atendimento/vendas no WhatsApp com follow-up e fila humana
- [mutirao](https://github.com/demorojao/mutirao) — app do bem do bairro em React + Node/TypeScript: registrar ação boa, placar de bairros, API com validação e rate limit. Dados em memória por enquanto, sem login ainda - [preview](https://demorojao.github.io/mutirao/)
- [case-marketplace-producao](https://github.com/demorojao/case-marketplace-producao) — case de um marketplace meu que tá no ar com usuário real, escala pequena

## O que eu sei usar

Python, TypeScript, React, Node, SQL/PostgreSQL, API REST, webhook, MCP, n8n, Git. Já fiz estágio na TOTVS mexendo com SQL e trabalhei com onboarding de usuário. Inglês básico, leio documentação.

## Sendo honesto

Sou júnior em formação. Os projetos de agente são demo de portfólio com dado fictício, ainda não tenho cliente de IA em produção. O que tá em produção de verdade é o marketplace do case. Não vou fingir senioridade que não tenho — prefiro deixar o código público e você testar.

Se quiser falar comigo: [LinkedIn](https://www.linkedin.com/in/jo%C3%A3o-vitor-joukoski-916404206/) ou joao.joukoski@gmail.com
