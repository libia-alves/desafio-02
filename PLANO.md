# Plano da dupla — Desafio 02, Central de Demandas Ambientais

Documento de trabalho (não é entregável). Define o que cada pessoa constrói e os
**contratos** que ligam as partes: se os dois lados respeitarem as tabelas e as
entradas do sub-workflow abaixo, cada um pode trabalhar sem esperar o outro.

## Estrutura da pasta

| Caminho | Conteúdo |
| ------- | -------- |
| `gerar_dados.py`, `enviar_demandas.py` | Scripts do professor, sem alteração |
| `dados/` | `demandas.json`, `gabarito.csv` (gerados) e `resultado_envio.json` (saída do envio) |
| `documentos/` | Os seis documentos da base, montados no n8n em `~/.n8n-files/desafio02/documentos` |
| `relatorios/` | Montado em `~/.n8n-files/desafio02/relatorios`; o workflow 6 grava aqui |
| `workflows/` | Os sete JSON exportados, sem credenciais |
| `evidencias/` | Capturas pedidas no enunciado |
| `compose.yaml` | n8n 2.42.5 em http://localhost:5678, fuso America/Cuiaba |

## Divisão

| Pessoa | Workflows | Etapas | Peso aproximado na nota |
| ------ | --------- | ------ | ----------------------- |
| **A** | 1 Recepção, 2 Escalonamento, 7 Falhas | 1, 2, 3, 4, 7 | ponta a ponta, triagem, resposta e revisão |
| **B** | 3 Consulta de protocolo, 4 Ingestão, 5 Assistente, 6 Relatório | 5, 6 | assistente, relatório |
| Juntos | `LEIA-ME.md` (5 perguntas), exportação, evidências | — | documentação e governança |

Ordem que evita bloqueio: A cria as três Data tables e o workflow 2 primeiro
(dia 1, manhã). B começa pela ingestão (4), que não depende de nada, e liga o
assistente ao workflow 2 quando ele estiver publicado.

## Contrato 1 — Data tables

Nomes exatos: `demandas`, `escalonamentos`, `falhas`. Colunas em ordem; tipo entre parênteses.

**demandas** (escrita pelo workflow 1; lida pelos 3 e 6)

protocolo (string) · id_externo (string) · canal (string) · nome (string) ·
email (string) · telefone (string) · assunto (string) · municipio (string) ·
processo_citado (string) · categoria (string) · prioridade (string) · setor (string) ·
prazo (string) · resumo (string) · confianca (number) · situacao (string) ·
resposta (string) · revisao (string: APROVADA ou RETIDA) · resposta_retida (string) ·
escalonado (boolean) · motivo_escalonamento (string) · regra_escalonamento (string: REGRA ou MODELO) ·
tokens_entrada (number) · tokens_saida (number) · recebido_em (string) · registrado_em (string)

**escalonamentos** (escrita só pelo workflow 2; lida pelos 3 e 6)

protocolo (string) · origem (string: RECEPCAO ou ASSISTENTE) · prioridade (string) ·
motivo (string) · resumo (string) · contato (string) · sessao (string) ·
situacao (string: AGUARDANDO ATENDIMENTO) · prazo (string) · registrado_em (string)

**falhas** (escrita só pelo workflow 7; lida pelo 6)

workflow (string) · no (string) · mensagem (string) · execucao (string) · horario (string)

## Contrato 2 — Workflow 2, Escalonamento (sub-workflow)

Entradas do *When Executed by Another Workflow*, todas string:
`protocolo` (vazio quando vem do assistente), `origem`, `prioridade`, `motivo`, `resumo`, `contato`, `sessao`.

Saída: `{ protocolo, situacao, prazo }`. Prazo: URGENTE → "contato da equipe de plantão em até 2 horas";
demais → "primeira resposta do setor em até 5 dias úteis". Sem protocolo na entrada, gera
`SEMA-AAAAMMDD-NNNNN` (mesma regra do workflow 1).

## Contrato 3 — Resposta do webhook (exigido pelo `enviar_demandas.py`)

HTTP 201 `{ protocolo, situacao, resposta, categoria, prioridade, escalonado }` ·
HTTP 422 quando falta `id_externo` ou o texto é curto demais ·
duplicado: `situacao = "DUPLICADA"` com o protocolo original.

## Categorias, setores e prazos (de `documentos/01-central-de-atendimento.md`)

| Categoria | Setor | Prazo |
| --------- | ----- | ----- |
| LICENCIAMENTO | Coordenadoria de Licenciamento | 5 dias úteis |
| CAR | Coordenadoria do Cadastro Ambiental Rural | 5 dias úteis |
| OUTORGA | Coordenadoria de Recursos Hídricos | 5 dias úteis |
| DENUNCIA | Coordenadoria de Fiscalização | 5 dias úteis; URGENTE: plantão em até 2 horas |
| AUTO_DE_INFRACAO | Assessoria de Julgamento de Processos | 5 dias úteis |
| INFORMACAO | Ouvidoria Setorial | 5 dias úteis; pedido pela LAI: 20 dias (+10) |
| FORA_DE_COMPETENCIA | (indica o órgão competente) | — |
