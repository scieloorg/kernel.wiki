# Endpoints

## /journal

### GET
Lista todos os periódicos na base

#### Filtros via querystring:
*TODO*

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
            "next": "/journal?page=2"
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
```json
{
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
            "next": "/journal?page=2"
        }
    },
    "objects": [
        {
            "id": "0034-8910",
            "timestamp": "2018-08-05T23:02:29.392990Z"
        },
        {
            "id": "0034-1234",
            "timestamp": "2018-08-11T20:20:20.392990Z"
        },
        {
            "id": "1234-8910",
            "timestamp": "2018-08-11T20:20:20.392990Z"
        }
    ]
}
```


## /journal/:journal-id

### GET
Retorna um journal com id igual ao valor de `:journal-id`:

#### Filtros via querystring:
*TODO*

#### Saída:
*TODO*
