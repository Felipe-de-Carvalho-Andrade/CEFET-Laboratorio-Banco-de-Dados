# Laboratório de Banco de Dados — CEFET-MG

Scripts SQL e diagramas das aulas práticas de Banco de Dados (CEFET-MG), em PostgreSQL/PL-pgSQL. Cada aula modela um domínio diferente (navios, rede social, estoque, treinamento, ateliê, congresso científico, entre outros) e implementa esse modelo com DDL, dados de exemplo e consultas.

Não há aula 13 no repositório — não houve conteúdo registrado para essa aula.

## Stack

SQL, PL/pgSQL, PostgreSQL. O script da aula 15 usa `dblink` para conectar bancos diferentes.

## Estrutura

Cada `aula-NN/` segue o mesmo padrão de nomes:

- `schema.sql` — criação das tabelas (quando a aula introduz um banco novo).
- `queries.sql` — consultas e funções sobre o banco daquela aula.
- `diagrama/` — diagrama ER (fonte `.dia` e exportação em imagem), quando a aula trabalhou modelagem.

Quando esse padrão não se aplica (reaproveitamento de schema, dependência de outra aula), isso está explicado na tabela abaixo e na seção "Como rodar". A única exceção com README próprio é a [`aula-12/`](aula-12/), que depende de um schema externo de terceiros — detalhe de reprodução longo demais para uma linha de tabela.

| Aula | Tema | Conteúdo |
|---|---|---|
| [02](aula-02/) | Modelagem conceitual | Diagrama ER, sem SQL |
| [03](aula-03/) | Controle de navios | Schema + diagrama |
| [04](aula-04/) | Rede social | Schema + consultas |
| [05](aula-05/) | Estoque / fornecimento | Schema + consultas |
| [06](aula-06/) | Treinamento de empregados | Schema + consultas |
| [07](aula-07/) | Ateliê de costura | Schema + consultas |
| [08](aula-08/) | Bandas e músicos (EMI) | Schema + consultas + diagrama |
| [09](aula-09/) | Livraria universitária | Schema + consultas |
| [10](aula-10/) | Livraria universitária (cont.) | Mesmo schema da aula 09, novas consultas |
| [11](aula-11/) | Livraria universitária (cont.) | Mesmo schema da aula 09, novas consultas |
| [12](aula-12/) | Consultas sobre base de benchmark (DS2) | Consultas sobre schema de terceiros, não versionado |
| [14](aula-14/) | Congresso científico | Schema + consultas |
| [15](aula-15/) | Laboratório de dblink | Consultas remotas sobre as bases das aulas 07 e 09–11 (em dupla) |
| [16](aula-16/) | Jobs e triggers | Schema + trigger de validação (em dupla) |

Enunciados de cada aula: [`enunciados/`](enunciados/).

## Como rodar

Os scripts assumem uma instância local de PostgreSQL. Para uma aula com `schema.sql`:

```bash
psql -U postgres -d nome_do_banco -f aula-NN/schema.sql
psql -U postgres -d nome_do_banco -f aula-NN/queries.sql
```

A aula 12 depende do schema do [DS2](https://github.com/dvdstore/ds21) (ver [`aula-12/README.md`](aula-12/README.md)); as aulas 09–11 compartilham o mesmo `schema.sql`; a aula 15 depende dos bancos das aulas 07 e 09 já criados. Os detalhes de cada caso estão no README da respectiva aula.

## Autoria

Felipe de Carvalho Andrade.
