# SaúdeDigital — Contexto e Requisitos

**Modelagem de Banco de Dados**
Documento 01 de 07

---

## 1. Contexto

A SaúdeDigital é uma rede de clínicas que atende pacientes por meio de médicos de diferentes especialidades. Hoje, o controle de pacientes, médicos, consultas e prontuários é feito em planilhas e registros em papel.

## 2. Problema atual

O modelo atual gera:

- informações duplicadas;
- dificuldade para localizar prontuários;
- risco de perda de dados;
- pouco controle sobre as consultas;
- cadastros inconsistentes;
- dificuldade para gerar relatórios;
- falta de vínculo confiável entre pacientes, médicos e consultas;
- dificuldade para acompanhar o histórico médico do paciente.

## 3. Objetivos

### Objetivo geral

Projetar um banco de dados relacional, em Oracle, que centralize e relacione as principais informações da clínica.

### Objetivos específicos

- Modelar o sistema nos níveis conceitual, lógico e físico.
- Normalizar o modelo até a 3ª Forma Normal (3FN).
- Garantir a integridade dos dados com chaves e restrições.
- Implementar o banco por meio de script SQL, com carga de dados fictícios e consultas de teste.
- Documentar o projeto para que outra pessoa o entenda sem precisar consultar o autor.

## 4. Justificativa

Centralizar os dados reduz duplicidade e erros, permite consultas rápidas (agenda, histórico, relatórios por período) e preserva o histórico de atendimento. A modelagem também deixa uma base pronta para crescer.

## 5. Escopo

| | Itens |
|---|---|
| **Dentro do escopo** | Pacientes, médicos, especialidades, consultas e prontuários |

## 6. Requisitos funcionais

O banco de dados deve permitir:

| Código | Requisito |
|---|---|
| RF01 | Cadastrar pacientes |
| RF02 | Cadastrar médicos |
| RF03 | Cadastrar especialidades |
| RF04 | Relacionar médicos às suas especialidades |
| RF05 | Registrar consultas |
| RF06 | Vincular cada consulta a um paciente |
| RF07 | Vincular cada consulta a um médico |
| RF08 | Registrar data e horário da consulta |
| RF09 | Controlar o status da consulta |
| RF10 | Registrar o prontuário do atendimento |
| RF11 | Manter o histórico de atendimento do paciente |
| RF12 | Consultar as consultas realizadas em um período |
| RF13 | Consultar o histórico de um paciente |
| RF14 | Consultar os médicos de uma especialidade |
| RF15 | Consultar a agenda de um médico |
