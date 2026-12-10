# ⚙️ Workflows Automatizados com AWS Step Functions

Repositório criado para o desafio da **DIO**, reunindo anotações, conceitos e insights adquiridos durante a prática com **AWS Step Functions**. A ideia é que este material sirva de apoio para estudos e para futuras implementações.

---

## 📌 Sumário

1. [O que é o AWS Step Functions](#-o-que-é-o-aws-step-functions)
2. [Conceitos principais](#-conceitos-principais)
3. [Tipos de estados](#-tipos-de-estados)
4. [Standard x Express](#-standard-x-express)
5. [Integrações com outros serviços](#-integrações-com-outros-serviços)
6. [Tratamento de erros](#-tratamento-de-erros-retry-e-catch)
7. [Laboratório prático: processamento de pedidos](#-laboratório-prático-processamento-de-pedidos)
8. [Custos](#-custos)
9. [Insights e aprendizados](#-insights-e-aprendizados)
10. [Referências](#-referências)

---

## 🧠 O que é o AWS Step Functions

O **AWS Step Functions** é um serviço *serverless* de **orquestração de workflows**. Com ele, é possível coordenar vários serviços da AWS (Lambda, DynamoDB, SNS, SQS, ECS, entre outros) em um fluxo visual, com etapas, decisões, paralelismo e tratamento de erros.

Em vez de escrever toda a lógica de controle dentro do código ("chama A, se der certo chama B, se falhar tenta de novo..."), essa lógica fica descrita na **máquina de estados**, e o código de cada etapa fica simples e focado em uma única tarefa.

**Quando usar:**
- Processos com várias etapas em sequência (ex.: pedido → pagamento → envio)
- Fluxos que precisam de decisões condicionais
- Tarefas que podem rodar em paralelo
- Processos longos ou que esperam aprovação humana
- Pipelines de dados e ETL
- Orquestração de microsserviços

---

## 📚 Conceitos principais

| Conceito | Descrição |
|---|---|
| **State Machine** | O workflow em si: um conjunto de estados conectados. |
| **State (Estado)** | Cada etapa do fluxo (executar uma tarefa, decidir, esperar, etc.). |
| **Execution** | Uma execução da máquina de estados, com uma entrada (input) em JSON. |
| **ASL (Amazon States Language)** | Linguagem em JSON usada para definir a máquina de estados. |
| **Workflow Studio** | Editor visual (arrastar e soltar) no console da AWS. |
| **Input / Output** | Cada estado recebe um JSON de entrada e produz um JSON de saída, repassado ao próximo. |
| **IAM Role** | Permissão que a máquina de estados usa para chamar os outros serviços. |

### Controle do fluxo de dados

| Campo | Para que serve |
|---|---|
| `InputPath` | Seleciona qual parte da entrada o estado vai receber. |
| `Parameters` | Monta o payload enviado para a tarefa. |
| `ResultSelector` | Filtra o resultado retornado pela tarefa. |
| `ResultPath` | Define onde o resultado é inserido no JSON original. |
| `OutputPath` | Seleciona qual parte vai para o próximo estado. |

---

## 🧩 Tipos de estados

| Estado | Função |
|---|---|
| **Task** | Executa um trabalho (Lambda, chamada de API de um serviço AWS, etc.). |
| **Choice** | Toma decisões (if/else) com base nos dados da execução. |
| **Parallel** | Executa ramificações ao mesmo tempo. |
| **Map** | Itera sobre uma lista, processando cada item (pode ser em paralelo). |
| **Wait** | Aguarda um tempo ou até uma data/hora específica. |
| **Pass** | Repassa ou transforma dados sem executar trabalho; útil para testes. |
| **Succeed** | Encerra a execução com sucesso. |
| **Fail** | Encerra a execução com falha, informando erro e causa. |

---

## ⚖️ Standard x Express

| Característica | Standard | Express |
|---|---|---|
| Duração máxima | Até 1 ano | Até 5 minutos |
| Garantia de execução | *Exactly-once* | *At-least-once* (assíncrono) / *at-most-once* (síncrono) |
| Cobrança | Por transição de estado | Por número de execuções e duração/memória |
| Histórico | Visível no console por até 90 dias | Enviado para o CloudWatch Logs |
| Ideal para | Processos longos, auditáveis, com aprovação humana | Alto volume de eventos curtos (IoT, streaming, APIs) |

> 💡 **Regra prática:** processo de negócio longo e que precisa de rastreabilidade → **Standard**. Muitos eventos rápidos por segundo → **Express**.

---

## 🔗 Integrações com outros serviços

O Step Functions consegue chamar mais de 200 serviços da AWS diretamente, muitas vezes **sem precisar de uma Lambda intermediária**.

Padrões de integração:

| Padrão | Sufixo | Comportamento |
|---|---|---|
| **Request/Response** | *(padrão)* | Chama o serviço e segue em frente assim que recebe a resposta HTTP. |
| **Run a Job** | `.sync` | Espera o trabalho terminar (ex.: task do ECS, job do Glue). |
| **Wait for Callback** | `.waitForTaskToken` | Pausa até receber um token de volta (ex.: aprovação humana). |

Integrações mais usadas:
- **AWS Lambda**: executar código personalizado
- **Amazon DynamoDB**: gravar e ler itens (`putItem`, `getItem`)
- **Amazon SNS**: enviar notificações
- **Amazon SQS**: enviar mensagens para filas
- **Amazon ECS / Fargate**: rodar containers
- **AWS Glue**: jobs de ETL

---

## 🛡️ Tratamento de erros (Retry e Catch)

Um dos maiores ganhos do Step Functions é tratar falhas de forma **declarativa**, sem `try/catch` espalhado pelo código.

**Retry**: tenta novamente automaticamente, com *backoff* exponencial.

```json
"Retry": [
  {
    "ErrorEquals": ["States.TaskFailed", "Lambda.ServiceException"],
    "IntervalSeconds": 2,
    "MaxAttempts": 3,
    "BackoffRate": 2.0
  }
]
```

**Catch**: se as tentativas falharem, desvia para um estado de tratamento.

```json
"Catch": [
  {
    "ErrorEquals": ["States.ALL"],
    "ResultPath": "$.erro",
    "Next": "NotificarFalha"
  }
]
```

Erros comuns: `States.ALL` (qualquer erro), `States.TaskFailed`, `States.Timeout`, `States.Permissions`.

---

## 🧪 Laboratório prático: processamento de pedidos

Para praticar, montei um workflow de **processamento de pedidos de e-commerce**. A definição completa está em [`state-machine/processar-pedido.asl.json`](state-machine/processar-pedido.asl.json).

### Fluxo

```mermaid
flowchart TD
    A([Início]) --> B[ValidarPedido<br/>Lambda]
    B --> C{PedidoValido?}
    C -- Não --> F[NotificarFalha<br/>SNS]
    C -- Sim --> D[["ProcessarPedido (Parallel)"]]
    D --> D1[ProcessarPagamento<br/>Lambda]
    D --> D2[ReservarEstoque<br/>Lambda]
    D1 --> E[SalvarPedido<br/>DynamoDB]
    D2 --> E
    E --> G[NotificarCliente<br/>SNS]
    G --> H([Sucesso])
    F --> I([Falha])
    B -. erro .-> F
    D -. erro .-> F
    E -. erro .-> F
```

### O que cada etapa faz

1. **ValidarPedido** (Task/Lambda): confere se o pedido tem itens, cliente e valor válidos.
2. **PedidoValido?** (Choice): se o pedido for inválido, desvia para a falha.
3. **ProcessarPedido** (Parallel): cobra o pagamento e reserva o estoque **ao mesmo tempo**.
4. **SalvarPedido** (Task/DynamoDB): grava o pedido na tabela `Pedidos` usando a integração direta, sem Lambda.
5. **NotificarCliente** (Task/SNS): publica uma mensagem de confirmação.
6. **NotificarFalha** + **Fail**: qualquer erro é capturado pelo `Catch` e notificado.

### Entrada de exemplo

```json
{
  "pedidoId": "PED-1001",
  "clienteId": "CLI-42",
  "email": "cliente@exemplo.com",
  "valorTotal": 259.90,
  "itens": [
    { "produtoId": "PROD-1", "quantidade": 2 },
    { "produtoId": "PROD-7", "quantidade": 1 }
  ]
}
```

### Passo a passo para reproduzir

1. Criar as funções Lambda `ValidarPedido`, `ProcessarPagamento` e `ReservarEstoque`.
2. Criar a tabela DynamoDB `Pedidos` com a chave de partição `pedidoId` (String).
3. Criar um tópico SNS `notificacoes-pedidos`.
4. No console do **Step Functions**, clicar em **Create state machine** e escolher o tipo **Standard**.
5. Colar a definição do arquivo `.asl.json`, trocando os ARNs pelos da sua conta.
6. Deixar a AWS criar a **IAM Role** com permissão para Lambda, DynamoDB e SNS.
7. Clicar em **Start execution**, colar a entrada de exemplo e acompanhar o **Graph view**.

### Capturas de tela

> As imagens ficam na pasta [`/images`](images/).

| Etapa | Imagem |
|---|---|
| Workflow no Workflow Studio | `images/01-workflow-studio.png` |
| Execução com sucesso | `images/02-execucao-sucesso.png` |
| Execução com falha tratada | `images/03-execucao-falha.png` |

---

## 💰 Custos

- **Standard**: cobrado por **transição de estado**. O *free tier* inclui 4.000 transições por mês.
- **Express**: cobrado pelo **número de execuções** e pela **duração × memória**.
- Os serviços chamados (Lambda, DynamoDB, SNS) são cobrados à parte.

> 💡 Usar integrações diretas (ex.: DynamoDB `putItem`) em vez de uma Lambda só para gravar dados economiza dinheiro e reduz latência.

Confira sempre os valores atuais na [página de preços oficial](https://aws.amazon.com/step-functions/pricing/).

---

## 💡 Insights e aprendizados

- **Separar orquestração de lógica de negócio** deixa cada Lambda pequena, simples e fácil de testar.
- O **Graph view** de cada execução é excelente para depurar: mostra exatamente em qual estado o fluxo falhou e com qual entrada.
- **Retry com backoff** resolve a maioria das falhas temporárias sem nenhuma linha de código.
- O estado **Parallel** reduz o tempo total quando as etapas não dependem uma da outra.
- **`ResultPath`** é essencial para não perder os dados originais ao adicionar o resultado de uma tarefa.
- Integrações diretas com serviços AWS evitam "Lambdas de passagem", que só aumentam custo e complexidade.
- `.waitForTaskToken` abre espaço para fluxos com **aprovação humana** (ex.: um gerente aprova por e-mail).
- Escolher entre **Standard** e **Express** logo no começo é importante, porque o tipo não pode ser alterado depois.

### Possíveis melhorias

- [ ] Adicionar um estado **Map** para processar cada item do pedido individualmente
- [ ] Incluir uma etapa de **aprovação manual** com `.waitForTaskToken` para pedidos acima de um valor
- [ ] Usar uma **fila SQS** como gatilho via EventBridge Pipes
- [ ] Versionar a infraestrutura com **AWS SAM** ou **CDK**

---

## 📖 Referências

- [Documentação oficial do AWS Step Functions](https://docs.aws.amazon.com/step-functions/)
- [Amazon States Language](https://states-language.net/spec.html)
- [Preços do Step Functions](https://aws.amazon.com/step-functions/pricing/)
- [GitHub Markdown](https://docs.github.com/pt/get-started/writing-on-github)

---

Feito como parte do bootcamp da **DIO** 🚀
