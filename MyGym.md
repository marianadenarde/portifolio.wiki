O **MyGym** é um sistema simples de gestão de academia, criado como projeto de portfólio de **Qualidade de Software (QA)**. O objetivo principal não é o sistema em si, mas servir de base para aplicar, na prática, técnicas de teste de software: planejamento, projeto de casos de teste, execução, reporte de defeitos e automação.[text](url)

Projeto de Portfólio Pessoal 
Autor: Mariana Denarde

## Funcionalidades

| Módulo | Descrição |
|---|---|
| **Login** | Acesso restrito a funcionários, com perfis de Administrador e Recepção. |
| **Cadastro de alunos** | Cadastro, edição, consulta e inativação de alunos. |
| **Mensalidades** | Registro de pagamentos, valor pago e situação do aluno (em dia, pendente ou inadimplente). |
| **Frequência** | Registro de presença e controle de faltas dos alunos. |

## Principais regras de negócio

- CPF válido e único por aluno.
- Idade mínima de 14 anos; menores de 18 precisam de responsável.
- Tolerância de 5 dias após o vencimento; depois disso, multa e juros.
- Aluno inadimplente há mais de 30 dias fica bloqueado para registrar presença.
- Apenas uma presença por aluno por dia.

> As regras completas estão na página [Regras de Negócio](Regras-de-Negocio).

## Estrutura da documentação

- 📋 Requisitos e regras de negócio
- 🗺️ Plano de teste
- ✅ Casos de teste
- 🐞 Relatórios de bugs
- 🤖 Testes automatizados

## Status

🚧 Em desenvolvimento