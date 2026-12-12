# Replicação de Dados

A replicação de dados faz parte do ecossistema de resiliência e alta disponibilidade na camada de dados. Consiste em formas para:

- Aumentar a disponibilidade do dado
- Aumentar throughput de leitura
- Aumentar tolerância a falhas

Replicação é o ato de ter a cópia do dado em diferentes lugares, permitindo disponibilidade em caso de falhas de nós ou regiões e faz parte da base para consistência eventual, failover e recuperação.

## Modelos de Replicação

### Primary / Replica

Um dos modelos de replicação é que o chamamos de primary / replica ou leader / follower. Este modelo consiste em ter um banco de dados (nó) que é o líder e receberá todas as operações de escrita e garantirá que este dado seja replicado as réplicas / followers. Muito utilizado em arquiteturas que tem alto volume de leitura, onde a leitura dos dados são direcionadas as réplicas e o líder é encarregado de receber as operações de escrita.

Ponto de atenção para este modelo é que o leader ele se toruna um único ponto de falha, até que um follower seja promovido a leader e passe a receber as operações de escrita novamente.

```mermaid
flowchart LR
    C1["Cliente"] -->|escrita| L[("Líder")]
    L -->|replica| F1[("Réplica 1")]
    L -->|replica| F2[("Réplica 2")]
    C2["Cliente"] -->|leitura| F1
    C2 -->|leitura| F2
```

### Primary / Primary

O modelo primary / primary representa um modelo onde vários nós podem receber escritas e replicar aos demais nós. Isso permite escalabilidade horizontal nas operações de escrita e evitar um único ponto de falha na arquitetura. Todos os nós recebem escrita, portanto, em caso de falha do nó de escrita, eu não deixo de operar.

Trade-off aqui é políticas de ordenação, como vários bancos recebem escrita e fazem réplica, eu preciso garantir a ordenação destes dados através de políticas como:

- Posso usar timestamps
- Last Write Wins (a última escrita sempre é a que prevalece)
- Resolução de conflitos

```mermaid
flowchart LR
    A["Cliente A"] -->|escrita| N1[("Nó 1")]
    B["Cliente B"] -->|escrita| N2[("Nó 2")]
    N1 <-->|replicação| N2
```

## Estratégias de Replicação

### Replicação Total

A replicação total consiste em literalmente ter a cópia de todos os meus dados em todos os nós de banco de dados. Isso permite que qualquer nó consiga atender uma solicitação do cliente a qualquer momento, no entanto, exige um custo maior de armazenamento e latência.

```mermaid
flowchart LR
    C["Cliente"] --> N1[("Nó 1")]
    C --> N2[("Nó 2")]
    C --> N3[("Nó 3")]
    N1 --- D1["Dados: A, B, C"]
    N2 --- D2["Dados: A, B, C"]
    N3 --- D3["Dados: A, B, C"]
```

### Replicação Parcial

A replicação parcial consiste em dividir a réplica dos dados entre os nós, por exemplo, imagine que tenhamos 03 nós, eu poderia replicar os dados do cliente A entre o nó 1 e 3 e o dado do cliente B entre o nó 2 e 3. Essa estratégia vai me exigir um modelo de roteamento / sharding, a fim de que consigamos encontrar o dado de forma efetiva. É um modelo que tem menor custo, considerando que meu armazenamento será menor.

```mermaid
flowchart LR
    N1[("Nó 1: cliente A")]
    N2[("Nó 2: cliente B")]
    N3[("Nó 3: clientes A e B")]
    N1 --- N3
    N2 --- N3
```

### Replicação Síncrona

A replicação síncrona consiste em garantir maior consistência e confiabilidade do meu dado. Uma replicação síncrona garante a escrita do dados em todas as réplicas do banco, ou seja, a confirmação de uma operação ao cliente só será confirmado quando todas as réplica confirmarem a escrita do dado.

Bancos que fazem replicação síncrona fazem parte do ACID, dando forte consistência e atomicidade, pagando isso com maior latência.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant P as Primary
    participant R1 as Réplica 1
    participant R2 as Réplica 2
    C->>P: escrita
    P->>R1: replica
    P->>R2: replica
    R1-->>P: confirma
    R2-->>P: confirma
    P-->>C: confirmação
```

### Replicação Assíncrona

A replicação assíncrona representa o modelo de replicação onde a confirmação ao cliente é dada quando uma única réplica confirma a escrita do dado. A replicação acontece posteriormente, sem que o cliente precise esperar pela confirmação de todas as réplicas.

Isso consiste em bancos BASE, com baixa latência, no entanto, apresentará consistência eventual, ou seja, por um curto período de tempo a leitura do dado pode ser inconsistente, pode não existir ou estar desatualizada.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant P as Primary
    participant R1 as Réplica 1
    participant R2 as Réplica 2
    C->>P: escrita
    P-->>C: confirmação
    P-)R1: replica
    P-)R2: replica
```

### Replicação Semi-Síncrona

A replicação semi-síncrone é o meio do caminho entre a síncrona e assíncrona, ela consiste em ter pelo menos o dado replicado em um quórum de réplicas (primary + 1 ou 2 réplicas, por exempĺo) e as demais réplicas são atualizadas de forma assíncrona. Não é o idealmente de forte consistência, mas tenta combinar algo entre uma consistência mais forte do que a assíncrona, entregando ainda assim uma baixa latência.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant P as Primary
    participant R1 as Réplica 1 (quórum)
    participant R2 as Réplica 2 (assíncrona)
    C->>P: escrita
    P->>R1: replica
    R1-->>P: confirma
    P-->>C: confirmação
    P-)R2: replica
```

### Replicação por Logs

A replicação por logs utiliza o WAL (Write Ahead Logs) para que a operação seja replicada em todos os nós da base de dados. É mais eficiênte em termos de throughput, pois não efetua a operação de fato em todas as réplicas, mas sim replica o log que foi escrito.

```mermaid
flowchart LR
    C["Cliente"] -->|escrita| P[("Primary")]
    P --> W["WAL"]
    W -->|envia log| R1[("Réplica 1")]
    W -->|envia log| R2[("Réplica 2")]
```

## Event-Carried State Transfer

Este pattern de replicação consiste em replicar o dado de um domínio central, que é dono da entidade, para outros domínios secundários, para que eles mantenham uma cópia do dado em seu banco de dados local, a fim de que o domínio secundário não precise ficar consultando o domínio primário.

Pense por exemplo no gov.br, que contém os dados da população brasileira. Agora imagine que o João atualize seu dado no gov.br. O Event-Carried State Transfer é o pattern que captura esta atualização, posta ela num tópico e os domínios secundários bebem desta atualização e salvam em seu banco de dados local. Seguindo este exemplo, o endereço do João poderia ser atualizado nos sistemas internos do SUS, enquanto o dono de fato deste dado é o gov.br, por exemplo.

```mermaid
flowchart LR
    G["gov.br (dono do dado)"] -->|evento: endereço atualizado| T{{"Tópico"}}
    T --> S1["SUS"]
    T --> S2["Outro domínio"]
```

## Change-Data Cpatures (CDC)

Outra estratégia de replicação de dados é o CDC (change data capture), que consiste em monitorar as operações de INSERT, UPDATE e DELETE de um banco de dados e publicar isso num tópico de eventos. Com isso, podemos capturar cada transação e levar para outro local, que seja:

- Outro banco de dados, inclusive bancos diferentes (de PostgreSQL para SQL Server)
- Filas como RabbitMQ, SQS
- Tópicos de eventos como Kafka ou SNS

```mermaid
flowchart LR
    DB[("Banco de origem")] -->|INSERT / UPDATE / DELETE| CDC["CDC"]
    CDC --> K{{"Kafka / SNS"}}
    CDC --> Q["RabbitMQ / SQS"]
    CDC --> D[("Outro banco")]
```

## CRDT's - Conflict Free Replicated Data Types

CRDT's é um conjunto de algoritmos que ajudam a resolver conflitos de escrita em bases, utilizado por exemplo em escritas em bancos de dados com estratégia de replicação primary / primary, onde vários nós podem receber a escrita. Então imagine que o endereço do João esteja sendo atualizado em dois nós diferentes e quando eles forem replicados, precisaremos entender qual é o dado correto a ser persistido. O CRDT ajuda a resolver este tipo de situação.

```mermaid
flowchart LR
    N1["Nó 1: endereço X"] --> M["Merge CRDT"]
    N2["Nó 2: endereço Y"] --> M
    M --> R[("Dado final convergido")]
```

