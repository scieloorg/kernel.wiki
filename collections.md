## /collections

### GET
Lista todos os collections(?)

#### Filtros via querystring:
- **collection**: acrônimo de coleção
- **since**: data para filtrar documentos com timestamp (maior ou igual que)
- **until**: data para filtrar documentos com timestamp (menor ou igual que)

#### Metadados do conjunto retornando:
```json
...
    "meta": {
        "total": 1234,
        "filters": {
            "since": null,
            "until": null
        },
        "pages": {
            "current": 1,
            "per_page": 1000,
            "total_pages": 2,
            "prev": null,
            "next": "/collections?page=2"
        }
    }
...
```

- **total**: quantidade de objetos retornados;
- **filters**: lista de filtros e valores aplicados;
- **pages**: informações de paginação:
  - **current**: pagina atual;
  - **per_page**: quantidade de registro por página;
  - **total_pages**: quantidade total de páginas;
  - **prev**: URL da página anterior, se correponde. Caso contrario, deve ser `null`;
  - **next**: URL da próxima página, se correponde. Caso contrario, deve ser `null`.

#### Saída:
*TODO*


## /collections/:collection-id

### GET
Retorna collections relacionado com o periódico cujo id igual ao valor de `:collection-id`.

#### Filtros via querystring:
*TODO*

#### Saída:
*TODO*
