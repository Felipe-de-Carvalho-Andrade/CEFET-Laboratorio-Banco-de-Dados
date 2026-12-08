# Aula 12 — Consultas sobre uma base de benchmark (DS2)

A aula usa o schema do [**DVD Store Test Suite (DS2)**](https://github.com/dvdstore/ds21), um gerador de dados e banco de benchmark de terceiros (licença GPL) mantido pela comunidade — não incluído neste repositório, só o script de consultas que eu escrevi em cima dele. Para reproduzir localmente, é preciso baixar o DS2 oficial e carregar o schema/dados (`products`, `customers`, `inventory`, `orderlines`, `cust_hist`) antes de rodar `queries.sql`.

## Arquivos

- `queries.sql`: consultas e funções (`total_produtos_categoria`, view `verifica_integridade`) sobre o schema do DS2.

Enunciado: [`enunciados/aula-12.pdf`](../enunciados/aula-12.pdf).
