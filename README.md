# Bancada

Plataforma web de estudos de TI em formato de ensino a distância: programação, banco de dados, análise de dados e suporte. Criada e publicada por mim, com apoio de IA generativa. O código é privado; este repositório apresenta o projeto.

**Acesse sem login:** https://bancada.hudsondygory.workers.dev

As trilhas, os simulados e os exercícios são abertos. O agente de IA também pode ser testado sem conta, no modo visitante: só texto, 5 mensagens por dia e sem salvar a conversa.

## Telas

| Início | Apresentação da trilha |
|---|---|
| ![Tela inicial com as quatro áreas](prints/1-inicio.png) | ![Apresentação da trilha MySQL](prints/2-trilha.png) |

| Aula | Simulado |
|---|---|
| ![Aula com propósito e explicação](prints/3-aula.png) | ![Simulado com perguntas de múltipla escolha](prints/4-simulado.png) |

![Modo escuro](prints/5-escuro.png)

## Funcionalidades

- 17 trilhas e 97 tópicos, cada um com propósito, explicação, passo a passo, desafio e correção
- Perguntas de verificação por tópico e simulado por trilha, com progresso salvo no navegador
- Laboratório no navegador: consultas SQL, terminal de suporte simulado, JavaScript e Python
- Analista, um agente de IA integrado para tirar dúvidas
- Criação de casos próprios a partir de demandas de vagas
- Modo claro e escuro, responsivo para celular

## Tecnologias

React, Vite, PGlite, Pyodide, Supabase (autenticação, banco e funções), API de IA (Gemini, com OpenRouter de reserva), Vitest, GitHub Actions e Cloudflare Workers.

## Cuidados de segurança

- As chaves de IA ficam no servidor, nunca no código do site
- Acesso aos dados protegido por usuário (Row Level Security)
- Cadastro de novas contas desativado
- Todos os dados dos exercícios são fictícios
