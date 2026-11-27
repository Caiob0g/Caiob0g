<h1>Caio Bogdezevicius</h1>

**Full-stack · Dados · BI · Automação** · Balneário Camboriú, SC

Construo sistemas que tiram dados de onde eles ficam presos (CRM, PDFs, planilhas, plataformas de anúncio), tratam, conferem e entregam em painéis e ferramentas que a equipe usa todo dia. Hoje faço isso para um grupo imobiliário, atendendo vendas, marketing, financeiro, RH e operação.

```
CRM ─▶ sync a cada 10 min ─▶ Postgres ─▶ regras + auditoria ─▶ Painel · Meta Ads · Google Ads · Assistente de IA
```

<p>
  <a href="https://www.linkedin.com/in/caiobogdezevicius/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-caiobogdezevicius-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
</p>

## Stack

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Deno](https://img.shields.io/badge/Deno-000000?style=flat-square&logo=deno&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Meta](https://img.shields.io/badge/Meta_Conversions_API-0467DF?style=flat-square&logo=meta&logoColor=white)
![Google Ads](https://img.shields.io/badge/Google_Ads_API-4285F4?style=flat-square&logo=googleads&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)

## Projetos

São sistemas internos que lidam com dados de clientes, então o código fica em repositórios privados. Posso apresentar cada um em uma conversa.

| Projeto | O que faz | Tecnologia |
|---|---|---|
| **CRIS** · inteligência de funil | Envia cada avanço do lead no CRM para a Meta Conversions API e o Google Ads, e mostra funil, ROAS, SLA e coortes num painel com assistente de IA e permissão por time no banco | React, TypeScript, Supabase, Edge Functions, pg_cron, RLS |
| **CRI PRO** · gestão comercial | Três portais (gestão, corretor e leads), controle global de cota da API do CRM, copiloto de IA com escopo por usuário, DISC e DRE auditado por testes | React, TypeScript, Supabase, OpenAI, Vitest |
| **Padrão Adim** · portal de operação | Inadimplência com gatilhos no banco, análise de locação por IA a partir de PDF e sincronização agendada com o sistema imobiliário | React, Supabase, GitHub Actions, pdf.js |
| **Central Adim** · indicadores | ETL incremental em Python puro, dados pessoais removidos antes da nuvem, auditoria independente dos números e Modo TV | Python, Supabase, Vercel |
| **Conciliação Adim** · financeiro | Lê faturas em PDF e CSV de vários fornecedores, confere com o total impresso e com o CRM, e aponta divergências e valor em risco | Python, React, Vite |
| **Gente Adim** · RH | Organograma, folha, férias, treinamentos e triagem de currículos com IA, com gravação versionada e tempo real | JavaScript, Supabase Realtime |
| **Recebíveis Brava Norte** | Comissões e carteira de um empreendimento extraídas de PDFs, com agente de IA e estudo de rentabilidade por link | React 19, Tailwind 4, shadcn/ui, Supabase |
| **Calculadora de Rentabilidade** | O corretor monta na frente do cliente o estudo de um imóvel: rentabilidade, desencaixe de caixa, renda de aluguel e índices de mercado, com exportação | JavaScript, Chart.js, D3, Three.js |
| **VINCI** · produto próprio | App de hábitos e metas com XP, sequências, conquistas, lembretes agendados, IA, Stripe e Google Agenda | React, Base44, Deno, Stripe |
| **Clube de Benefícios Adim** | Site migrado de um gerador de apps para React + Vite, com plugin de build que tira do bundle os dados não publicados | React, Vite, Framer Motion |

## Como trabalho

- **Primeiro ler, depois mexer.** Exploro as fontes só em leitura, planejo e só então altero produção, com aprovação.
- **Número tem que bater.** Todo painel tem auditoria contra a fonte ao vivo e contra o BI que já existia.
- **Dado pessoal não vaza.** Hash na origem, permissões no banco e scripts que travam a publicação se algo sensível sobrar.
- **Falha silenciosa vira alerta.** Cada rotina tem uma linha de saúde e avisa quando para.
- **IA como ferramenta.** Desenvolvo com apoio de agentes de IA, sempre com revisão, testes e as decisões nas minhas mãos.
