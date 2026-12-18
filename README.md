# Lab 25 - Lab 188 - Gerenciar Recursos com Marcação (Tagging)

Documentação do laboratório prático **Managing Resources with Tagging**, realizado durante o programa **AWS re/Start** em parceria com a **Escola da Nuvem**.

## 1. Problema / Contexto

Em ambientes AWS com múltiplas instâncias EC2 distribuídas entre projetos e estágios diferentes, gerenciar recursos manualmente pelo console se torna lento e propenso a erros. No cenário do laboratório, a VPC **`Lab VPC`** conta com uma instância `CommandHost` (com a AWS CLI pré-configurada) e instâncias privadas identificadas pelas tags **`Project`** (`ERPSystem` ou `Experiment1`), **`Version`** (`1.0`) e **`Environment`** (`development`, `staging` ou `production`).

O desafio foi consultar e atualizar tags em lote via **AWS CLI**, automatizar o desligamento e a inicialização de ambientes de desenvolvimento com o **AWS SDK para PHP** (`stopinator.php`) e aplicar uma política de conformidade **`tag-or-terminate`** (`terminate-instances.php`) para encerrar instâncias sem a tag `Environment`.

## 2. Objetivo

- Aplicar e atualizar tags em recursos existentes da AWS em lote.
- Localizar instâncias EC2 usando filtros (`--filter`) e consultas JMESPath (`--query`) na AWS CLI.
- Utilizar o AWS SDK para PHP para parar, iniciar e encerrar instâncias automaticamente com base em tags.

## 3. Solução

A execução foi dividida em três etapas principais a partir da instância `CommandHost` (via SSH/PuTTY):

- **Inspeção e atualização de tags (`AWS CLI` + `Bash`):** Uso de `aws ec2 describe-instances` com `--filter` e `--query` (JMESPath) para projetar apenas `ID`, `AZ`, `Project`, `Environment` e `Version`. Em seguida, execução do script `change-resource-tags.sh` para incrementar a tag `Version` de `1.0` para `1.1` apenas nas instâncias `Project=ERPSystem` e `Environment=development`.
- **Parar e iniciar por tag (`stopinator.php`):** Ajuste com `try/catch` (backup `.bak`) para ignorar regiões bloqueadas pela política do laboratório e execução do script com `-t"Project=ERPSystem;Environment=development"` e `-s` para desligar e reiniciar apenas as duas instâncias de desenvolvimento.
- **Política `tag-or-terminate` (`terminate-instances.php`):** Remoção manual da tag `Environment` de duas instâncias na sub-rede privada e execução do script com `-region us-west-2 -subnetid subnet-00f460b509faf87a5` para auditar as 7 instâncias e encerrar automaticamente as que estavam fora de conformidade.

## 4. Ferramentas

- **AWS CLI (`--filter`, `--query` JMESPath e `--output text`):** Consulta estruturada e atualização em lote (`create-tags`).
- **Bash Shell (`change-resource-tags.sh`):** Automação para capturar IDs de instância e sobrescrever tags.
- **AWS SDK para PHP (`stopinator.php` e `terminate-instances.php`):** Scripts automatizados para `start`/`stop` e encerramento (`terminateInstances`) por conformidade de tags.
- **Amazon EC2 e Amazon VPC (`Lab VPC`):** Infraestrutura com `CommandHost` e instâncias privadas na região `us-west-2`.

## 5. Resultado

Todas as operações baseadas em tags foram validadas com sucesso:
- A consulta JMESPath retornou o inventário formatado das instâncias `ERPSystem` com `Project`, `Environment`, `AZ`, `Version` e `ID`.
- O script `change-resource-tags.sh` atualizou apenas as instâncias de desenvolvimento (`i-08752d3495a40ed86` e `i-0099332df3ef2fd45`) para `Version: 1.1`, preservando `production` e `staging` em `Version: 1.0`.
- O `stopinator.php` identificou e reiniciou corretamente as duas instâncias de `development` em `us-west-2`.
- O `terminate-instances.php` verificou as 7 instâncias da sub-rede `subnet-00f460b509faf87a5` e encerrou as instâncias sem a tag `Environment`.

### Evidências

#### Consulta na AWS CLI com --filter e --query (JMESPath) exibindo as tags das instâncias ERPSystem
![Consulta JMESPath na AWS CLI](images/01_aws_cli_jmespath_tags.png)

#### Verificação após change-resource-tags.sh: instâncias development em Version 1.1 e demais em 1.0
![Atualização em lote da tag Version](images/02_update_version_tag_batch.png)

#### Execução do script stopinator.php identificando e iniciando as duas instâncias de desenvolvimento em us-west-2
![Script stopinator.php em us-west-2](images/03_stopinator_stop_start.png)

#### Execução do script terminate-instances.php aplicando a política tag-or-terminate na sub-rede privada
![Script terminate-instances.php encerrando instâncias não conformes](images/04_terminate_untagged_instances.png)

## 6. Aprendizados

- **Tratamento de regiões bloqueadas no `stopinator.php`:** Como o script percorre todas as regiões AWS, contas de laboratório com restrições regionais interrompem a execução ao consultar regiões não autorizadas. Envolver a chamada `describeInstances` em um bloco `try/catch` (preservando um backup `stopinator.php.bak`) permitiu pular as regiões bloqueadas e concluir a ação em `us-west-2`.
- **Aviso `PHP Notice: Array to string conversion`:** O script original do laboratório exibe esse notice ao imprimir a região via `echo`, mas a execução não é interrompida e as instâncias corretas são identificadas e processadas normalmente.
- **Saída extensa no PuTTY:** Como o PuTTY não possui `Ctrl + F` nativo, usar `Copy All to Clipboard` e colar em um editor (ou adicionar `--output table` no comando `describe-instances`) facilita muito localizar IDs e conferir tags.
- **Combinação de `--output text` com scripts:** Retornar apenas os `InstanceId` em texto puro simplifica o encadeamento entre `describe-instances` e `create-tags` em automações Bash.

## 7. Conteúdos Interativos

Acesse a [página do laboratório](https://brunogacarvalho.github.io/lab-188-gerenciar-recursos-com-marcacao/) para revisar os principais conceitos por meio de 8 flashcards interativos.

## 8. Créditos

Laboratório realizado durante a formação em Computação em Nuvem (AWS re/Start) da **Escola da Nuvem**.

- Professor: [Raphael Ohlsen](https://br.linkedin.com/in/raphael-ohlsen)
- Instituição: [Escola da Nuvem](https://escoladanuvem.org/) | [LinkedIn da Escola da Nuvem](https://www.linkedin.com/school/escola-da-nuvem/)

Laboratório realizado como parte da formação em Computação em Nuvem AWS.
