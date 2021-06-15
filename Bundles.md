## Obtém os dados de um número (_bundle_of_documents_)

Os metadados retornados estarão codificados em JSON e todas as marcações de formatação
serão removidas.

`GET /bundles/{bundle}`

### Parâmetros

| Nome   | Tipo   | Contexto | Descrição                                                 |
|--------|--------|----------|-----------------------------------------------------------|
| accept | string | header   | É opcional. O único valor suportado é `application/json`. | 

### Exemplos

Shell

```bash
curl \
  -H "Accept: application/json" \
  https://kernel.scielo.br/bundles/0103-636X-2012-v26-n42a
```

### Resposta

`Status: 200 OK`

```json

{

    "_id": "0103-636X-2012-v26-n42a",
    "id": "0103-636X-2012-v26-n42a",
    "created": "2020-08-09T07:31:24.483251Z",
    "updated": "2020-11-25T18:51:05.144690Z",
    "items": [
        {
            "id": "T8zCwMPTXy5LKHF48HXPbJk",
            "order": "00001"
        },
        {
            "id": "XFCgPfghSF9fK9LqVyqNLtQ",
            "order": "00002"
        },
        {
            "id": "pGTZqssRcKd5ZSt9pRGkXvD",
            "order": "00013"
        },
        {
            "id": "DGFDG8ffWwJNbWJ6DR4nGdN",
            "order": "00011"
        },
        {
            "id": "k65TRyPZyv8cWF39mbGB7cP",
            "order": "00008"
        },
        {
            "id": "qgzsCvvGdjSp54nsS3C6TxB",
            "order": "00012"
        },
        {
            "id": "Rn5smQKQgnSpRfFtV5tSFvL",
            "order": "00004"
        },
        {
            "id": "YWWXG6HXfjPPWHG7Tz6Rt5k",
            "order": "00009"
        },
        {
            "id": "zXR9hStSqyLHW3Svdy8Fy4n",
            "order": "00003"
        },
        {
            "id": "tXKmPDGYXxbkFxm3ctmcpZB",
            "order": "00014"
        },
        {
            "id": "cGw53mS9DvNvQ97pwJNMGLH",
            "order": "00005"
        },
        {
            "id": "hrkNwvkkdMs3jZPBDTF4jyL",
            "order": "00017"
        },
        {
            "id": "XGybJGHPFsKCfYkTtG3bphz",
            "order": "00018"
        },
        {
            "id": "ncgfSfjMNr9BwX9MbD8gWFN",
            "order": "00016"
        },
        {
            "id": "Q3GnCLcGjP665NnYwLSNJ6J",
            "order": "00006"
        },
        {
            "id": "N5v53JXy9dnbxFrKVDcVNHq",
            "order": "00015"
        },
        {
            "id": "ftpZPwSJnRMF7CW9xXgPpDd",
            "order": "00007"
        },
        {
            "id": "NX47s8fYzZGmzpcvjGMcj6g",
            "order": "00010"
        }
    ],
    "metadata": {
        "publication_months": {
            "range": [
                4,
                4
            ]
        },
        "publication_year": "2012",
        "volume": "26",
        "number": "42a",
        "pid": "0103-636X20120001"
    }

}

```

### Recurso não encontrado

`Status: 404 Not Found`