# SaúdeDigital — Regras de Negócio

**Modelagem de Banco de Dados**
Documento 02 de 07

---

## 1. Introdução

As regras de negócio descrevem como a clínica funciona na prática e orientam toda a modelagem. Cada regra abaixo será traduzida, nas etapas seguintes, em uma entidade, um relacionamento ou uma restrição do banco de dados.

## 2. Regras de negócio

### RN01 — Paciente

Cada paciente possui um cadastro único, identificado também pelo seu CPF, que não pode se repetir.

**Dados do paciente:** identificador, nome, CPF, data de nascimento, sexo (M, F ou O), telefone, e-mail, endereço (com CEP) e data de cadastro.

### RN02 — Médico

Cada médico possui um cadastro próprio, identificado também pelo seu CRM, que não pode se repetir.

**Dados do médico:** identificador, nome, CRM, telefone, e-mail e situação cadastral (ativo ou inativo).

### RN03 — Especialidade

Uma especialidade representa uma área médica, como Cardiologia, Dermatologia, Pediatria, Ortopedia e Clínica Geral. O nome da especialidade não pode se repetir, e uma mesma especialidade pode estar associada a vários médicos.

**Dados da especialidade:** identificador, nome e descrição.

### RN04 — Médico e especialidade

Um médico pode possuir uma ou mais especialidades, e uma especialidade pode pertencer a vários médicos. Trata-se de um relacionamento de muitos para muitos (N:N), que será resolvido por uma entidade associativa chamada `MEDICO_ESPECIALIDADE`.

### RN05 — Consulta

Uma consulta ocorre entre um paciente e um médico, em uma data e um horário determinados. Por isso, toda consulta deve identificar obrigatoriamente o **paciente**, o **médico** e a **data/hora**.

**Dados da consulta:** identificador, paciente, médico, data/hora, status e motivo.

### RN06 — Paciente e consulta

Um paciente pode realizar várias consultas, mas cada consulta pertence a um único paciente (**1:N**).

### RN07 — Médico e consulta

Um médico pode realizar várias consultas, mas cada consulta é realizada por um único médico (**1:N**).

### RN08 — Prontuário

Uma consulta pode gerar, no máximo, um registro de prontuário, e cada prontuário pertence a uma única consulta (**1:0..1**). Uma consulta pode ainda não ter prontuário, por exemplo quando foi agendada mas ainda não aconteceu.

**Dados do prontuário:** identificador, consulta, queixa principal, diagnóstico, observações, prescrição e data do registro.

### RN09 — Status da consulta

Toda consulta possui um status, que só pode assumir um dos valores abaixo. Ao ser criada, a consulta recebe o status `AGENDADA`, caso nenhum outro seja informado.

| Status | Significado |
|---|---|
| `AGENDADA` | Consulta marcada, ainda não confirmada |
| `CONFIRMADA` | Presença confirmada pelo paciente |
| `REALIZADA` | Atendimento ocorreu |
| `CANCELADA` | Consulta cancelada |
| `NAO_COMPARECEU` | Paciente não compareceu |

## 3. Resumo de cardinalidade e opcionalidade

Na modelagem conceitual, cada relacionamento define a **cardinalidade** (quantidade máxima de ocorrências) e a **opcionalidade** (se a participação é obrigatória ou opcional).

| Relacionamento | Cardinalidade | Opcionalidade (Lado A → Lado B) | Regra |
|---|---|---|---|
| **Paciente — Consulta** | `1:N` | Um paciente **pode** realizar várias consultas (opcional); uma consulta **deve** pertencer a um único paciente (obrigatória). | RN06 |
| **Médico — Consulta** | `1:N` | Um médico **pode** realizar várias consultas (opcional); uma consulta **deve** ser realizada por um único médico (obrigatória). | RN07 |
| **Médico — Especialidade** | `N:N` | Um médico **deve** possuir ao menos uma especialidade (obrigatória); uma especialidade **pode** estar associada a vários médicos (opcional). | RN04 |
| **Consulta — Prontuário** | `1:0..1` | Uma consulta **pode** gerar um prontuário (opcional); um prontuário **deve** pertencer a uma única consulta (obrigatória). | RN08 |

Ao resolver o relacionamento `N:N` na etapa lógica, ele se desdobra em dois relacionamentos `1:N` obrigatórios do lado da entidade associativa `MEDICO_ESPECIALIDADE`.

---

## 4. Rastreabilidade (Requisitos × Regras de Negócio)

| Requisito Funcional | Regras de Negócio Associadas |
|---|---|
| RF01 — Cadastrar pacientes | RN01 |
| RF02 — Cadastrar médicos | RN02 |
| RF03 — Cadastrar especialidades | RN03 |
| RF04 — Relacionar médicos às suas especialidades | RN04 |
| RF05, RF06, RF07, RF08 — Registrar consultas (paciente, médico, data/hora) | RN05, RN06, RN07, RN08 |
| RF09 — Controlar o status da consulta | RN09 |
| RF10, RF11 — Registrar prontuário e manter histórico | RN08 |
| RF12, RF13, RF14, RF15 — Consultas de agenda, período, histórico e especialidade | RN05, RN08, RN09# SaúdeDigital — Regras de Negócio

**Modelagem de Banco de Dados**
Documento 02 de 07

---

## 1. Introdução

As regras de negócio descrevem como a clínica funciona na prática e orientam toda a modelagem. Cada regra abaixo será traduzida, nas etapas seguintes, em uma entidade, um relacionamento ou uma restrição do banco de dados.

## 2. Regras de negócio

### RN01 — Paciente

Cada paciente possui um cadastro único, identificado também pelo seu CPF, que não pode se repetir.

**Dados do paciente:** identificador, nome, CPF, data de nascimento, sexo (M, F ou O), telefone, e-mail, endereço (com CEP) e data de cadastro.

### RN02 — Médico

Cada médico possui um cadastro próprio, identificado também pelo seu CRM, que não pode se repetir.

**Dados do médico:** identificador, nome, CRM, telefone, e-mail e situação cadastral (ativo ou inativo).

### RN03 — Especialidade

Uma especialidade representa uma área médica, como Cardiologia, Dermatologia, Pediatria, Ortopedia e Clínica Geral. O nome da especialidade não pode se repetir, e uma mesma especialidade pode estar associada a vários médicos.

**Dados da especialidade:** identificador, nome e descrição.

### RN04 — Médico e especialidade

Um médico pode possuir uma ou mais especialidades, e uma especialidade pode pertencer a vários médicos. Trata-se de um relacionamento de muitos para muitos (N:N), que será resolvido por uma entidade associativa chamada `MEDICO_ESPECIALIDADE`.

### RN05 — Consulta

Uma consulta ocorre entre um paciente e um médico, em uma data e um horário determinados. Por isso, toda consulta deve identificar obrigatoriamente o **paciente**, o **médico** e a **data/hora**.

**Dados da consulta:** identificador, paciente, médico, data/hora, status e motivo.

### RN06 — Paciente e consulta

Um paciente pode realizar várias consultas, mas cada consulta pertence a um único paciente (**1:N**).

### RN07 — Médico e consulta

Um médico pode realizar várias consultas, mas cada consulta é realizada por um único médico (**1:N**).

### RN08 — Prontuário

Uma consulta pode gerar, no máximo, um registro de prontuário, e cada prontuário pertence a uma única consulta (**1:0..1**). Uma consulta pode ainda não ter prontuário, por exemplo quando foi agendada mas ainda não aconteceu.

**Dados do prontuário:** identificador, consulta, queixa principal, diagnóstico, observações, prescrição e data do registro.

### RN09 — Status da consulta

Toda consulta possui um status, que só pode assumir um dos valores abaixo. Ao ser criada, a consulta recebe o status `AGENDADA`, caso nenhum outro seja informado.

| Status | Significado |
|---|---|
| `AGENDADA` | Consulta marcada, ainda não confirmada |
| `CONFIRMADA` | Presença confirmada pelo paciente |
| `REALIZADA` | Atendimento ocorreu |
| `CANCELADA` | Consulta cancelada |
| `NAO_COMPARECEU` | Paciente não compareceu |

## 3. Resumo de cardinalidade e opcionalidade

Na modelagem conceitual, cada relacionamento define a **cardinalidade** (quantidade máxima de ocorrências) e a **opcionalidade** (se a participação é obrigatória ou opcional).

| Relacionamento | Cardinalidade | Opcionalidade (Lado A → Lado B) | Regra |
|---|---|---|---|
| **Paciente — Consulta** | `1:N` | Um paciente **pode** realizar várias consultas (opcional); uma consulta **deve** pertencer a um único paciente (obrigatória). | RN06 |
| **Médico — Consulta** | `1:N` | Um médico **pode** realizar várias consultas (opcional); uma consulta **deve** ser realizada por um único médico (obrigatória). | RN07 |
| **Médico — Especialidade** | `N:N` | Um médico **deve** possuir ao menos uma especialidade (obrigatória); uma especialidade **pode** estar associada a vários médicos (opcional). | RN04 |
| **Consulta — Prontuário** | `1:0..1` | Uma consulta **pode** gerar um prontuário (opcional); um prontuário **deve** pertencer a uma única consulta (obrigatória). | RN08 |

Ao resolver o relacionamento `N:N` na etapa lógica, ele se desdobra em dois relacionamentos `1:N` obrigatórios do lado da entidade associativa `MEDICO_ESPECIALIDADE`.

---

## 4. Rastreabilidade (Requisitos × Regras de Negócio)

| Requisito Funcional | Regras de Negócio Associadas |
|---|---|
| RF01 — Cadastrar pacientes | RN01 |
| RF02 — Cadastrar médicos | RN02 |
| RF03 — Cadastrar especialidades | RN03 |
| RF04 — Relacionar médicos às suas especialidades | RN04 |
| RF05, RF06, RF07, RF08 — Registrar consultas (paciente, médico, data/hora) | RN05, RN06, RN07, RN08 |
| RF09 — Controlar o status da consulta | RN09 |
| RF10, RF11 — Registrar prontuário e manter histórico | RN08 |
| RF12, RF13, RF14, RF15 — Consultas de agenda, período, histórico e especialidade | RN04, RN05, RN08 |


Todos os dados usados no projeto são **fictícios**.
