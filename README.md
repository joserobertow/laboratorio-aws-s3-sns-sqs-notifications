# Laboratório AWS — Notificações de Upload/Exclusão no S3 com SNS e SQS

Projeto de aprendizado prático sobre **eventos do Amazon S3**, **mensageria pub/sub** e **filas de mensagens** na AWS. O laboratório configura um bucket S3 para publicar notificações de criação e remoção de objetos em um tópico **Amazon SNS**, que distribui o mesmo evento para duas partes: uma assinatura de **e-mail** e uma fila **Amazon SQS** usada como registro dos eventos.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras e não reproduz texto protegido do material original. Nenhuma credencial, ID de conta, e-mail ou ARN real é publicado aqui.

## Objetivos

- Entender como o Amazon S3 gera notificações de eventos para uploads e exclusões.
- Criar um tópico SNS e uma assinatura de e-mail confirmada.
- Criar uma fila SQS padrão para armazenar o histórico dos eventos.
- Aplicar políticas de recurso que permitem S3 → SNS e SNS → SQS com segurança.
- Configurar a notificação de eventos no bucket para `ObjectCreated` e `ObjectRemoved`.
- Testar o fluxo ponta a ponta com upload e exclusão de um arquivo.
- Praticar o padrão **fan-out**, em que um evento é entregue a vários destinos ao mesmo tempo.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **Eventos do S3** | Notificações automáticas de criação e remoção de objetos |
| **Amazon SNS** | Tópico pub/sub que recebe o evento e distribui para os assinantes |
| **Assinatura de e-mail** | Recebimento do alerta na caixa de entrada após confirmação |
| **Amazon SQS** | Fila que guarda as mensagens até serem consultadas ou processadas |
| **Fan-out** | Uma única publicação do S3 entregue a e-mail e fila ao mesmo tempo |
| **Política de recurso** | Permissões no tópico SNS e na fila SQS para os serviços envolvidos |
| **Raw message delivery** | Entrega do JSON original do S3 na fila, sem o envelope do SNS |
| **Troubleshooting** | Diagnóstico de falhas de permissão, região, confirmação e entrega |

## Cenário

Uma empresa de mídia mantém imagens e vídeos em um bucket S3. A equipe precisa saber imediatamente quando um arquivo é enviado ou apagado e, ao mesmo tempo, manter um histórico desses eventos para auditoria e integrações futuras.

A solução usa o S3 como origem dos eventos, o SNS como distribuidor e dois assinantes: um endereço de e-mail para o alerta em tempo real e uma fila SQS para o registro consultável depois. Dessa forma, o e-mail não precisa ser o único destino e novos consumidores podem ser adicionados ao tópico sem alterar a configuração do bucket.

## Arquitetura

![Arquitetura do laboratório S3 com SNS e SQS](images/arquitetura-s3-sns-sqs.svg)

Fluxo resumido:

- O **bucket S3** recebe uploads e exclusões de objetos.
- A notificação de eventos do bucket publica uma mensagem no **tópico SNS**.
- O **SNS** entrega a mesma mensagem para a **assinatura de e-mail** e para a **fila SQS** (fan-out).
- A política do tópico autoriza apenas o bucket configurado a publicar.
- A política da fila autoriza apenas o tópico configurado a enviar mensagens.
- A fila mantém o JSON do evento para consulta, auditoria ou processamento posterior.

## Pré-requisitos

- Conta AWS ativa com permissões para S3, SNS e SQS.
- Acesso ao Console de Gerenciamento da AWS.
- Endereço de e-mail válido para confirmar a assinatura do SNS.
- Todos os recursos criados na mesma região, por exemplo `us-east-1` (Norte da Virgínia).
- Conhecimentos básicos de JSON e de políticas IAM.

> A interface do console pode mudar com o tempo. Os nomes dos campos e a localização dos serviços tendem a permanecer os mesmos.

## Passo a passo (resumo da prática)

### 1) Criar o bucket S3

1. Abrir **Amazon S3** → **Buckets** → **Criar bucket**.
2. Informar um nome único, por exemplo `eventos-s3-<seunome>-<data>`.
3. Selecionar a região do laboratório, como `us-east-1`.
4. Manter as configurações padrão e criar o bucket.
5. Abrir o bucket → **Propriedades** e copiar o **ARN** do bucket. Ele será usado na política do tópico SNS.

### 2) Criar o tópico SNS e a assinatura de e-mail

1. Abrir **Amazon SNS** → **Tópicos** → **Criar tópico**.
2. Tipo **Padrão**, nome `notificacoes-s3-<seunome>-<data>`.
3. Criar o tópico e copiar o **ARN**.
4. Em **Assinaturas** → **Criar assinatura**:
   - Protocolo: **E-mail**
   - Endpoint: seu endereço de e-mail
5. Abrir a mensagem enviada pela AWS e clicar no link de confirmação.

> Sem a confirmação, a assinatura permanece pendente e o e-mail não recebe notificações.

### 3) Criar a fila SQS

1. Abrir **Amazon SQS** → **Filas** → **Criar fila**.
2. Tipo **Padrão**, nome `fila-eventos-s3-<seunome>-<data>`.
3. Manter as configurações padrão e criar a fila.
4. Copiar o **ARN** da fila para usar nas políticas e na assinatura do SNS.

### 4) Ajustar a política do tópico SNS

O S3 precisa de permissão explícita para publicar no tópico. No tópico, abrir **Política de acesso** → **Editar** e usar uma política como esta, substituindo os placeholders:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAccountToManageTopic",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::<ACCOUNT_ID>:root" },
      "Action": "SNS:*",
      "Resource": "<TOPIC_ARN>"
    },
    {
      "Sid": "AllowS3BucketToPublish",
      "Effect": "Allow",
      "Principal": { "Service": "s3.amazonaws.com" },
      "Action": "SNS:Publish",
      "Resource": "<TOPIC_ARN>",
      "Condition": {
        "ArnLike": { "aws:SourceArn": "<BUCKET_ARN>" },
        "StringEquals": { "aws:SourceAccount": "<ACCOUNT_ID>" }
      }
    }
  ]
}
```

- `<TOPIC_ARN>`: ARN do tópico criado na etapa 2.
- `<BUCKET_ARN>`: ARN do bucket criado na etapa 1.
- `<ACCOUNT_ID>`: ID da conta AWS com 12 dígitos.

A condição `aws:SourceArn` restringe a publicação ao bucket do laboratório, e `aws:SourceAccount` impede que um bucket de outra conta use o tópico.

### 5) Ajustar a política da fila SQS

O SNS também precisa de permissão para enviar mensagens à fila. Na fila, abrir **Política de acesso** → **Editar** e usar:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAccountToManageQueue",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::<ACCOUNT_ID>:root" },
      "Action": "SQS:*",
      "Resource": "<QUEUE_ARN>"
    },
    {
      "Sid": "AllowSnsTopicToSendMessage",
      "Effect": "Allow",
      "Principal": { "Service": "sns.amazonaws.com" },
      "Action": "sqs:SendMessage",
      "Resource": "<QUEUE_ARN>",
      "Condition": {
        "ArnEquals": { "aws:SourceArn": "<TOPIC_ARN>" },
        "StringEquals": { "aws:SourceAccount": "<ACCOUNT_ID>" }
      }
    }
  ]
}
```

- `<QUEUE_ARN>`: ARN da fila criada na etapa 3.
- `<TOPIC_ARN>`: ARN do tópico SNS.

Sem essa declaração, o SNS não consegue entregar mensagens na fila.

### 6) Configurar a notificação de eventos no S3

1. Abrir o bucket → **Propriedades** → **Notificações de eventos** → **Criar notificação de evento**.
2. Nome: `NotificarPutDelete`.
3. Tipos de evento:
   - **Todos os eventos de criação de objeto** (`s3:ObjectCreated:*`)
   - **Todos os eventos de remoção de objeto** (`s3:ObjectRemoved:*`)
4. Destino: **Tópico do SNS** e selecionar o tópico criado.
5. Salvar a notificação.

### 7) Adicionar a fila como assinante do tópico

1. Voltar ao **Amazon SNS** → tópico → **Assinaturas** → **Criar assinatura**.
2. Protocolo: **Amazon SQS**.
3. Endpoint: ARN da fila criada.
4. Marcar **Habilitar conteúdo de mensagem bruta** (*raw message delivery*).
5. Criar a assinatura.

Com o raw message delivery, a fila recebe diretamente o JSON do evento do S3, sem uma camada extra de metadados do SNS. Isso facilita a leitura e o processamento posterior.

### 8) Testar upload e exclusão

1. No bucket S3, enviar um arquivo de teste, por exemplo `teste.txt`.
2. Verificar a chegada do e-mail de notificação.
3. Na fila SQS, usar **Enviar e receber mensagens** → **Sondar mensagens** e conferir o JSON do evento.
4. Excluir o arquivo no bucket.
5. Verificar novamente o e-mail e a fila, agora com um evento de remoção.

## Evidências

Os prints abaixo registram a avaliação do laboratório. E-mail, ID de conta, endereço IP e ARNs foram tarjados, e o corpo do e-mail com os dados do evento foi totalmente coberto antes da publicação. O cabeçalho do e-mail e os nomes dos recursos foram mantidos.

### Tópico SNS criado — 25 pontos

![Tópico SNS notificacoes-s3-jose-roberto](images/p1.png)

### Fila SQS criada — 25 pontos

![Fila SQS fila-eventos-s3-jose-roberto](images/p2.png)

### E-mail de notificação recebido — 50 pontos

![E-mail de notificação do Amazon SNS](images/p3.png)

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Bucket S3 | Bucket criado com notificações para criação e remoção |
| Tópico SNS | Tópico padrão com assinatura de e-mail confirmada |
| Fila SQS | Fila padrão com assinatura do tópico e raw delivery habilitado |
| Política do tópico | S3 autorizado a publicar somente a partir do bucket do laboratório |
| Política da fila | SNS autorizado a enviar somente a partir do tópico do laboratório |
| Upload | E-mail recebido e mensagem `ObjectCreated` na fila |
| Exclusão | E-mail recebido e mensagem `ObjectRemoved` na fila |
| Conteúdo da fila | JSON do evento legível, com bucket, chave e tipo do evento |

## Troubleshooting

| Sintoma | O que verificar |
|---|---|
| E-mail não chegou | Confirmação da assinatura, spam, filtros do provedor e região do tópico |
| Nenhuma mensagem na fila | Raw message delivery, política da fila, política do tópico e evento configurado no S3 |
| S3 não publica no SNS | ARN do bucket na condição, permissão `SNS:Publish` e região dos recursos |
| SNS não envia para o SQS | ARN do tópico na condição e permissão `sqs:SendMessage` |
| Evento não aparece após o teste | Confirmar que o upload ou a exclusão ocorreu no bucket correto |
| JSON “embrulhado” na fila | Habilitar raw message delivery na assinatura SQS |

## Boas práticas

- Restringir as políticas de recurso ao bucket e ao tópico do laboratório.
- Usar condições `aws:SourceArn` e `aws:SourceAccount` para evitar acesso entre contas.
- Confirmar a assinatura de e-mail antes de considerar o fluxo concluído.
- Manter todos os recursos na mesma região para simplificar o diagnóstico.
- Usar raw message delivery quando a fila for consumida por aplicações.
- Definir retenção e política de acesso adequadas na fila em cenários de produção.
- Monitorar filas e tópicos com métricas do CloudWatch.
- Nunca publicar e-mail, ID de conta, IP, ARNs ou credenciais em repositórios públicos.

## Limpeza / encerramento

1. Remover a notificação de eventos do bucket.
2. Excluir a assinatura SQS e a assinatura de e-mail do tópico.
3. Excluir a fila SQS.
4. Excluir o tópico SNS.
5. Excluir o bucket S3 e os objetos de teste.
6. Revisar recursos e alarmes do CloudWatch associados ao laboratório.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    ├── arquitetura-s3-sns-sqs.svg
    ├── p1.png
    ├── p2.png
    └── p3.png
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

Referência conceitual consultada: documentação oficial do Amazon S3, Amazon SNS e Amazon SQS (AWS), disponível em https://docs.aws.amazon.com/.

---

**Data da atividade:** 15 de outubro de 2026.
