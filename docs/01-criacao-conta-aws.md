
# Módulo 01 — Criação da conta AWS Free Tier

[Voltar ao índice principal](../README.md)

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonwebservices)
![Nível](https://img.shields.io/badge/Nível-Iniciante-green)
![Categoria](https://img.shields.io/badge/Categoria-Cloud%20Foundations-blue)

> Última revisão documental: 02/12/2026.

## 1. Objetivo

Demonstrar o processo de criação de uma conta
Amazon Web Services (AWS), destinada a estudos,
desenvolvimento e laboratórios de computação em nuvem.

Ao concluir este módulo, o estudante deverá compreender:

- Os fundamentos da computação em nuvem.
- O funcionamento do AWS Free Tier.
- As diferenças entre Free Plan e Paid Plan.
- O processo de criação de uma conta AWS.
- Os riscos relacionados à segurança e aos custos.
- As primeiras configurações da conta.

## 2. O que é Amazon Web Services?

Amazon Web Services (AWS) é uma plataforma de
computação em nuvem que disponibiliza serviços
de tecnologia sob demanda.

Entre suas principais categorias estão:

| Categoria | Exemplos de serviços |
|---|---|
| Computação | EC2 e Lambda |
| Armazenamento | S3 e EBS |
| Banco de dados | RDS e DynamoDB |
| Redes | VPC e Route 53 |
| Segurança | IAM, KMS e WAF |
| Monitoramento | CloudWatch |
| Auditoria | CloudTrail |
| Automação | CloudFormation |

## 3. Modelos de computação em nuvem

| Modelo | Significado | Finalidade |
|---|---|---|
| IaaS | Infrastructure as a Service | Infraestrutura como serviço |
| PaaS | Platform as a Service | Plataforma como serviço |
| SaaS | Software as a Service | Software como serviço |

## 4. O que é AWS Free Tier?

O AWS Free Tier permite que clientes elegíveis
experimentem determinados serviços AWS conforme
os limites e condições estabelecidos pela plataforma.

O modelo introduzido em julho de 2025 disponibiliza
para novos clientes elegíveis:

- US$ 100 em créditos iniciais.
- Até US$ 100 em créditos adicionais.
- Possibilidade de obter US$ 200 em créditos.
- Plano gratuito com duração máxima de seis meses.
- Serviços com limites mensais gratuitos.

O plano gratuito termina quando os créditos são
esgotados ou quando o período máximo é alcançado,
o que acontecer primeiro.

Clientes que já possuem ou possuíram uma conta AWS
não são elegíveis aos benefícios exclusivos
destinados a novos clientes.

## 5. Free Plan e Paid Plan

| Característica | Free Plan | Paid Plan |
|---|---|---|
| Créditos iniciais para clientes elegíveis | US$ 100 | US$ 100 |
| Créditos adicionais possíveis | US$ 100 | US$ 100 |
| Duração do plano | Até 6 meses | Sem prazo fixo |
| Disponibilidade de serviços | Limitada | Mais ampla |
| Cobrança por excedentes | Não enquanto no Free Plan | Sim |
| Finalidade | Estudos e experimentação | Desenvolvimento e produção |

Para estudantes iniciantes, recomenda-se o Free Plan,
desde que esteja disponível para o cliente.

## 6. Pré-requisitos

Antes de iniciar o cadastro, tenha em mãos:

- Computador com acesso à internet.
- Navegador atualizado.
- Endereço de e-mail válido.
- Nome completo.
- Telefone celular, quando solicitado.
- Dados de endereço e identificação, quando solicitados.
- Forma de pagamento, quando exigida.

Não utilize dados pessoais ou financeiros de terceiros
sem autorização.

## 7. Modalidades de cadastro

A AWS disponibiliza duas experiências de cadastro:

### 7.1. Nova experiência

Sign up for AWS (new).

Disponibiliza uma experiência simplificada,
com gerenciamento por meio do AWS Builder ID
e de projetos AWS.

A forma de pagamento pode não ser exigida
para novos clientes elegíveis.

Essa modalidade apresenta limitações relacionadas
à seleção de regiões, identidades e funcionalidades
avançadas.

### 7.2. Experiência avançada

Sign up for AWS (advanced).

Utiliza o modelo tradicional de conta AWS,
com usuário root, gerenciamento IAM e configurações
mais granulares de infraestrutura.

Exige uma forma de pagamento válida durante
o processo de cadastro.

Os próximos módulos deste repositório utilizam
principalmente a experiência tradicional,
por sua aplicação em laboratórios de IAM,
Cloud Computing e DevOps.

Antes de selecionar funcionalidades avançadas,
verifique se a ação implica mudança para o plano pago.


### 7.3. Comparação técnica das modalidades de cadastro

| Característica | New | Advanced |
|---|---|---|
| AWS Builder ID | Sim | Pode ser utilizado |
| Root User tradicional | Não | Sim |
| IAM Users para acesso ao console | Não | Sim |
| IAM Users para acesso programático | Sim | Sim |
| IAM Roles | Sim | Sim |
| Seleção manual de região | Limitada | Sim |
| Gerenciamento por projetos | Sim | Modelo tradicional de contas |
| IAM Access Analyzer | Não inicialmente | Sim |
| Controle granular de permissões | Limitado inicialmente | Sim |
| Configuração avançada de redes | Limitada inicialmente | Sim |
| Cadastro iniciado pela CLI | Sim | Não |

A modalidade de cadastro Advanced não deve ser
confundida com o Paid Plan.

A modalidade de cadastro determina a experiência
de gerenciamento da conta, enquanto Free Plan e
Paid Plan determinam as condições comerciais
e de utilização.

### 7.4. Modalidade recomendada para esta trilha

Para os laboratórios de Cloud Computing, DevOps,
Engenharia de Sistemas e Cibersegurança, este
repositório utiliza como referência a modalidade
Sign up for AWS (advanced).

Essa modalidade permite estudar conceitos como:

- Root User.
- AWS IAM.
- IAM Users.
- IAM Groups.
- IAM Roles.
- IAM Policies.
- AWS STS.
- AWS CLI.
- AWS SDK.
- Redes e infraestrutura.
- Governança e auditoria.
- Infraestrutura como código.

A disponibilidade dos serviços continua sujeita
ao plano contratado e às condições da AWS.

Referência oficial:

https://docs.aws.amazon.com/accounts/latest/reference/sign-up-for-aws.html

## 8. Passo a passo para criar a conta AWS

### Passo 01 — Acessar o portal oficial

Acesse:

https://aws.amazon.com/pt/free/

Clique na opção de criação de conta AWS.

### Passo 02 — Informar o endereço de e-mail

Na experiência tradicional, informe:

| Campo | Descrição |
|---|---|
| Root user email address | E-mail principal |
| AWS account name | Nome da conta AWS |

Exemplo de nome da conta:

`AWS-Learning-Lab`

Clique em Verify email address.

Na nova experiência, também poderão estar
disponíveis métodos de autenticação por Google,
GitHub, Apple ou Amazon.

### Passo 03 — Verificar o endereço de e-mail

1. Acesse sua caixa de entrada.
2. Localize a mensagem enviada pela AWS.
3. Copie o código de verificação.
4. Insira o código na página de cadastro.
5. Confirme a validação.

Nunca compartilhe códigos de verificação.

### Passo 04 — Configurar uma senha segura

Quando solicitado, configure:

- Root user password.
- Confirm root user password.

Boas práticas:

- Utilizar uma senha exclusiva.
- Preferir uma senha longa.
- Não reutilizar senhas de outros serviços.
- Utilizar um gerenciador de senhas.
- Não armazenar senhas em arquivos públicos.

### Passo 05 — Selecionar o plano

Quando houver seleção manual de plano,
escolha Free Plan para estudos gratuitos.

Na nova experiência de cadastro, clientes
elegíveis podem ser inscritos automaticamente
no plano gratuito.

Confira as condições antes de prosseguir.

### Passo 06 — Preencher os dados cadastrais

Na experiência tradicional, selecione o tipo de conta.

| Tipo | Finalidade |
|---|---|
| Personal | Estudos e projetos pessoais |
| Business | Atividades empresariais |

Para laboratórios pessoais, selecione Personal,
quando essa opção estiver disponível.

Preencha os campos solicitados:

| Campo | Informação |
|---|---|
| Full name | Nome completo |
| Phone number | Telefone |
| Country or region | Brazil |
| Address | Endereço |
| City | Cidade |
| State | Estado |
| Postal code | CEP |

Leia e aceite os termos aplicáveis da AWS.

### Passo 07 — Configurar forma de pagamento

Quando solicitado, informe uma forma de pagamento
válida e os respectivos dados de cobrança.

A AWS poderá realizar uma autorização temporária
de US$ 1 ou valor equivalente para verificar
o método de pagamento.

Essa autorização não representa necessariamente
uma cobrança definitiva.

Na experiência avançada, uma forma de pagamento
válida é obrigatória para concluir o cadastro.

### Passo 08 — Confirmar identidade

Caso seja solicitada a confirmação por telefone:

1. Selecione Brasil (+55).
2. Informe o número de celular com DDD.
3. Solicite o código de verificação.
4. Informe o código recebido.
5. Confirme a validação.

### Passo 09 — Selecionar o plano de suporte

Caso seja apresentada a tela de suporte,
selecione:

`Basic Support`

O suporte básico não possui mensalidade adicional.

Não selecione planos de suporte pagos sem
compreender suas condições e preços.

### Passo 10 — Finalizar o cadastro

Conclua o processo apresentado pela AWS.

Verifique o recebimento da confirmação de ativação.

Caso a ativação não seja imediata, consulte
as orientações oficiais de suporte da AWS.

### Passo 11 — Acessar o AWS Management Console

Acesse:

https://console.aws.amazon.com/

Na experiência tradicional, utilize inicialmente
a identidade Root User para as configurações
que exigem essa identidade.

Na nova experiência, utilize o método de
autenticação configurado durante o cadastro.

Não comece a provisionar recursos antes
de verificar a segurança e o faturamento.

## 9. Fluxograma de criação da conta

```mermaid
flowchart TD
    A[Acessar AWS Free Tier] --> B[Iniciar cadastro]
    B --> C[Verificar identidade]
    C --> D[Configurar autenticacao]
    D --> E[Confirmar modalidade de cadastro]
    E --> F[Confirmar plano]
    F --> G{Pagamento exigido?}
    G -->|Sim| H[Validar pagamento]
    G -->|Nao| I[Finalizar cadastro]
    H --> I
    I --> J[Acessar AWS Console]
    J --> K[Configurar seguranca]
    K --> L[Verificar custos e creditos]
    L --> M[Iniciar laboratorios]
```

## 10. Infraestrutura global AWS

### 10.1. AWS Region

Uma região AWS representa uma área geográfica
na qual a AWS disponibiliza infraestrutura
de computação em nuvem.

Exemplos:

| Região | Código |
|---|---|
| Norte da Virgínia | us-east-1 |
| Ohio | us-east-2 |
| Oregon | us-west-2 |
| São Paulo | sa-east-1 |
| Irlanda | eu-west-1 |
| Frankfurt | eu-central-1 |

### 10.2. Availability Zone

Uma zona de disponibilidade é composta por
um ou mais data centers isolados dentro
de uma região AWS.

As zonas de disponibilidade permitem projetar
arquiteturas com maior disponibilidade e
tolerância a falhas.

### 10.3. Região utilizada nos laboratórios

Este repositório utilizará como referência:

`us-east-1`

A região é uma escolha didática, não uma
exigência da AWS.

A seleção manual de regiões depende
da modalidade de cadastro utilizada.

Os preços e serviços disponíveis podem
variar entre regiões.


### 10.4. AWS Account ID

O AWS Account ID é um identificador numérico
de 12 dígitos associado a uma conta AWS.

É utilizado em operações administrativas,
políticas IAM, integrações e identificação
de recursos.

Exemplo fictício:

`123456789012`

O Account ID não é uma credencial de autenticação.

Entretanto, deve ser tratado conforme as políticas
de segurança e privacidade da organização.

### 10.5. AWS ARN

Amazon Resource Name (ARN) é um identificador
utilizado para referenciar recursos AWS.

Estrutura geral:

`arn:partition:service:region:account-id:resource`

Exemplo fictício de usuário IAM:

`arn:aws:iam::123456789012:user/cloud-lab`

Exemplo fictício de bucket S3:

`arn:aws:s3:::aws-learning-lab-example`

O formato pode variar conforme o serviço.

ARNs são utilizados em:

- Políticas IAM.
- Permissões.
- Integrações entre serviços.
- AWS CLI.
- AWS SDK.
- Terraform.
- AWS CloudFormation.

### 10.6. Serviços globais e regionais

Os serviços AWS possuem diferentes escopos.

| Serviço | Escopo predominante |
|---|---|
| AWS IAM | Global |
| Amazon Route 53 | Global |
| Amazon CloudFront | Global |
| Amazon EC2 | Regional e zonal |
| Amazon VPC | Regional |
| AWS Lambda | Regional |
| Amazon DynamoDB | Regional |
| Amazon RDS | Regional |
| AWS CloudFormation | Regional |
| Amazon S3 | Buckets associados a regiões |

A região selecionada pode afetar a disponibilidade
dos serviços, a latência e os custos.

### 10.7. Tags e organização de recursos

Tags são metadados associados aos recursos AWS.

São utilizadas para identificação, organização,
automação e controle de custos.

Exemplo:

| Chave | Valor |
|---|---|
| Project | AWS-Learning-Path |
| Environment | Development |
| Owner | Cloud-Lab |
| ManagedBy | Terraform |
| Purpose | Education |

As tags devem ser padronizadas conforme
as necessidades do projeto.

Não armazene senhas, tokens ou dados sensíveis
em tags.

### Referências

- https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_identifiers.html
- https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-identifiers.html
- https://docs.aws.amazon.com/tag-editor/latest/userguide/tagging.html

## 11. Segurança inicial da conta

Após concluir o cadastro, recomenda-se:

- Configurar autenticação multifator (MFA).
- Proteger a identidade principal da conta.
- Evitar utilizar o usuário root diariamente.
- Configurar identidades operacionais separadas.
- Utilizar credenciais temporárias.
- Aplicar o princípio do menor privilégio.
- Evitar Access Keys permanentes desnecessárias.

A configuração detalhada será apresentada
nos próximos módulos.


### 11.1. AWS IAM

AWS Identity and Access Management (IAM)
é o serviço responsável pelo gerenciamento
de identidades e permissões na AWS.

O IAM controla quem pode acessar recursos
e quais operações podem ser realizadas.

### 11.2. Autenticação e autorização

| Conceito | Descrição |
|---|---|
| Authentication | Verificação da identidade |
| Authorization | Verificação das permissões |
| MFA | Autenticação multifator |
| Federation | Integração com provedores de identidade |
| Least Privilege | Princípio do menor privilégio |

Autenticação determina quem está realizando
a solicitação.

Autorização determina se a solicitação
pode ser executada.

### 11.3. Tipos de identidade

| Identidade | Finalidade |
|---|---|
| Root User | Administração específica da conta |
| IAM User | Identidade individual |
| IAM Group | Organização de usuários IAM |
| IAM Role | Identidade que pode ser assumida |
| Federated Identity | Identidade de um provedor externo |
| Identity Center User | Acesso centralizado de pessoas |

### 11.4. Usuário Root

Na modalidade tradicional, o usuário root
possui acesso amplo à conta AWS.

Boas práticas:

- Habilitar MFA.
- Proteger o e-mail associado à conta.
- Não utilizar root em atividades rotineiras.
- Não criar Access Keys permanentes para root.
- Manter informações de recuperação atualizadas.
- Configurar dispositivos MFA adicionais quando possível.

### 11.5. IAM Users e IAM Groups

IAM Users representam identidades individuais.

IAM Groups permitem associar políticas de
permissão a conjuntos de usuários IAM.

Exemplos de grupos:

- AWS-Administrators.
- AWS-Developers.
- AWS-Security.
- AWS-Lab-Readers.

Usuários IAM podem ser utilizados quando
não houver uma alternativa de federação
adequada ao ambiente.

### 11.6. IAM Roles

IAM Roles são identidades que podem ser
assumidas por entidades autorizadas.

São utilizadas por:

- Aplicações.
- Instâncias EC2.
- Funções AWS Lambda.
- Pipelines CI/CD.
- Usuários federados.
- Serviços AWS.

IAM Roles fornecem credenciais temporárias
e evitam a necessidade de armazenar chaves
permanentes em aplicações.

### 11.7. IAM Policies

IAM Policies são documentos que definem
permissões de acesso.

Os principais elementos incluem:

- Effect.
- Action.
- Resource.
- Condition.

As políticas são normalmente representadas
em formato JSON.

As permissões devem seguir o princípio
do menor privilégio.

### 11.8. AWS IAM Identity Center

AWS IAM Identity Center centraliza o acesso
de pessoas a ambientes AWS.

É indicado especialmente para ambientes
corporativos e estruturas com múltiplas contas.

Utiliza mecanismos como:

- Single Sign-On (SSO).
- Federação de identidades.
- Permission sets.
- Credenciais temporárias.

A instância organizacional permite atribuir
acesso às contas AWS.

Não habilite AWS Organizations exclusivamente
para reproduzir este laboratório em um Free Plan,
pois isso pode resultar em migração para o plano pago.

### 11.9. AWS STS

AWS Security Token Service (STS) fornece
credenciais temporárias de segurança.

Essas credenciais podem incluir:

- Access Key ID.
- Secret Access Key.
- Session Token.
- Data de expiração.

O uso de credenciais temporárias reduz
a exposição a riscos relacionados a
credenciais permanentes.

### 11.10. AWS Access Keys

Access Keys permitem autenticação programática
quando o método utilizado exige essas credenciais.

Uma Access Key tradicional possui:

- Access Key ID.
- Secret Access Key.

Credenciais temporárias também possuem
um Session Token.

Boas práticas:

- Não utilizar Access Keys do usuário root.
- Evitar chaves permanentes quando possível.
- Não armazenar credenciais no código-fonte.
- Não publicar credenciais no GitHub.
- Revogar credenciais comprometidas.
- Utilizar IAM Roles e federação.

### 11.11. Modelo profissional de acesso

```mermaid
flowchart TD
    A[Conta AWS] --> B[Root protegido com MFA]
    B --> C[Identidade administrativa]
    C --> D[Identidades operacionais]
    D --> E[Políticas de menor privilégio]
    E --> F[Credenciais temporárias]
    F --> G[AWS Console]
    F --> H[AWS CLI]
    F --> I[AWS SDK]
    F --> J[Terraform]
    F --> K[Serviços AWS]
```

### Referências oficiais

- https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html
- https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html


## 12. Controle financeiro

Antes de criar recursos AWS, verifique:

- Tipo de plano contratado.
- Saldo de créditos disponíveis.
- Prazo de expiração dos créditos.
- Limites de utilização gratuita.
- Preços dos serviços.
- Disponibilidade de alertas financeiros.

Na experiência tradicional, consulte:

https://console.aws.amazon.com/billing/

Na nova experiência, consulte:

AWS Settings > Billing.


### 12.1. Governança da conta AWS

Governança envolve a definição de controles,
responsabilidades, permissões e procedimentos
para administrar ambientes em nuvem.

Após criar uma conta tradicional, recomenda-se
revisar:

- Informações cadastrais.
- Dados de recuperação da conta.
- Contatos de segurança.
- Contatos de faturamento.
- Contatos operacionais.
- Permissões administrativas.
- Configurações de autenticação.
- Limites e utilização dos serviços.

### 12.2. AWS Organizations

AWS Organizations permite gerenciar
centralizadamente múltiplas contas AWS.

Entre suas funcionalidades estão:

- Organização de contas.
- Organizational Units (OUs).
- Faturamento consolidado.
- Service Control Policies (SCPs).
- Governança de múltiplas contas.

A utilização de AWS Organizations em uma conta
Free Plan pode provocar migração automática
para o Paid Plan.

### 12.3. AWS Control Tower

AWS Control Tower auxilia na configuração
e governança de ambientes com múltiplas contas.

É destinado principalmente a ambientes
corporativos com requisitos de governança.

Não é necessário habilitá-lo nos laboratórios
iniciais desta trilha.

Sua configuração pode provocar migração
para o plano pago.

### 12.4. AWS Service Quotas

AWS Service Quotas permite consultar
e gerenciar limites de serviços AWS.

Quotas representam limites operacionais
dos recursos ou das operações disponíveis.

Quotas não devem ser confundidas com
orçamentos financeiros.

### 12.5. AWS CloudTrail

Serviço de auditoria que registra atividades
relacionadas a operações AWS.

Permite investigar:

- Chamadas de API.
- Alterações de recursos.
- Atividades administrativas.
- Identidades responsáveis por operações.

O Event History permite consultar eventos de
gerenciamento dos últimos 90 dias por região,
sem cobrança pelo próprio histórico.

Recursos adicionais podem gerar custos.

### 12.6. Amazon CloudWatch

Serviço utilizado para monitoramento
e observabilidade de aplicações e infraestrutura.

Principais componentes:

- Metrics.
- Logs.
- Alarms.
- Dashboards.

A utilização deve respeitar os limites,
preços e condições do plano AWS.

### 12.7. AWS Health

AWS Health disponibiliza informações
sobre eventos que podem afetar serviços
e recursos AWS.

Pode auxiliar na identificação de problemas
operacionais e eventos de manutenção.

### Referências oficiais

- https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html
- https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html
- https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html
- https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html
- https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html
- https://health.aws.amazon.com/


## 13. Cuidados com o Free Plan

- Não habilitar serviços sem consultar os preços.
- Não criar AWS Organizations indiscriminadamente.
- Não configurar AWS Control Tower sem avaliar
  as consequências financeiras.
- Não ativar funcionalidades avançadas sem
  verificar as condições da modalidade utilizada.
- Monitorar o consumo de créditos.
- Remover recursos que não estiverem em uso.
- Realizar backup antes da expiração do plano.

Algumas operações podem provocar a migração
para o plano pago.


### 13.1. Ferramentas de gerenciamento da AWS

Os recursos AWS podem ser administrados
por diferentes ferramentas e interfaces.

| Ferramenta | Finalidade |
|---|---|
| AWS Management Console | Gerenciamento gráfico |
| AWS CLI | Gerenciamento por terminal |
| AWS CloudShell | Terminal pelo navegador |
| AWS SDK | Integração com aplicações |
| AWS APIs | Comunicação programática |
| Terraform | Infraestrutura como código |
| AWS CloudFormation | Infraestrutura como código nativa |
| AWS CDK | Definição de infraestrutura por código |
| AWS SAM | Desenvolvimento serverless |
| GitHub Actions | Automação de pipelines CI/CD |

### 13.2. AWS Management Console

Interface gráfica acessível pelo navegador.

É indicada para:

- Configuração inicial da conta.
- Gerenciamento de identidades.
- Configuração de segurança.
- Monitoramento de custos.
- Aprendizado de serviços.
- Investigação de problemas.

Acesso:

https://console.aws.amazon.com/

### 13.3. AWS CLI

AWS Command Line Interface é uma ferramenta
que permite executar operações AWS através
de comandos em um terminal.

Pode ser utilizada em sistemas:

- Linux.
- Windows.
- macOS.

É indicada para:

- Consultar recursos.
- Administrar infraestrutura.
- Automatizar tarefas.
- Desenvolver scripts Bash.
- Integrar pipelines de automação.

A AWS recomenda utilizar a versão 2 da CLI.

Para autenticação local com credenciais
do console, a AWS disponibiliza:

```bash
aws login
```

Esse método requer AWS CLI 2.32.0 ou superior.

Para validar a identidade autenticada:

```bash
aws sts get-caller-identity
```

Em ambientes com IAM Identity Center:

```bash
aws configure sso
```

As permissões e os métodos de autenticação
serão configurados nos módulos específicos.

### 13.4. AWS CloudShell

AWS CloudShell disponibiliza um ambiente
de linha de comando acessível pelo navegador.

Possui AWS CLI previamente instalada e
utiliza as credenciais da sessão autorizada.

Pode ser utilizado para executar consultas
sem instalar inicialmente a CLI no computador.

É uma alternativa para estudantes que ainda
não possuem um ambiente Linux configurado.

A disponibilidade depende da região,
das permissões e das condições da conta.

### 13.5. AWS SDK

Software Development Kit (SDK) é um conjunto
de bibliotecas que permite integrar aplicações
aos serviços AWS.

Exemplos:

| Linguagem | SDK |
|---|---|
| Python | Boto3 |
| JavaScript | AWS SDK for JavaScript |
| TypeScript | AWS SDK for JavaScript |
| Java | AWS SDK for Java |
| C# | AWS SDK for .NET |
| Go | AWS SDK for Go |
| Rust | AWS SDK for Rust |
| PHP | AWS SDK for PHP |

Exemplos de aplicações:

- Enviar arquivos para Amazon S3.
- Consultar tabelas DynamoDB.
- Invocar funções AWS Lambda.
- Publicar mensagens em Amazon SNS.
- Consumir mensagens Amazon SQS.
- Consultar recursos EC2.

Os SDKs utilizam mecanismos de autenticação
e autorização da AWS.

Sempre que possível, utilize credenciais
temporárias e IAM Roles.

Não insira credenciais diretamente no código.

### 13.6. AWS APIs

Application Programming Interfaces (APIs)
permitem a comunicação programática com
os serviços AWS.

AWS CLI e AWS SDK utilizam APIs para executar
operações nos serviços.

A autenticação das requisições depende
do serviço e do método de acesso utilizado.

AWS Signature Version 4 (SigV4) é um dos
mecanismos utilizados para assinar
requisições autenticadas.

### 13.7. Infrastructure as Code (IaC)

Infraestrutura como código permite definir,
versionar e gerenciar recursos por meio
de arquivos de configuração ou código.

Principais benefícios:

- Reprodutibilidade.
- Padronização.
- Automação.
- Versionamento.
- Revisão de alterações.
- Redução de erros manuais.
- Rastreabilidade.
- Separação de ambientes.

### 13.8. Terraform

Terraform é uma ferramenta de infraestrutura
como código desenvolvida pela HashiCorp.

Utiliza HCL (HashiCorp Configuration Language)
para definir configurações de infraestrutura.

O Terraform AWS Provider permite interagir
com as APIs AWS.

Exemplos de recursos gerenciados:

- Amazon VPC.
- Subnets.
- Amazon EC2.
- Amazon S3.
- AWS IAM.
- AWS Lambda.
- Amazon RDS.
- Security Groups.

Fluxo profissional básico:

```mermaid
flowchart LR
    A[Codigo HCL] --> B[terraform init]
    B --> C[terraform fmt]
    C --> D[terraform validate]
    D --> E[terraform plan]
    E --> F[Revisao]
    F --> G[terraform apply]
    G --> H[Infraestrutura AWS]
```

O Terraform deve utilizar credenciais
autorizadas e preferencialmente temporárias.

Boas práticas:

- Aplicar o menor privilégio.
- Proteger arquivos de estado.
- Não publicar arquivos tfstate.
- Revisar o terraform plan.
- Versionar arquivos de configuração.
- Manter o arquivo .terraform.lock.hcl versionado.
- Separar ambientes de desenvolvimento e produção.
- Não armazenar segredos diretamente no código.

A instalação e configuração do Terraform
serão abordadas em laboratórios específicos.

### 13.9. AWS CloudFormation

AWS CloudFormation é o serviço nativo da AWS
para gerenciamento de infraestrutura como código.

Utiliza templates em:

- YAML.
- JSON.

Os recursos são organizados em stacks.

Permite:

- Criar infraestrutura.
- Atualizar recursos.
- Gerenciar dependências.
- Revisar alterações com change sets.
- Remover stacks e recursos associados.

### 13.10. AWS CDK

AWS Cloud Development Kit permite definir
infraestrutura utilizando linguagens
de programação.

Exemplos:

- TypeScript.
- Python.
- Java.
- C#.
- Go.

O AWS CDK sintetiza configurações em
templates AWS CloudFormation.

### 13.11. AWS SAM

AWS Serverless Application Model é um
framework de código aberto para desenvolvimento
e implantação de aplicações serverless.

Utiliza extensões do AWS CloudFormation.

Pode integrar:

- AWS Lambda.
- Amazon API Gateway.
- Amazon DynamoDB.
- Amazon SQS.
- Amazon EventBridge.

### 13.12. GitHub Actions e CI/CD

GitHub Actions permite automatizar etapas
do desenvolvimento e da infraestrutura.

Exemplos:

- Testes automatizados.
- Build de aplicações.
- Validacao de codigo.
- Validacao de Terraform.
- Implantacao de infraestrutura.
- Deploy de aplicacoes.

A integração com AWS pode utilizar:

- OpenID Connect (OIDC).
- IAM Roles.
- Credenciais temporárias.

Prefira federação OIDC em vez de armazenar
Access Keys permanentes em pipelines.

### 13.13. AWS MCP Server

AWS MCP Server disponibiliza integração
entre ferramentas de inteligência artificial
e funcionalidades AWS por meio do
Model Context Protocol (MCP).

Pode auxiliar na:

- Consulta de documentação.
- Interação autorizada com APIs AWS.
- Automação assistida.
- Desenvolvimento de aplicações.

É um recurso complementar e opcional
nesta trilha de estudos.

Agentes devem utilizar identidades autorizadas,
permissões restritas e controles de segurança.

Não é necessário configurar o MCP Server
para concluir os laboratórios iniciais.

### 13.14. Sequência profissional de configuração

Após criar a conta AWS:

1. Proteger a identidade principal.
2. Configurar MFA.
3. Configurar identidades e permissões.
4. Verificar custos e créditos.
5. Configurar alertas financeiros.
6. Instalar AWS CLI v2 ou utilizar CloudShell.
7. Configurar autenticação temporária.
8. Validar a identidade com AWS STS.
9. Executar consultas aos serviços.
10. Compreender AWS SDK e APIs.
11. Aprender infraestrutura como código.
12. Configurar Terraform ou CloudFormation.
13. Integrar controle de versão e CI/CD.
14. Monitorar segurança e infraestrutura.

Esta sequência é uma proposta didática
alinhada às boas práticas AWS.

Não representa uma ordem obrigatória
para todos os ambientes.

### Referências oficiais

- https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
- https://docs.aws.amazon.com/cli/latest/userguide/getting-started-prereqs.html
- https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html
- https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html
- https://aws.amazon.com/developer/tools/
- https://docs.aws.amazon.com/sdkref/latest/guide/access-login.html
- https://docs.aws.amazon.com/prescriptive-guidance/latest/terraform-aws-provider-best-practices/introduction.html
- https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html
- https://docs.aws.amazon.com/cdk/v2/guide/home.html
- https://docs.aws.amazon.com/serverless-application-model/
- https://docs.aws.amazon.com/accounts/latest/reference/getting-started.html

Documentação complementar da HashiCorp:

https://developer.hashicorp.com/terraform

A migração pode ser irreversível.

AWS Budgets auxilia no monitoramento financeiro,
mas não representa um bloqueio automático
de todas as cobranças.

## 14. Expiração do plano gratuito

O Free Plan possui duração máxima de seis meses
ou até o esgotamento dos créditos.

Após a expiração, o acesso aos recursos
poderá ser suspenso.

A AWS disponibiliza um período de recuperação
de até 90 dias mediante migração para o plano
pago, conforme as condições aplicáveis.

Após esse período, os dados poderão ser
excluídos permanentemente.

Realize backup antes do encerramento do plano.

## 15. Modelo de responsabilidade compartilhada

A segurança da infraestrutura AWS segue
um modelo de responsabilidade compartilhada.

| Responsável | Responsabilidade |
|---|---|
| AWS | Segurança da infraestrutura da nuvem |
| Cliente | Segurança das configurações, identidades e dados sob sua responsabilidade |

A divisão específica depende do serviço utilizado.

O cliente deve configurar corretamente
as permissões, autenticação e controles
de segurança dos seus recursos.


### 15.1. Arquitetura de gerenciamento AWS

```mermaid
flowchart TD
    A[Conta AWS] --> B[IAM e Identity Center]
    B --> C[Identidades e Permissoes]
    C --> D[Credenciais Temporarias e STS]

    D --> E[AWS Management Console]
    D --> F[AWS CLI]
    D --> G[AWS SDK]
    D --> H[Terraform AWS Provider]
    D --> I[AWS CloudFormation]
    D --> J[AWS CDK e SAM]

    E --> K[AWS APIs]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> I

    K --> L[Amazon EC2]
    K --> M[Amazon S3]
    K --> N[AWS Lambda]
    K --> O[Amazon VPC]
    K --> P[Amazon RDS]

    L --> Q[Monitoramento e Auditoria]
    M --> Q
    N --> Q
    O --> Q
    P --> Q

    Q --> R[Amazon CloudWatch]
    Q --> S[AWS CloudTrail]
    Q --> T[AWS Billing e Budgets]
```

Este diagrama representa uma visão conceitual
das ferramentas de gerenciamento e dos
serviços AWS.

Cada ferramenta possui seu próprio mecanismo
de autenticação e autorização.

### 15.2. AWS Well-Architected Framework

O AWS Well-Architected Framework disponibiliza
orientações para projetar e operar arquiteturas
em nuvem.

Possui seis pilares:

| Pilar | Objetivo |
|---|---|
| Operational Excellence | Excelência operacional |
| Security | Segurança |
| Reliability | Confiabilidade |
| Performance Efficiency | Eficiência de performance |
| Cost Optimization | Otimização de custos |
| Sustainability | Sustentabilidade |

Esses pilares serão utilizados como referência
ao longo dos laboratórios deste repositório.

### 15.3. Princípios profissionais

- Automatizar operações repetitivas.
- Utilizar infraestrutura como código.
- Aplicar o menor privilégio.
- Utilizar credenciais temporárias.
- Monitorar custos continuamente.
- Versionar configurações.
- Documentar alterações.
- Projetar recuperação de falhas.
- Revisar a segurança da infraestrutura.

Referência oficial:

https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html


## 16. Checklist de conclusão

### Criação da conta

- [ ] Portal oficial acessado.
- [ ] Modalidade de cadastro identificada.
- [ ] E-mail verificado.
- [ ] Autenticação configurada.
- [ ] Plano contratado confirmado.
- [ ] Dados cadastrais preenchidos.
- [ ] Pagamento validado, quando exigido.
- [ ] Identidade confirmada, quando exigido.
- [ ] Conta AWS ativada.
- [ ] Console AWS acessível.

### Fundamentos de segurança

- [ ] Conceito de Root User compreendido.
- [ ] Conceito de MFA compreendido.
- [ ] Conceito de IAM compreendido.
- [ ] IAM Users e Groups compreendidos.
- [ ] IAM Roles e Policies compreendidos.
- [ ] IAM Identity Center compreendido.
- [ ] AWS STS compreendido.
- [ ] Credenciais temporárias compreendidas.
- [ ] Princípio do menor privilégio compreendido.

### Governança e custos

- [ ] Créditos disponíveis verificados.
- [ ] Condições financeiras compreendidas.
- [ ] Riscos de migração para Paid Plan compreendidos.
- [ ] AWS Organizations compreendido.
- [ ] AWS Budgets compreendido.
- [ ] CloudTrail e CloudWatch compreendidos.

### Ferramentas profissionais

- [ ] AWS Management Console compreendido.
- [ ] AWS CLI compreendida.
- [ ] AWS CloudShell compreendido.
- [ ] AWS SDK compreendido.
- [ ] AWS APIs compreendidas.
- [ ] Terraform compreendido.
- [ ] AWS CloudFormation compreendido.
- [ ] AWS CDK compreendido.
- [ ] AWS SAM compreendido.
- [ ] GitHub Actions e CI/CD compreendidos.
- [ ] Conceito de infraestrutura como código compreendido.

### Arquitetura

- [ ] Regiões e zonas de disponibilidade compreendidas.
- [ ] AWS Account ID compreendido.
- [ ] ARN compreendido.
- [ ] Tags compreendidas.
- [ ] Responsabilidade compartilhada compreendida.
- [ ] AWS Well-Architected Framework compreendido.

A conclusão deste módulo exige a criação
da conta e a compreensão introdutória
dos conceitos apresentados.

A implementação detalhada de IAM, AWS CLI,
SDK, Terraform e demais ferramentas será
realizada nos módulos posteriores.

## 17. Resultado esperado

Ao concluir este módulo, o estudante deverá
possuir uma conta AWS ativa e compreender
as condições básicas de segurança, utilização
e faturamento.

Nenhum recurso de infraestrutura precisa
ser provisionado nesta etapa.

## 18. Referências oficiais

- [AWS Free Tier](https://aws.amazon.com/pt/free/)
- [AWS Free Tier FAQ](https://aws.amazon.com/free/free-tier-faqs/)
- [Nova experiência de cadastro](https://docs.aws.amazon.com/accounts/latest/reference/sign-in-new.html)
- [Cadastro avançado](https://docs.aws.amazon.com/accounts/latest/reference/getting-started.html)
- [Comparação das modalidades](https://docs.aws.amazon.com/accounts/latest/reference/sign-up-for-aws.html)
- [Planos AWS Free Tier](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html)
- [Infraestrutura global AWS](https://aws.amazon.com/about-aws/global-infrastructure/)
- [Preços AWS](https://aws.amazon.com/pricing/)
- [Modelo de responsabilidade compartilhada](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [Boas práticas IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

---

## Status do módulo

Documentação educacional independente,
elaborada com base nas referências oficiais da AWS.

As interfaces e condições comerciais podem mudar.
Consulte a documentação oficial antes de executar
os procedimentos.

---

## Próximo módulo

[02 — Segurança do usuário Root e MFA](02-seguranca-root-mfa.md)

[Voltar ao índice principal](../README.md)

