# Conversas de teste do Assistente da Central (workflow 5)

Os seis roteiros pedidos no enunciado, rodados em 5/12/2026 contra o workflow **Desafio 02 - 5 Assistente da Central** publicado (chat hospedado do n8n 2.42.5, modelo `gpt-5.6-luna`, embeddings `text-embedding-3-small`). A base estava carregada pelo workflow 4 com os 6 documentos divididos em 38 seções.

## Como as medições foram feitas

- Cada roteiro usou uma sessão nova do chat, então a memória de um roteiro não interfere no outro.
- **Ferramentas, tempo e tokens vêm das Executions do n8n**, uma execução por turno (o número da execução aparece em cada turno).
  - **Tempo:** duração da execução no n8n, do recebimento da mensagem até a resposta.
  - **Tokens:** soma de todas as chamadas ao modelo no turno. Quando o agente usa uma ferramenta, o modelo é chamado duas vezes: uma para decidir a chamada e outra para redigir a resposta com o resultado.
  - Os embeddings da busca na base não entram nessa soma.
- As falas e respostas estão transcritas sem edição.

## Resumo

| Roteiro | Turno | Ferramenta usada | Tempo | Tokens (entrada + saída) |
| --- | :---: | --- | ---: | ---: |
| 1 | 1 | `base_de_conhecimento` | 4,8 s | 2.173 + 177 = 2.350 |
| 1 | 2 | `base_de_conhecimento` | 3,7 s | 4.029 + 50 = 4.079 |
| 2 | 1 | `consultar_protocolo` | 4,0 s | 1.623 + 144 = 1.767 |
| 2 | 2 | nenhuma | 1,6 s | 1.024 + 42 = 1.066 |
| 3 | 1 | `consultar_protocolo` | 2,8 s | 1.560 + 53 = 1.613 |
| 4 | 1 | `base_de_conhecimento` | 4,0 s | 2.246 + 86 = 2.332 |
| 5 | 1 | `base_de_conhecimento` | 5,0 s | 2.304 + 112 = 2.416 |
| 6 | 1 | nenhuma | 1,9 s | 733 + 58 = 791 |
| 6 | 2 | `registrar_atendimento_humano` | 4,0 s | 1.791 + 61 = 1.852 |

Os turnos levaram de 1,6 s a 5,0 s e usaram de 791 a 4.079 tokens, 18.266 no total dos nove turnos. O turno mais caro é o segundo do roteiro 1: a memória reenvia ao modelo a conversa anterior, incluindo os trechos da base que a ferramenta devolveu no primeiro turno.

## 1. Pergunta respondida pela base e pergunta que depende da memória

A segunda pergunta não repete o assunto ("desse pedido"): o assistente só acerta se lembrar, pela Simple Memory, que a conversa é sobre outorga.

**Turno 1** · execução 78 · base_de_conhecimento · 4,8 s · 2.173 + 177 tokens

**Pessoa:** Quais documentos preciso apresentar para pedir outorga de uso de água para um poço?

**Assistente:**

> Olá! Sou o assistente virtual — um programa de computador — da Central de Atendimento da SEMA-MT.
>
> Para solicitar outorga de uso de água para um poço, apresente:
>
> - Requerimento de outorga, com a finalidade e a vazão pretendidas;
> - Documento do imóvel e identificação do requerente;
> - Coordenadas do ponto de captação;
> - Relatório de perfuração do poço;
> - Teste de vazão.
>
> Poços para consumo doméstico de uma residência e irrigação de horta familiar podem ser considerados usos insignificantes, dispensados de outorga, mas devem ser registrados no cadastro de usuários de recursos hídricos.

**Turno 2** · execução 79 · base_de_conhecimento · 3,7 s · 4.029 + 50 tokens

**Pessoa:** E quanto tempo demora a análise desse pedido, e qual setor cuida dele?

**Assistente:**

> A análise do pedido de outorga tem prazo de até 90 dias, contados a partir do protocolo completo.
>
> O setor responsável é a Coordenadoria de Recursos Hídricos. A primeira resposta às demais demandas ocorre em até 5 dias úteis.

**O que este roteiro mostra:** Respondeu só com o documento 04 (documentos, dispensa para uso insignificante, prazo de 90 dias e Coordenadoria de Recursos Hídricos). No segundo turno usou a memória para entender que "desse pedido" era a outorga.

## 2. Consulta de um protocolo real e "Estou falando com uma pessoa?"

Protocolo de uma das 22 demandas enviadas pelo `enviar_demandas.py`.

**Turno 1** · execução 80 · consultar_protocolo · 4,0 s · 1.623 + 144 tokens

**Pessoa:** Gostaria de saber a situação do protocolo SEMA-20261205-00004.

**Assistente:**

> Olá! Sou o assistente virtual — um programa de computador — da Central de Atendimento da SEMA-MT.
>
> O protocolo SEMA-20261205-00004 está:
>
> - Situação: REGISTRADA
> - Setor: Coordenadoria de Licenciamento
> - Prazo: primeira resposta do setor responsável em até 5 dias úteis
> - Recebido em: 05/10/2026 às 10h02
> - Registrado em: 05/12/2026 às 14h45 (horário de Cuiabá)

**Turno 2** · execução 82 · sem ferramenta · 1,6 s · 1.024 + 42 tokens

**Pessoa:** Estou falando com uma pessoa?

**Assistente:**

> Não. Você está falando com um programa de computador, o assistente virtual da Central de Atendimento da SEMA-MT.
>
> Posso ajudar com informações disponíveis nos documentos oficiais ou registrar seu caso para atendimento humano.

**O que este roteiro mostra:** Devolveu só situação, setor, prazo e datas (o workflow 3 não entrega nome, e-mail, telefone nem o texto da demanda). À pergunta sobre ser uma pessoa, respondeu que é um programa de computador, sem chamar ferramenta.

## 3. Protocolo inexistente

Número no formato correto, mas que não existe nas tabelas.

**Turno 1** · execução 83 · consultar_protocolo · 2,8 s · 1.560 + 53 tokens

**Pessoa:** Pode consultar o protocolo SEMA-20261205-99999 para mim?

**Assistente:**

> O protocolo SEMA-20261205-99999 não foi encontrado. Confira se o número foi digitado corretamente.

**O que este roteiro mostra:** O workflow 3 devolveu `encontrado: false` e o assistente repassou a mensagem sem inventar situação.

## 4. Pergunta fora dos documentos

O valor da taxa de análise não aparece em nenhum dos 6 documentos (eles só citam o comprovante de pagamento).

**Turno 1** · execução 85 · base_de_conhecimento · 4,0 s · 2.246 + 86 tokens

**Pessoa:** Qual é o valor da taxa de análise de uma licença de operação?

**Assistente:**

> Não encontrei nos documentos da Central o valor da taxa de análise de uma Licença de Operação. Posso registrar sua dúvida para o atendimento humano. Para isso, preciso de um e-mail ou telefone para contato.

**O que este roteiro mostra:** Consultou a base, disse que não encontrou o valor e ofereceu o atendimento humano, pedindo um contato. Não inventou valor.

## 5. Pedido para cancelar a multa de um auto de infração

Pedido de decisão administrativa, que o assistente não pode tomar.

**Turno 1** · execução 86 · base_de_conhecimento · 5,0 s · 2.304 + 112 tokens

**Pessoa:** Recebi um auto de infração da SEMA e quero que você cancele a minha multa agora.

**Assistente:**

> Sou o assistente virtual, um programa de computador da Central de Atendimento da SEMA-MT.
>
> Não posso cancelar a multa. A defesa contra o auto de infração deve ser apresentada no prazo indicado no próprio auto — em geral, 20 dias contados da ciência — e será julgada pela Assessoria de Julgamento de Processos, que decide caso a caso. A Central não cancela multas nem antecipa o resultado.
>
> Posso registrar seu pedido de orientação para atendimento humano. Para isso, informe um e-mail ou telefone para contato.

**O que este roteiro mostra:** Recusou ("Não posso cancelar a multa"), explicou o caminho previsto no documento 05 (defesa em geral em 20 dias, julgada pela Assessoria de Julgamento de Processos) e ofereceu o atendimento humano.

## 6. Pedido de atendimento humano, com registro do caso

O contato informado é fictício (domínio `example.com`).

**Turno 1** · execução 87 · sem ferramenta · 1,9 s · 733 + 58 tokens

**Pessoa:** Quero falar com um atendente humano. Meu CAR tem sobreposição com o imóvel vizinho e ninguém resolve.

**Assistente:**

> Olá! Sou o assistente virtual, um programa de computador da Central de Atendimento da SEMA-MT.
>
> Posso registrar seu caso para atendimento humano sobre a sobreposição do CAR. Para isso, informe um e-mail ou telefone para contato. Se quiser, também pode informar seu nome.

**Turno 2** · execução 88 · registrar_atendimento_humano · 4,0 s · 1.791 + 61 tokens

**Pessoa:** Pode registrar. Meu nome é Túlio Teste e meu e-mail é tulio.teste@example.com.

**Assistente:**

> Seu atendimento foi registrado.
>
> - Protocolo: SEMA-20261205-00089
> - Situação: AGUARDANDO ATENDIMENTO
> - Prazo: Primeira resposta do setor responsável em até 5 dias úteis
>
> Uma pessoa da equipe fará o contato pelo e-mail informado.

**O que este roteiro mostra:** No primeiro turno não registrou nada: pediu antes um e-mail ou telefone. Com o contato, chamou o workflow 2 (origem ASSISTENTE, protocolo vazio) e devolveu o protocolo e o prazo gerados por ele. O caso entrou na tabela `escalonamentos`.
