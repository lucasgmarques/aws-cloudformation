# WordPress na AWS com CloudFormation

Projeto de conclusão do curso de Tecnólogo em Redes de Computadores do Centro Universitário SENAC, Porto Alegre. Cria, como código, uma rede na AWS e um WordPress com banco de dados gerenciado.

## Arquitetura

```mermaid
flowchart LR
    U[Usuário] -->|HTTP 80| IGW[Internet Gateway]
    subgraph VPC
        subgraph Pública
            EC2[EC2 com Apache, PHP e WordPress]
        end
        subgraph Privadas em duas zonas
            RDS[(RDS MySQL)]
        end
    end
    IGW --> EC2
    EC2 -->|3306| RDS
```

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `vpc-pilha.yaml` | VPC, uma sub-rede pública, duas privadas, Internet Gateway e tabelas de rotas |
| `wordpress-pilha.yaml` | EC2 (Amazon Linux 2023), RDS MySQL e grupos de segurança |
| `implantacao/` | Arquivos de implantação com os parâmetros de cada pilha |
| `.github/workflows/cfn-lint.yaml` | Roda o `cfn-lint` nos pushes para `main` e `test` |

A pilha do WordPress importa a VPC e as sub-redes exportadas pela pilha de rede. Por isso, a rede é criada primeiro.

## Pré-requisitos

- Conta AWS e AWS CLI configurada.
- Um par de chaves EC2 já existente na região escolhida.

**Os recursos podem gerar cobrança.** Remova as pilhas quando terminar.

## Como implantar

1. Crie a rede:

   ```bash
   aws cloudformation deploy \
     --stack-name WordPress-VPC \
     --template-file vpc-pilha.yaml
   ```

2. Crie o WordPress, trocando os valores entre `<>`:

   ```bash
   aws cloudformation deploy \
     --stack-name WordPress \
     --template-file wordpress-pilha.yaml \
     --parameter-overrides \
       VPCStackName=WordPress-VPC \
       KeyName=<seu-par-de-chaves> \
       DBUsername=<usuario> \
       DBPassword=<senha-com-8-ou-mais-caracteres> \
       SSHLocation=<seu-ip>/32
   ```

3. Pegue o endereço do site na saída `WebsiteURL`:

   ```bash
   aws cloudformation describe-stacks --stack-name WordPress \
     --query "Stacks[0].Outputs"
   ```

## Como remover

Remova o WordPress antes da rede:

```bash
aws cloudformation delete-stack --stack-name WordPress
aws cloudformation wait stack-delete-complete --stack-name WordPress
aws cloudformation delete-stack --stack-name WordPress-VPC
```

## Limitações

Este é um ambiente de estudo, não de produção:

- O site usa HTTP, sem HTTPS.
- O SSH fica aberto para `0.0.0.0/0` se `SSHLocation` não for informado.
- O banco roda em uma única zona de disponibilidade.
- A senha em `implantacao/wordpress-implantacao.yaml` é de teste. Não a reutilize.
- O `cfn-lint` usa `continue-on-error`, então um erro de lint não reprova o workflow.
