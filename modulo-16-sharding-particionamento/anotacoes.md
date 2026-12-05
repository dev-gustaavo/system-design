# Sharding e Particionamento

A estratégia de sharding representa quebrar um conjunto grande de dados em partes menores. Cada uma dessas partes menores se chamam sharding ou partições.

Cada sharding representa uma fração do todo deste dado. O uso deste pattern representa mais segurança para minha arquitetura, uma vez que nem todos os dados estão num mesmo local.

A separação de sharding deve ter um conceito lógico. Por exemplo, vou separar o cadastro de meus clientes por UF. Então cada UF pode representar um sharding específico. Geralmente a separação vem junto de um algorítimo de distribuição, para que não sobrecarreguemos um único banco/sharding.

## Topologias

Dentro do conceito de sharding existe o conceito de topologias. Uma topologia representa com o que aplicaremos o conceito de sharding, por exemplo:

- Segregação de dados: particionamento por cliente, domínio ou criticidade
- Segregação computacional: particionmento por carga ou tipo de processamento

No fim, podemos misturar essas estratégias e sempre lembrando que cada uma resolve um problema diferente, não existe bala de prata.

### Sharding de Dados

É o conceito mais comum e utilizado em arquitetura. Ele define o que será armazenado e o como, podendo aplicar sharding de banco de dados, sharding de tabelas ou entre servidores diferentes. Permite isolamento de segurança e compliance, é bastante utilizado para estratégias de performance também.

```mermaid
flowchart TD
    A[Cadastro de clientes<br/>todos os dados] --> B{Chave de sharding<br/>UF do cliente}
    B -->|SP| C[(Shard SP)]
    B -->|RJ| D[(Shard RJ)]
    B -->|MG| E[(Shard MG)]
```

Cada shard guarda só uma fração dos dados. A chave (aqui, a UF) decide para qual shard o registro vai.

#### Sharding de tabelas

Aqui a mesma tabela é dividida em várias tabelas menores dentro de um mesmo banco. A aplicação escolhe a tabela pela chave, por exemplo o `id` do cliente módulo 2.

```mermaid
flowchart TD
    A[Aplicação] --> B{Regra<br/>id_cliente % 2}
    subgraph DB [Banco de dados]
        B -->|resto 0| C[(clientes_0<br/>ids pares)]
        B -->|resto 1| D[(clientes_1<br/>ids ímpares)]
    end
```

Cada tabela tem só parte das linhas, então índices e escritas ficam menores. Tudo continua no mesmo banco, por isso não há ganho de isolamento de servidor.

### Sharding Computacional

O sharding computacional representa o isolamento de todo o workload em shardings diferentes. Ele é usado para minimizar e otimizar a carga computacional que eventualmente esteja acontecendo numa aplicação. Ele de fato representa separar a aplicação, banco, filas, tópicos, etc em partes menores.

Como um exemplo podemos pensar numa aplicação que processa 3 tipos de carga de trabalho. Dentre essas 3 cargas, 1 delas é uma operação pesada e onera as outras 2. Uma estratégia é fazer sharding desta operação, separando totalmente essa carga de trabalho em partes menores, visando otimizar a performance e eficiência da aplicação.

```mermaid
flowchart LR
    subgraph ANTES [Antes: uma aplicação, uma fila]
        direction TB
        F1[Fila única] --> W1[Worker<br/>cargas A, B e C]
    end
    subgraph DEPOIS [Depois: carga pesada isolada]
        direction TB
        F2[Fila leve<br/>cargas A e B] --> W2[Worker leve<br/>A e B]
        F3[Fila pesada<br/>carga C] --> W3[Worker pesado<br/>carga C]
    end
    ANTES ~~~ DEPOIS
```

A carga C (pesada) ganha fila e workers próprios. Ela para de disputar CPU, memória e banco com as cargas A e B, que seguem rápidas.

---

## Escalabilidade e Performance

Observando os exemplos acima, podemos ver que a estratégia de sharding ela traz consigo performance a escalabilidade. Numa aplicação, a parte mais difícil de lidar são os dados e eles são a parte mais importante da nossa aplicação. Agora vamos pensar numa aplicação que usa um único banco de dados e está sofrendo lock na tabela de clientes e analisando observamos que a maioria das consultas vem de clientes da região sudeste. Esse problema acaba onerando clientes da região norte na consulta de seus dados, se aplicarmos o sharding, podemos isolar a região sudeste num sharding específico e os demais clientes em outro sharding. Inevitavelmente isso ajudará na performance da aplicação.

Este é só um exemplo, mas caberia em outros casos também. Com isso, o que podemos observar no uso de sharding:

- Eu consigo aumentar a capacidade do meu banco, sem ter que alterar o modelo original de dados
- Conseguimos ter uma expansão linear, adicionando sharding conforme a demanda
- Incrementa disponibilidade
- Incrementa resiliência, dado que se um shard falhar os outros continuam operando
- Apoia em problemas como connection pools, segregando cada réplica de aplicação em sharding

## Sharding Keys e Hot Partitions

### Sharding Key

Uma sharding key representa a chave de particionamento. Ela é a primeira coisa que precisamos definir quando vamos utilizar a estratégia de sharding.

Ela precisa ser algo que permita uma distribuição homogênea entre vários shardings. Por exemplo: id de cliente, resto de uma divisão, datas, regiões. Não existe uma única resposta para o sharding key, tudo vai depender da estratégia da aplicação. Importante saber que, a má escolha de uma sharding key pode resultar em uma hot partition.

Tabela `clientes` com 3 shards. Abaixo, três chaves possíveis e o resultado de cada uma.

| Sharding key | Como distribui | Resultado |
|---|---|---|
| `id_cliente % 3` | ids sequenciais caem em shards diferentes | Boa distribuição |
| `UF` | SP concentra muitos clientes | Distribuição desigual |
| `data_cadastro` (mês) | todo cliente novo cai no shard do mês atual | Escritas concentradas, risco de hot partition |

```mermaid
flowchart LR
    subgraph BOA [Chave: id_cliente % 3]
        direction TB
        I1[ids 1, 4, 7...] --> S1[(Shard 0)]
        I2[ids 2, 5, 8...] --> S2[(Shard 1)]
        I3[ids 3, 6, 9...] --> S3[(Shard 2)]
    end
    subgraph RUIM [Chave: data_cadastro]
        direction TB
        N1[Cadastros de dezembro] --> T1[(Shard dez)]
        N2[Cadastros de novembro] --> T2[(Shard nov)]
    end
```

Na chave `data_cadastro`, o shard de dezembro recebe todas as escritas novas, enquanto o de novembro quase não recebe nada.

### Hot Partition

A hot partition é o resultado da má escolha de uma sharding key. Se eu tenho em meu sistema clientes que representam o uso intensivo de 50% da minha aplicação e eu coloco eles dentro do mesmo sharding, esta partição será a hot partition, ficando altamente utilizada, enquanto os demais shardings ficarão extremamente subutilizados.

Três shards. Os clientes corporativos, responsáveis por 50% do uso, foram colocados no mesmo shard pela chave `tipo_cliente`.

```mermaid
flowchart TD
    A[Aplicação] --> R{Chave: tipo_cliente}
    R -->|corporativo| S1[(Shard 1<br/>50% da carga)]
    R -->|pequeno| S2[(Shard 2<br/>25% da carga)]
    R -->|pessoa física| S3[(Shard 3<br/>25% da carga)]
    S1 -.-> X[Hot partition:<br/>CPU e banco no limite]
    X --- F[🔥]
    style S1 fill:#d32f2f,stroke:#7f0000,color:#ffffff
    style F fill:none,stroke:none,font-size:28px
```

O shard 1 fica sobrecarregado e vira o gargalo, mesmo com os outros dois ociosos. Para resolver, trocar a chave por algo que espalhe a carga, como `id_cliente`, ou dividir os clientes corporativos entre vários shards.

### Sharding de Tabelas

Dentro de um database, como PostgreSQL, MySQL, etc, podemos criar o particionamento de uma tabela específica. É o nível mais básico de particionamento. Abaixo alguns exemplos, usando PostgreSQL:

A tabela `clientes` é criada como tabela particionada por lista (`PARTITION BY LIST`) na coluna `uf`. Cada UF vira uma partição física própria, e a partição `DEFAULT` recebe as UFs sem partição específica.

```sql
-- Tabela pai: define a estrutura e a chave de particionamento
CREATE TABLE clientes (
    id         bigint GENERATED ALWAYS AS IDENTITY,
    nome       varchar(120) NOT NULL,
    uf         char(2)      NOT NULL,
    criado_em  timestamptz  NOT NULL DEFAULT now(),
    PRIMARY KEY (id, uf)  -- a PK precisa conter a coluna de partição
) PARTITION BY LIST (uf);

-- Partições: uma por UF
CREATE TABLE clientes_sp PARTITION OF clientes FOR VALUES IN ('SP');
CREATE TABLE clientes_rj PARTITION OF clientes FOR VALUES IN ('RJ');
CREATE TABLE clientes_mg PARTITION OF clientes FOR VALUES IN ('MG');

-- Partição default: qualquer outra UF
CREATE TABLE clientes_outros PARTITION OF clientes DEFAULT;
```

A aplicação continua inserindo e consultando na tabela `clientes`. O PostgreSQL roteia cada linha para a partição certa pela coluna `uf`:

```sql
INSERT INTO clientes (nome, uf) VALUES ('Ana', 'SP'), ('Bruno', 'RJ');

-- Filtro por UF: o plano lê só a partição clientes_sp (partition pruning)
EXPLAIN SELECT * FROM clientes WHERE uf = 'SP';
```

Na prática, consultas com `WHERE uf = ...` leem só uma partição, e um `DROP` ou `TRUNCATE` numa partição não afeta as outras.

## Sharding por Hashing

O Sharding por Hashing representa que pegaremos nossa sharding key e aplicaremos um algorítimo de hash em cima dela, aplicando uma divisão modular pelo número de shardings existentes, ou seja, pegando o resto da divisão pelo número de shardings e então chegaremos no shard desejado.

Por exemplo:

Em vez de agrupar por UF, o hash espalha os clientes entre os shards. Aplicamos MD5 no nome do cliente, convertemos o resultado para inteiro e tiramos o resto da divisão pelo número de shards.

```python
import hashlib

NUM_SHARDS = 3

def shard_para_cliente(nome: str) -> int:
    digest = hashlib.md5(nome.encode("utf-8")).hexdigest()  # 32 caracteres hexadecimais
    return int(digest, 16) % NUM_SHARDS                      # resto da divisão = shard

for nome in ["Ana", "Bruno", "Carla", "Diego", "Eduarda", "Fábio"]:
    print(nome, "-> shard", shard_para_cliente(nome))
```

Saída real ao executar o código:

```
Ana -> shard 2
Bruno -> shard 2
Carla -> shard 2
Diego -> shard 1
Eduarda -> shard 2
Fábio -> shard 2
```

Nesta amostra de 6 nomes, 5 caíram no shard 2. Isso não significa que o hash é ruim: com poucos dados a distribuição varia muito. Com milhões de clientes, o MD5 tende a espalhar a carga de forma próxima do uniforme.

Pontos de atenção:

- O mesmo nome sempre cai no mesmo shard, então a busca por nome sabe onde ir sem consultar todos os shards.
- Se o nome mudar, o hash muda e o cliente fica no shard errado. Por isso o nome não é uma boa sharding key; um identificador estável, como `id_cliente`, costuma ser melhor.
- Trocar `NUM_SHARDS` de 3 para 4 remapeia a maioria das chaves. Caso for necessário aumentar ou diminuir o número de shard, obrigatóriamente teremos que redistribuir os dados de todos os shards. Esse problema é o motivo do consistent hashing.

## Sharding por Hashing Consistente

O uso de sharding por hashing pode ocasionar, caso novos shardings sejam adicionados, a inconsistência de dados, dado que estamos utilizando a divisão modular para decidir qual é o sharding do dado. Ou seja, se tenho 3 shardings, a sobra da divisão será X e se eu tiver 4 shardings, a sobra da divisão será Y. Por este motivo, nasceu o Hashing Consistente.

O hashing consistente usa o mesmo algorítimo de hashing para definir intervalos entre meus shards e para definir qual shard o dado será levado. Trabalhamos isso dentro do que chamamos de Hash Ring, que lemos no sentido horário.

Isso quer dizer que, dentro de um conjunto de 3 shards, entre o shard 1 e 2 eu tenho um intervalo de 0 a 1000, do shard 2 ao 3 eu tenho intervalo de 1001 a 2000. Quando calcularmos o hash do dado, ele será distribuído para o shard de acordo com este intervalo. Se o cálculo do hash do dado for 1534, sabemos que ele sempre estará no shard 3. Quando adicionamos um novo shard, esse intervalo também será utilizado para alocar o novo shard, então a redistribuição do dado será menor, acontecerá apenas entre o intervalo em que o shard foi adicionado e não por todo ecossitema de shards.

No exemplo anterior, o shard era `md5 % NUM_SHARDS`. Ao mudar de 3 para 4 shards, a maioria dos clientes muda de shard. No hashing consistente, shards e clientes são posicionados num anel de hash. Cada cliente vai para o primeiro shard encontrado no sentido horário. Ao adicionar um shard, só os clientes entre ele e o shard anterior no anel mudam de lugar.

```mermaid
flowchart LR
    C1((Carla<br/>22°)) --> S3((shard-3 novo<br/>32°))
    S3 --> S0((shard-0<br/>83°))
    S0 --> D1((Diego<br/>112°))
    D1 --> S2((shard-2<br/>155°))
    S2 --> E1((Eduarda<br/>164°))
    E1 --> A1((Ana<br/>218°))
    A1 --> B1((Bruno<br/>218°))
    B1 --> S1((shard-1<br/>294°))
    S1 --> F1((Fábio<br/>320°))
    F1 --> C1
    style S0 fill:#1e88e5,color:#ffffff
    style S1 fill:#43a047,color:#ffffff
    style S2 fill:#fb8c00,color:#ffffff
    style S3 fill:#8e24aa,color:#ffffff,stroke-dasharray:5 5
```

```python
import bisect
import hashlib

def h(valor: str) -> int:
    return int(hashlib.md5(valor.encode("utf-8")).hexdigest(), 16)

def montar_anel(shards: list[int]) -> list[tuple[int, int]]:
    # Cada shard ocupa uma posição no anel, ordenada pelo hash
    return sorted((h(f"shard-{s}"), s) for s in shards)

def shard_para_cliente(anel, nome: str) -> int:
    posicoes = [pos for pos, _ in anel]
    i = bisect.bisect(posicoes, h(nome)) % len(anel)  # primeiro shard depois do cliente
    return anel[i][1]

nomes = ["Ana", "Bruno", "Carla", "Diego", "Eduarda", "Fábio"]
anel3 = montar_anel([0, 1, 2])
anel4 = montar_anel([0, 1, 2, 3])  # adicionamos o shard 3

print("nome     | mod 3 -> mod 4 | anel 3 -> anel 4")
for nome in nomes:
    mod3 = h(nome) % 3
    mod4 = h(nome) % 4
    print(f"{nome:8} | {mod3} -> {mod4}        | {shard_para_cliente(anel3, nome)} -> {shard_para_cliente(anel4, nome)}")
```

Saída real ao executar o código:

```
nome     | mod 3 -> mod 4 | anel 3 -> anel 4
Ana      | 2 -> 3        | 1 -> 1
Bruno    | 2 -> 2        | 1 -> 1
Carla    | 2 -> 3        | 0 -> 3
Diego    | 1 -> 0        | 2 -> 2
Eduarda  | 2 -> 2        | 1 -> 1
Fábio    | 2 -> 2        | 0 -> 3
```

Com módulo, 3 de 6 clientes mudaram de shard (Ana, Carla e Diego). Com o anel, 2 de 6 mudaram (Carla e Fábio), e ambos foram para o shard novo (3). Os outros continuam no mesmo shard.

Pontos de atenção:

- Esta amostra usa um ponto por shard, então a distribuição fica irregular. Na prática, cada shard recebe vários pontos no anel (nós virtuais), o que equilibra a carga.
- Com 6 nomes o resultado é pequeno. A diferença aparece mais com muitos clientes: ao adicionar um shard, o anel move aproximadamente `1/(N+1)` das chaves (só as que vão para o shard novo), enquanto o módulo redistribui a maioria delas.

## Sharding por Gestão de Chaves

Uma outra alternativa para fazer gestão das sharding keys é usar um serviço externo que, dado um cliente ou identificador, ele consulta qual é o shard num outro banco de dados. Essa estratégia é chamda de Directory Mapping. Não é uma estratégia tão utilizada, mas ainda sim é utilizada para alguns cenários

Aqui não existe uma fórmula para descobrir o shard. Uma tabela de mapeamento (diretório de chaves) guarda, para cada chave, o shard onde ela está. Antes de cada acesso, a aplicação consulta esse diretório.

Tabela de mapeamento (exemplo):

| id_cliente | shard |
|---|---|
| 1001 | shard-A |
| 1002 | shard-C |
| 1003 | shard-A |
| 1004 | shard-B |

```mermaid
flowchart TD
    APP[Aplicação] --> DIR[(Diretório de chaves<br/>id_cliente → shard)]
    DIR -->|id 1001, 1003| SA[(Shard A)]
    DIR -->|id 1004| SB[(Shard B)]
    DIR -->|id 1002| SC[(Shard C)]
```

Vantagens:

- Controle total: dá para mover um cliente de shard sem mudar nenhuma fórmula, só atualizando a linha no diretório.
- Balanceamento manual: clientes grandes podem ficar sozinhos em um shard, evitando hot partition.

Desvantagens:

- O diretório vira ponto único de falha e de gargalo. Ele precisa de alta disponibilidade e cache.
- Cada acesso faz uma consulta extra antes de chegar ao dado.

## Shuffle Sharding

Shuffle sharding é uma estratégia avançada de aplicar maior resiliência em uma arquitetura que contém sharding. Essa estratégia trabalha com a replicação do dado de um sharding em outro, dando maior resiliência na minha aplicação.

Caso um shard falhe, eu consigo apontar minha aplicação para outro, a fim de que ele mantenha a aplicação rodando. Essa replicação pode acontecer de forma síncrona, dando consistência forte ou assíncrona, desde que a aplicação comporte consistência eventual.

No shuffle sharding, cada cliente recebe um subconjunto aleatório de shards, e não um shard fixo. Com 4 shards e 2 por cliente, cada cliente usa um par diferente, e quase nenhum par é igual ao de outro cliente.

Atribuição de exemplo:

| Cliente | Shards |
|---|---|
| A | 1, 2 |
| B | 2, 3 |
| C | 3, 4 |
| D | 1, 4 |

Cenário: os shards 1 e 2 caem ao mesmo tempo.

```mermaid
flowchart LR
    subgraph CLIENTES
        A[Cliente A<br/>shards 1 e 2]
        B[Cliente B<br/>shards 2 e 3]
        C[Cliente C<br/>shards 3 e 4]
        D[Cliente D<br/>shards 1 e 4]
    end
    subgraph SHARDS
        S1[(Shard 1<br/>fora)]
        S2[(Shard 2<br/>fora)]
        S3[(Shard 3)]
        S4[(Shard 4)]
    end
    A --> S1
    A --> S2
    B --> S2
    B --> S3
    C --> S3
    C --> S4
    D --> S1
    D --> S4
    style S1 fill:#d32f2f,color:#ffffff
    style S2 fill:#d32f2f,color:#ffffff
    style A fill:#d32f2f,color:#ffffff
```

Só o cliente A fica indisponível, porque perdeu todos os seus shards. B perde um shard e segue com o 3. C e D não são afetados.

Pontos de atenção:

- A falha de um shard é isolada para os clientes que dependem dele, e o cliente só cai se todos os seus shards caírem.
- O número de combinações cresce rápido: com 8 shards e 2 por cliente, são `C(8,2) = 28` pares possíveis.
- A escolha dos shards de cada cliente precisa ser estável e registrada, para o cliente sempre acessar os mesmos shards.
