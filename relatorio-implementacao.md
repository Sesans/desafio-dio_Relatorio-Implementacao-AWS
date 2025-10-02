# RELATORIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 01/10/2025    
Empresa: Abstergo Industries    
Responsável: Leonardo Santos

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Leonardo Santos. O objetivo do projeto foi elencar 3 serviços AWS, com finalidade de realizar diminuição de custos imediatos.

## Descrição do projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1:
- **Nome:**

    Amazon DynamoDB

- **Foco:**

    Banco de Dados NoSQL gerenciado automaticamente e sem servidor com alto desempenho, consistência e escalabilidade automática ilimitada.

- **Caso de Uso:**

    Devido aos diversos acessos simultâneos de diferentes comerciantes ao sistema para verificar disponibilidade de medicamentos, realizar pedidos e consultar preços, há a necessidade de lidar com estoques em constante atualização.
    O DynamoDB será responsável por armazenar informações como:
    
    - Produtos (Nome, código, lote, imagem, descrição, quantidade e valor)
    - Pedidos (Comprador, data, status do pedido, valor total e quantidade de itens)
    - Clientes (Nome, endereço, contato, histórico de compras e dados de acesso)

Dada suas características já apresentadas e funções como o modo **On-Demand**, onde só serão geradas cobranças pelas operações realizadas, a utilização do serviço da AWS DynamoDB se torna fundamental para implementar os serviços na nuvem e reduzir os custos.

Etapa 2:

- **Nome:**

    Amazon Simple Storage Service (S3)

- **Foco:**

    Serviço de armazenamento de objetos na nuvem, com grande escalabilidade e pagamento sob demanda.

- **Caso de Uso:**

    O S3 será utilizado para armazenar diversos objetos diferentes, como: Catálogos, imagens de medicamentos, notas fiscais e até documentos de clientes. Arquivos devem sempre estar disponíveis para consulta, para isso são utilizadas classes de armazenamento, que permitem otimizar os custos, levando objetos pouco acessados para camadas mais baratas.
    
    - Imagens de produtos -> classe **Standard** (acesso frequente).
    - Notas fiscais digitais antigas -> classe **Glacier** (acesso eventual).

Etapa 3:

- **Nome:**

    AWS Lambda

- **Foco:**

    Serviço de computação serverless que permite executar funções sob demanda sem a necessidade de manter servidores.

- **Caso de Uso:**

    A principal função dos serviços da AWS Lambda seria automatizar processos internos, como:

    - Atualizar estoque automaticamente, sempre que um pedido é confirmado no DynamoDB.
    - Enviar notificações sobre altas demandas de produtos ou baixa quantidade de estoque.
    - Gerar relatórios de vendas diariamente e salvar no S3.

Os custos serão gerados somente pelo tempo de execução das funções, ou seja, gastos muito menores do que manter servidores funcionando continuamente. Estas funções lambda serão um grande ganho por um baixo custo, tanto para funções que serão utilizadas apenas eventualmente (coletar notas fiscais antigas para auditorias), quanto para tarefas frequentes (relatórios diários).
