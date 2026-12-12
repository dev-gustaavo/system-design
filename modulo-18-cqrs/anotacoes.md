# CQRS (Command Query Responsability Segregation)

O CQRS é um padrão arquitetural que visa separar as responsabilidade de escrita e leitura em um banco de dados. Na medida em que um sistema vai crescendo, tanto as operações de escrita, quanto as operações de leitura começam a se tornar um gargalo, a depender do produto que estamos trabalhando. O CQRS vem justamente para apoiar a resolver este tipo de problema, aplicando o padrão de separar em bancos diferentes (ou no mesmo banco) as operações de escrita e leitura.

## Modelos de Domínio no Contexto do CQRS

**Modelo de Comando: ** representa operações de escrita no banco, aplicando regras de negócio, lógicas, etc.
**Modelo de Consulta ** representa operações de leitura no banco, aplicando índices, view, documentos, etc.

## Views Materializadas em CQRS

Uma view, representa a forma mais simples do CQRS. Em um banco de dados com relacionamento forte, nós temos diversas tabelas com relacionamento e na medida em que ele cresce, começamos a crirar queries complexas, com vários JOINs.

A view otimiza e reúne tudo isso. Uma view basicmaente é uma outra tabela no banco, que representará uma query complexa, que acomode todos estes dados.

## Read Replcias em CQRS

Outro modelo que temos para aplicar o CQRS, é o modelo de separar as réplicas de escrita e leitura. Isso é bastante parecido com replicação de dados, a ideia é a mesma, mas o que difere é que teremos um banco específico para lidar com as transações de escrita, com dados normalizados, regras e forte consistência e teremos um outro banco de dados que será específico para leitura, podendo os dados serem desnormalizados, aumentando a capacidade da minha arquitetura.

## CQRS em Modelos Distribuídos

O CQRS também pode ser aplicado amplamente em modelos distribuídos de dados, onde temos vários domínios gerando eventos, por exemplo:

- Triagem
- Prescrições
- Exames Laboratoriais
- Exames de Imagem

Cada domínio acima fica responsável por gerar eventos de seus domínios, havendo um consumidor que fará a sincronização deste dados e vai expor em um database específico, focado em consultas.

## Dual Write Pattern

Dual Write é um problema comum que podemos ter quando estamos trabalhando com CQRS, uma vez que eu estou escrevendo dados em dois lugares diferentes e preciso garantir que estas duas escritas tenham acontecido, a fim de ter o dado disponível para leitura.

Imagine o cenário onde eu tenho um banco para escrita e outra para leitura. O banco para leitura recebe o dado através de um tópico kafka. Então eu tenho os seguintes steps:

1. Escrevo no banco otimizado para escrita
2. Publico o evento no tópico kafka para alimentar o banco de leitura

Se escrevermos no banco e não conseguirmos publicar o evento, o dado nunca estará disponível para leitura. Se publicarmos no tópico kafka, mas não conseguirmos escrever no banco, teremos uma inconsistência de dados. Esse é o problema de Dual Write.

Para resolver este tipo de situração, precisamos garantir que as duas operações citadas acima estejam encapsuladas dentro de uma transação indivisível, garantindo que consigamos dar rollback, caso alguma das ações não seja realizada.

## CDC em CQRS

Um outro modelo de se praticar o CQRS poderia ser usando o CDC (Change Data Capture). Nós podemos plugar o debezium numa base de dados, por exemplo, que fica escutando as operações que acontecem em nosso banco e publicar cada evento num tópico kafa, que terá um handler escutando e fazendo as operações de escrita num outro banco otimizado para leitura.

## Transactional Outbox Pattern em CQRS

O Transactional Outbox Pattern é um pattern que nos ajuda a fazer CQRS e também resolver o problema de dual write. Ele consiste em termos uma tabela de outbox, que armazenará os eventos que precisam ser processados e levados para o banco de leitura ou para algum tópico kafka.

Imagine que você vá escrever o cadastro de um cliente. Na mesma transaction, você também escreve na tabela de outbox, que tem um relay, ou seja, um processo que fica de tempo em tempo lendo essa tabela e tomando alguma ação, que pode ser publicar este evento em um tópico kafka ou levando para um banco específico de leitura. É ideal que a tabela de outbox, após o processamento pelo handler, ela limpe o registro.