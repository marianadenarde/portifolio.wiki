# Regras de Negócio – MyGym

Esta página reúne as regras de negócio do sistema MyGym. Cada regra tem um identificador (RN) para ser referenciada nos casos de teste e nos relatórios de bugs.

---

##  Login

| ID | Regra |
|---|---|
| **RN01** | Apenas usuários cadastrados podem acessar o sistema, informando e-mail e senha. |
| **RN02** | A senha deve ter no mínimo 8 caracteres, contendo pelo menos uma letra e um número. |
| **RN03** | Após 3 tentativas de login incorretas seguidas, o usuário fica bloqueado por 15 minutos. |
| **RN04** | O sistema possui dois perfis: **Administrador**, com acesso total, e **Recepção**, que não pode excluir/inativar alunos nem alterar o valor dos planos. |

---

##  Cadastro de Aluno

| ID | Regra |
|---|---|
| **RN05** | São campos obrigatórios: nome, CPF, data de nascimento, telefone e plano. |
| **RN06** | O CPF deve ser válido e único; não é permitido cadastrar dois alunos com o mesmo CPF. |
| **RN07** | A idade mínima para matrícula é de 14 anos. Alunos menores de 18 anos devem ter um responsável cadastrado. |
| **RN08** | Alunos não são excluídos, apenas **inativados**, para manter o histórico de pagamentos e frequência. |

---

##  Mensalidade

| ID | Regra |
|---|---|
| **RN09** | Os planos possuem valores fixos: **Mensal** R$ 100,00 · **Trimestral** R$ 270,00 · **Semestral** R$ 500,00. |
| **RN10** | O vencimento da mensalidade é sempre no mesmo dia da data de matrícula. |
| **RN11** | Pagamento até o vencimento: valor normal. Até 5 dias de atraso: sem multa (tolerância). A partir do 6º dia de atraso: multa de 2% + juros de 0,1% ao dia. |
| **RN12** | A situação do aluno é definida como: **Em dia** (sem atraso), **Pendente** (1 a 5 dias de atraso) ou **Inadimplente** (mais de 5 dias de atraso). |
| **RN13** | O valor pago deve ser maior que zero. |
| **RN14** | Aluno inadimplente há mais de 30 dias fica **bloqueado** para registrar presença. |

---

##  Presença e Falta

| ID | Regra |
|---|---|
| **RN15** | É permitida apenas uma presença por aluno por dia. |
| **RN16** | Alunos inativos ou bloqueados não podem registrar presença. |
| **RN17** | É contada falta quando o aluno não registra presença em um dia de treino previsto pelo seu plano (ex.: plano 3x por semana). |
| **RN18** | Após 5 faltas consecutivas, o sistema exibe um alerta para a recepção entrar em contato com o aluno. |

---

##  Ciclo de situação do aluno

Em dia → Pendente (1 a 5 dias de atraso) → Inadimplente (6+ dias) → Bloqueado (30+ dias de inadimplência)

Ao registrar o pagamento, o aluno volta para **Em dia**.