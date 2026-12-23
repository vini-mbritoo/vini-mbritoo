<p align="right">

[![Português](https://img.shields.io/badge/Português-009C3B?style=for-the-badge)](README.md)
[![English](https://img.shields.io/badge/English-012169?style=for-the-badge)](README.en.md)

</p>

# Vinícius Brito

**Desenvolvedor de Software** · TypeScript · Next.js · Kotlin · PostgreSQL\
Feira de Santana, BA · Aberto a estágio e vagas júnior (remoto ou presencial)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vin%C3%ADcius-brito-061083408/)

```text
vini@feira $ whoami
Engenharia de Software · UNIFAN (2026–2030) | Logística & Automação · Visional
Foco: Web Full-Stack, Mobile Android, Dados e Agentes de IA
```

Construo aplicações web, mobile e automações para resolver problemas práticos do dia a dia. Comecei automatizando planilhas, inventários e geração de etiquetas na rotina de logística — hoje desenvolvo produtos completos com banco relacional, segurança por linha (RLS), testes automatizados e integração com IA generativa.

## Projetos em destaque

### [Financees](https://github.com/vini-mbritoo/Financees): finanças pessoais e controle patrimonial · [Demo](https://financees-six.vercel.app)

Aplicação full-stack (Web + Android via Capacitor) que reúne contas, cartões com projeção de faturas parceladas, investimentos, metas e importação bancária em uma experiência conversacional:\
`OFX/CSV ou Open Finance → Normalização & Deduplicação → Patrimônio & Faturas → Copiloto IA`.

- **Precisão financeira e segurança.** Valores armazenados estritamente em centavos inteiros (nunca `float`), isolamento por usuário com Row Level Security (RLS) no PostgreSQL, senhas locais com `scrypt` e cookies `HttpOnly` assinados com HMAC-SHA256.
- **Copiloto IA com ferramentas reais.** Integração com Google Gemini operando sobre 8 ferramentas somente leitura nos dados do usuário, com fallback analítico determinístico local quando sem chave.
- **Arquitetura pronta para Open Finance.** Importação `.OFX`/`.CSV` com deduplicação e integração estruturada para Open Finance Brasil via Pluggy.
- **Qualidade e entrega contínua.** Tipagem estrita com TypeScript + Zod, migrações com Drizzle ORM, testes automatizados com Vitest e deploy em produção na Vercel.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle-C5F74F?style=flat-square&logo=drizzle&logoColor=black)
![Gemini](https://img.shields.io/badge/Gemini_AI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

### [AlarmeFUTURE](https://github.com/vini-mbritoo/AlarmeFUTURE): alarme Android nativo com desafios e sensores

Aplicativo Android nativo **offline-first** (sem conta e sem rastreamento) com alarmes por desafios físicos/cognitivos, relógio mundial com clima, cronômetro e temporizador flutuante.

- **Desafios com sensores no aparelho.** 5 modos de desligamento, incluindo exercícios físicos detectados via `SensorManager` (flexões, polichinelos, agachamentos e passos), matemática dinâmica, digitação anti-cola e sequências de memória.
- **Organização e persistência robusta.** Pastas e subpastas ilimitadas com breadcrumbs, banco SQLite via Room com migrações versionadas (`1 → 2 → 3 → 4`) e Jetpack DataStore.
- **Recursos nativos de sistema.** Receptores *Direct Boot aware* para disparo após reinício, serviços *foreground*, mini-temporizador flutuante (`TYPE_APPLICATION_OVERLAY`) e widget nativo (`AppWidgetProvider`) com clima em tempo real via Open-Meteo.
- **Arquitetura em camadas.** Separação clara em `data`, `domain`, `receiver`, `service`, `ui` e `widget`, com Design System próprio em Material 3 e testes unitários.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![SQLite](https://img.shields.io/badge/Room_SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

### [FITOOD](https://github.com/vini-mbritoo/FITOOD): nutrição e cardápio inteligente com visão computacional

Aplicativo mobile-first (Web + Android via Capacitor) para registro alimentar por foto, leitura de tabelas nutricionais, metas calóricas (Mifflin-St Jeor / IMC), hidratação e geração de cardápios personalizados.

- **Análise multimodal segura.** Reconhecimento de refeições e rótulos via Google Gemini executado em Supabase Edge Functions (Deno), mantendo todas as chaves sensíveis isoladas no servidor.
- **Banco e pipeline mobile.** PostgreSQL com políticas RLS no Supabase, integração nativa de câmera/assinaturas via Capacitor + RevenueCat e build automatizado de APK no GitHub Actions.
- **Validação automatizada.** Testes de interface e regras com Vitest + Testing Library.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

### Outros projetos

- **[Calculadora de Frete (UNIFAN)](https://github.com/vini-mbritoo/Site-Trabalho-UNIFAN)** · [Demo](https://calculocusto-vini-1397.vercel.app) — Modelagem de função matemática de custo de frete transformada em calculadora web interativa com gráfico e tabela de amostragem.

## Stack

**Principal:** TypeScript, React, Next.js, Vite, Tailwind CSS, PostgreSQL, Supabase, Drizzle ORM, Kotlin, Jetpack Compose, Git

**Mobile & Testes:** Android (Room, DataStore, Widgets), Capacitor, Vitest, Testing Library, GitHub Actions

**Dados, Automação & Outros:** Python, C, SQL, Excel, Power BI, Google Gemini API

**Interesses:** IA generativa, agentes de IA, engenharia de contexto e automação de rotinas operacionais

## Formação & Idiomas

- **Engenharia de Software** · UNIFAN (2026–2030) · **Power BI** (Hashtag Treinamentos)
- **Idiomas:** Português (nativo) · Inglês (intermediário — inFlux, livro 4/5)
