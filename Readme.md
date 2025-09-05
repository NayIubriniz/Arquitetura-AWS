# Arquitetura de Processamento de Arquivos na AWS

Esse projeto implementa um fluxo de processamento de arquivos utlizando serviços da AWS. Ele foi projetado para lidar com uploads de usuários, processar dados de forma ascalável e armazenar resultados ou relatórios finais de maneira segura.

## 📌 Fluxo da Arquitetura

### 1. Upload de Arquivos

- O usuário realiza o upload de arquivos para um bucket S3.
- Esses arquivos podem ser dados brutos, planilhas, logs ou qualquer formato suportado.

### 2. Trigger Automática (S3 Event Trigger)

- Assim que um novo arquivo é detectado no bucket, o **Amazon S3** dispara um evento.
- Esse evento aciona uma **função Lambda** ou serviço equivalente para iniciar o processamento.

### 3. Processamento Passado

- Arquivos que exigem **processamento intensivo** são enviados para uma instância EC2 ou outro recurso de computação elástica.
- Aqui ocorre o tratamento dos dados, aplicação de regras de negócio e geração de relatórios.

### 4. Armazenamento de Resultados

- Após o processamento, os resultados podem seguir dois caminhos:
  - **Amazon S3** → Para armazenar os arquivos processados ou relatórios (backup).
  - **Bancos de Dados/Data Lake** → para guardar informações críticas, logs ou dados estruturados para consultas futuras.

### 5. Entrega Final

- O arquivo processado ou relatório é disponibilizado ao usuário, que pode baixá-lo diretamente do S3 ou consultá-lo via API.

## 🔄 Tratamento de Falhas

Caso o **processamento pesado (EC2)** falhe ou não gere o resultado esperado:

- O fluxo retorna ao bucket S3.
- O trigger (S3 Event) é reexecutado, reiniciando o processo de forma automática.
- Logs de erro são armazenados para análise.

## 🛠️ Serviços Utilizados

- **Amazon S3** → Armazenamento de arquivos (input/output).
- **AWS Lambda** → Função de disparo e orquestração inicial.
- **Amazon EC2** → Processamento pesado e escalável.
- **Banco de Dados/Logs (Amazon RDS, Dynamo ou CloudWatch)** → Armazenamento crítico e rastreabilidade.

## 🚀 Benefícios da Arquitetura

- Escalabilidade automática.
- Armazenamento seguro e durável.
- Processamento flexível (serverless + instâncias dedicadas).
- Recuperação automática em caso de falha.
- Estrutura modular, fácil de manter e expandir.
