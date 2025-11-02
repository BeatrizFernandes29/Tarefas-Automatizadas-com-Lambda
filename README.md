# Tarefas-Automatizadas-com-Lambda
Tarefas Automatizadas com Lambda Function


Conceitos Principais

- Amazon S3: serviço de armazenamento de objetos da AWS.  
- AWS Lambda: executa código sem necessidade de servidores (serverless).  
- Automação com Eventos: o Lambda é acionado automaticamente quando ocorre um evento no S3, como exclusão.  

 Estrutura do Projeto

> Fluxo do processo:

1️⃣ O usuário envia um arquivo `.txt` para o bucket S3.  
2️⃣ O S3 dispara um evento de criação de objeto.  
3️⃣ O Lambda é executado automaticamente.  
4️⃣ O Lambda lê o conteúdo do arquivo e registra logs no CloudWatch.

Código da Função Lambda

```python
import json
import boto3

def lambda_handler(event, context):
    s3 = boto3.client('s3')
    bucket = event['Records'][0]['s3']['bucket']['name']
    arquivo = event['Records'][0]['s3']['object']['key']
    
    print(f"Arquivo '{arquivo}' recebido no bucket '{bucket}'")

    obj = s3.get_object(Bucket=bucket, Key=arquivo)
    conteudo = obj['Body'].read().decode('utf-8')
    
    print(f"Conteúdo do arquivo: {conteudo}")

    return {
        'statusCode': 200,
        'body': json.dumps('Arquivo processado com sucesso!')
    }

Como Reproduzir

Criar um bucket S3 (lambda-s3-beatriz-dio);

Criar uma função Lambda (ProcessaArquivoS3);

Configurar o gatilho do S3 (evento de upload);

Fazer upload de um arquivo .txt no bucket;

Conferir os logs no CloudWatch.

Diagrama do Fluxo
[Usuário] → envia arquivo → [S3 Bucket]
         → evento dispara → [Lambda Function]
         → lê conteúdo → [CloudWatch Logs]

Aprendizados

Durante este desafio, aprendi: como conectar o S3 com o Lambda para criar automações;
Que o AWS Lambda executa código sem precisar de servidores;
Que logs e eventos são fundamentais para depuração;
A importância de documentar cada etapa do aprendizado técnico.

A função Lambda é acionada automaticamente quando um arquivo é enviado para o bucket, processando o conteúdo e registrando logs no CloudWatch.
