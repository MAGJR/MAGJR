<h1 align="center">Marco Antonio Gonzales Junior</h1>

<p align="center"><strong>Desenvolvedor Backend · Node.js, TypeScript e C#/.NET</strong><br>APIs, processamento assíncrono e integrações de produto.</p>

<p align="center">
  <code>Node.js</code> · <code>TypeScript</code> · <code>C#/.NET</code> · <code>PostgreSQL</code> · <code>Redis</code> · <code>BullMQ</code> · <code>Express</code>
  · <code>NestJs</code> · <code>Distributed Systems</code> 
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/marco-antonio-gonzales-junior-25b145218/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge"></a>
  <a href="https://cyriusx.com/"><img alt="Site da CyriusX" src="https://img.shields.io/badge/CyriusX-243449?style=for-the-badge"></a>
  <a href="https://mag.cyriusx.com/"><img alt="Site da MAG" src="https://img.shields.io/badge/CyriusX-243449?style=for-the-badge"></a>
   <a href="https://chronosx.cyriusx.com/"><img alt="Site da ChronosX" src="https://img.shields.io/badge/CyriusX-243449?style=for-the-badge"></a>
  <a href="https://github.com/MAGJR/api-products"><img alt="Projeto API Products" src="https://img.shields.io/badge/API%20Products-157A6E?style=for-the-badge"></a>
</p>

## Sobre mim

Na CyriusX, lidero decisões de arquitetura e também implemento as soluções, do processamento assíncrono às integrações de produto. Abaixo estão alguns projetos e as decisões técnicas por trás deles.

## Projetos em destaque

### AstroLovers: cinco microsserviços, um aplicativo

Projetei a arquitetura e implementei os cinco microsserviços que dão suporte ao app React Native:

| Serviço | O que implementei |
| --- | --- |
| **Core** | Onboarding, acesso por plano e exclusão de contas com jobs persistidos em PostgreSQL. |
| **Feed** | Reposição de recomendações com Redis e BullMQ quando a lista atinge o mínimo, sem recalcular dentro da requisição. |
| **[Chat](https://github.com/CyriusX/App-Relationship-Chat)** | Mensagens em tempo real com Socket.IO e PostgreSQL. O servidor só confirma o envio depois de gravar a mensagem, para o app não mostrar como enviada uma mensagem que não foi persistida. |
| **Media** | Uploads de arquivos para o MinIO. |
| **Notifications** | Caixa de entrada, preferências e processamento assíncrono de eventos. |

### MAG: integrações e ferramentas MCP

Implementei ferramentas MCP customizadas para usar integrações HTTP no runtime e um servidor MCP para gerir e recuperar documentos. Trabalhei nas integrações com Google Ads, Google Search Console, Linear e serviços internos. No billing, usei o ID do evento da Stripe para evitar crédito duplicado no reprocessamento de webhooks.

[Ver release do instalador MAG Companion](https://github.com/CyriusX/MAG-COMPANION/releases/latest)

### ChronosX: recuperação de uploads no agente Windows

Implementei uma fila persistente em SQLite no agente C#/.NET. Se a rede cai, a captura fica pendente e o agente tenta enviar novamente; a confirmação no backend é idempotente. Os arquivos enviados são armazenados no MinIO.

[Ver releases do ChronosX](https://github.com/CyriusX/ChronosX-Releases/releases)

### [API Products: transações e concorrência no estoque](https://github.com/MAGJR/api-products)

Projeto de portfólio em Node.js, TypeScript, Express e PostgreSQL. Coloquei a criação do pedido, a gravação dos itens e a baixa de estoque na mesma transação. Se uma etapa falha, nenhuma alteração é confirmada. A baixa usa um `UPDATE` condicional para impedir que duas compras levem a última unidade. Os testes de integração verificam o rollback e confirmam que só um dos dois pedidos concorrentes é gravado.

## Mais código público

- **[Second Brain](https://github.com/MAGJR/Second-brain)** — servidor MCP em TypeScript para Obsidian, com sincronização Git, verificação de revisão para evitar sobrescritas e testes de integração.
- **[Solarfy](https://github.com/MAGJR/solarfy-web-vercel)** — aplicação web com React, Next.js, TypeScript, Tailwind CSS e PostgreSQL.
