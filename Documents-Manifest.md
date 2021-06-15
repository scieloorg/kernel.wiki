## Obtém _manifest_ do documento

Obtém metadados presentes no _manifest_ do documento a partir de seu identificador.
Os metadados retornados estarão codificados em JSON e todas as marcações de formatação
serão removidas.

`GET /documents/{doc}/manifest`

### Parâmetros

| Nome   | Tipo   | Contexto | Descrição                                                 |
|--------|--------|----------|-----------------------------------------------------------|
| accept | string | header   | É opcional. O único valor suportado é `application/json`. | 

### Exemplos

Shell

```bash
curl \
  -H "Accept: application/json" \
  https://kernel.scielo.br/documents/JHVKpRBtgd47h5F6YDz6mSm/manifest
```

### Resposta

`Status: 200 OK`

```json

{

    "id": "JHVKpRBtgd47h5F6YDz6mSm",
    "versions": [
        {
            "data": "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/d4141de503286cf25ea2f8dbdc26f09be61e58d4.xml",
            "assets": {
                "1980-4415-bolema-34-67-0719-gf01.tif": [
                    [
                        "2020-08-17T13:24:55.186160Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/ebbbf4fbf42a4358d54e3c6d211d3e4e28d7ad73.tif"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf01.png": [
                    [
                        "2020-08-17T13:24:55.186646Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/43822993fd69b0125c6b56b8d675bb86183d5c16.png"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf01.thumbnail.jpg": [
                    [
                        "2020-08-17T13:24:55.186944Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/646ae1a8a58b5f8b1f3628ba2f112279edf58cba.jpg"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf02.tif": [
                    [
                        "2020-08-17T13:24:55.187377Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/d173f567225ae412b246449782586bc18ad10db5.tif"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf02.png": [
                    [
                        "2020-08-17T13:24:55.187899Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/cdba306a6efbfad3c579899a58ed31df818fc0e3.png"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf02.thumbnail.jpg": [
                    [
                        "2020-08-17T13:24:55.188468Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/10a6d8a7c9eb47aac31fafaef61f701f22e29cfe.jpg"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf03.tif": [
                    [
                        "2020-08-17T13:24:55.188835Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/e54ca1e41d264b97225fc92b657bd38b6554e052.tif"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf03.png": [
                    [
                        "2020-08-17T13:24:55.189268Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/b357d7adad3282cbd4514233e8b8683a33636bb6.png"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf03.thumbnail.jpg": [
                    [
                        "2020-08-17T13:24:55.189796Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/76812300c9a98d5680e0bcdb3ddd4d3e0219bb54.jpg"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf04.tif": [
                    [
                        "2020-08-17T13:24:55.190372Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/18087c9a50de41890b05cce5938d5804bcbdeda6.tif"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf04.png": [
                    [
                        "2020-08-17T13:24:55.191008Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/cc5f274403462581ec89c13986d1fb78f467adc2.png"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf04.thumbnail.jpg": [
                    [
                        "2020-08-17T13:24:55.191447Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/d8786d2df0490ec0b8246360d2e4176e6eb32755.jpg"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf05.tif": [
                    [
                        "2020-08-17T13:24:55.191835Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/e0d0163ef5818029b86a7791b0ced196694ba42b.tif"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf05.png": [
                    [
                        "2020-08-17T13:24:55.192226Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/d995146df3a2564b0f402e1e7a9273457e16be7b.png"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf05.thumbnail.jpg": [
                    [
                        "2020-08-17T13:24:55.192670Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/c800c4cb52f4acc86d6899c6d57d772145e6a242.jpg"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf06.tif": [
                    [
                        "2020-08-17T13:24:55.193081Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/62c28d48214cc0ce1f6cfaee76596da92780ae3c.tif"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf06.png": [
                    [
                        "2020-08-17T13:24:55.193578Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/73eddbd0b6a750132cdab0dd0746fa5f1d197488.png"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf06.thumbnail.jpg": [
                    [
                        "2020-08-17T13:24:55.194019Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/0d963e9d152e15d0a35f96817557af8d4b7a2621.jpg"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf07.tif": [
                    [
                        "2020-08-17T13:24:55.194502Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/87bcd29a4077a1a345c3f4dbc16ef063436c19ce.tif"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf07.png": [
                    [
                        "2020-08-17T13:24:55.194960Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/75427cabd6056f18d4bd1398fd0809455bab442a.png"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf07.thumbnail.jpg": [
                    [
                        "2020-08-17T13:24:55.195439Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/97c3d4fd4f50f4a35341acecd88310fabfc437d7.jpg"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf08.tif": [
                    [
                        "2020-08-17T13:24:55.195968Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/ea045a4e929b4c2a096683c5e42879d78e4299b2.tif"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf08.png": [
                    [
                        "2020-08-17T13:24:55.196458Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/b519a023f200bb550d0dfb4534120916073c9dd2.png"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf08.thumbnail.jpg": [
                    [
                        "2020-08-17T13:24:55.196948Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/53d32962a010de5ab673ab72e6f4300d7767bff0.jpg"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf09.tif": [
                    [
                        "2020-08-17T13:24:55.197549Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/6f365942643ffb80d2c576a764b2051cc3a55e26.tif"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf09.png": [
                    [
                        "2020-08-17T13:24:55.198069Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/b13d37532187bd3050eea85e46e019ae5a01115b.png"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf09.thumbnail.jpg": [
                    [
                        "2020-08-17T13:24:55.198622Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/58a8c56c574fec487fefd00207a8263425627a13.jpg"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf10.tif": [
                    [
                        "2020-08-17T13:24:55.199158Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/b1c7e684ff0b6a69306019446d474193d8222189.tif"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf10.png": [
                    [
                        "2020-08-17T13:24:55.199698Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/d1a378b4d2015a0862378a11dd7c3aba25404a10.png"
                    ]
                ],
                "1980-4415-bolema-34-67-0719-gf10.thumbnail.jpg": [
                    [
                        "2020-08-17T13:24:55.200260Z",
                        "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/776bb14ea1f096c179e0485501488b2a2b3e9b67.jpg"
                    ]
                ]
            },
            "timestamp": "2020-08-17T13:24:55.185393Z",
            "renditions": [
                {
                    "filename": "1980-4415-bolema-34-67-0719.pdf",
                    "data": [
                        {
                            "timestamp": "2020-08-17T13:24:55.464373Z",
                            "url": "https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/713ca95601d43df32a88a3fc24aa101620a3ce51.pdf",
                            "size_bytes": 1225264
                        }
                    ],
                    "mimetype": "application/pdf",
                    "lang": "pt"
                }
            ]
        }
    ],
    "_id": "JHVKpRBtgd47h5F6YDz6mSm"

}

```

### Recurso não encontrado

`Status: 404 Not Found`