## Obtém XML do documento

Os metadados retornados estarão codificados em XML (utf-8).

`GET /journals/{journal}`

### Parâmetros

| Nome   | Tipo   | Contexto | Descrição                                                 |
|--------|--------|----------|-----------------------------------------------------------|
| accept | string | header   | É opcional. O único valor suportado é `application/json`. | 

### Exemplos

Shell

```bash
curl \
  -H "Accept: application/json" \
  https://kernel.scielo.br/journals/0103-636X
```

### Resposta

`Status: 200 OK`

```json
{

    "_id": "0103-636X",
    "id": "0103-636X",
    "created": "2020-08-09T06:48:14.447937Z",
    "updated": "2021-04-16T11:04:52.480900Z",
    "items": [
        {
            "id": "0103-636X-2012-v26-n42a",
            "order": "20121",
            "year": "2012",
            "volume": "26",
            "number": "42a"
        },
        {
            "id": "0103-636X-2012-v26-n42b",
            "order": "20122",
            "year": "2012",
            "volume": "26",
            "number": "42b"
        },
        {
            "id": "0103-636X-2012-v26-n43",
            "order": "20123",
            "year": "2012",
            "volume": "26",
            "number": "43"
        },
        {
            "id": "0103-636X-2012-v26-n44",
            "order": "20124",
            "year": "2012",
            "volume": "26",
            "number": "44"
        },
        {
            "id": "0103-636X-2013-v27-n45",
            "order": "20131",
            "year": "2013",
            "volume": "27",
            "number": "45"
        },
        {
            "id": "0103-636X-2013-v27-n46",
            "order": "20133",
            "year": "2013",
            "volume": "27",
            "number": "46"
        },
        {
            "id": "0103-636X-2013-v27-n47",
            "order": "20134",
            "year": "2013",
            "volume": "27",
            "number": "47"
        },
        {
            "id": "0103-636X-2014-v28-n48",
            "order": "20141",
            "year": "2014",
            "volume": "28",
            "number": "48"
        },
        {
            "id": "0103-636X-2014-v28-n49",
            "order": "20142",
            "year": "2014",
            "volume": "28",
            "number": "49"
        },
        {
            "id": "0103-636X-2014-v28-n50",
            "order": "20143",
            "year": "2014",
            "volume": "28",
            "number": "50"
        },
        {
            "id": "0103-636X-2015-v29-n51",
            "order": "20151",
            "year": "2015",
            "volume": "29",
            "number": "51"
        },
        {
            "id": "0103-636X-2015-v29-n52",
            "order": "20152",
            "year": "2015",
            "volume": "29",
            "number": "52"
        },
        {
            "id": "0103-636X-2015-v29-n53",
            "order": "20153",
            "year": "2015",
            "volume": "29",
            "number": "53"
        },
        {
            "id": "0103-636X-2016-v30-n54",
            "order": "20161",
            "year": "2016",
            "volume": "30",
            "number": "54"
        },
        {
            "id": "0103-636X-2016-v30-n55",
            "order": "20162",
            "year": "2016",
            "volume": "30",
            "number": "55"
        },
        {
            "id": "0103-636X-2016-v30-n56",
            "order": "20163",
            "year": "2016",
            "volume": "30",
            "number": "56"
        },
        {
            "id": "0103-636X-2017-v31-n57",
            "order": "20171",
            "year": "2017",
            "volume": "31",
            "number": "57"
        },
        {
            "id": "0103-636X-2017-v31-n58",
            "order": "20172",
            "year": "2017",
            "volume": "31",
            "number": "58"
        },
        {
            "id": "0103-636X-2017-v31-n59",
            "order": "20173",
            "year": "2017",
            "volume": "31",
            "number": "59"
        },
        {
            "id": "0103-636X-2018-v32-n60",
            "order": "20181",
            "year": "2018",
            "volume": "32",
            "number": "60"
        },
        {
            "id": "0103-636X-2018-v32-n61",
            "order": "20182",
            "year": "2018",
            "volume": "32",
            "number": "61"
        },
        {
            "id": "0103-636X-2018-v32-n62",
            "order": "20183",
            "year": "2018",
            "volume": "32",
            "number": "62"
        },
        {
            "id": "0103-636X-2019-v33-n63",
            "order": "20191",
            "year": "2019",
            "volume": "33",
            "number": "63"
        },
        {
            "id": "0103-636X-2019-v33-n64",
            "order": "20192",
            "year": "2019",
            "volume": "33",
            "number": "64"
        },
        {
            "id": "0103-636X-2019-v33-n65",
            "order": "20193",
            "year": "2019",
            "volume": "33",
            "number": "65"
        },
        {
            "id": "0103-636X-2020-v34-n66",
            "order": "20201",
            "year": "2020",
            "volume": "34",
            "number": "66"
        },
        {
            "id": "0103-636X-2020-v34-n67",
            "order": "20202",
            "year": "2020",
            "volume": "34",
            "number": "67"
        },
        {
            "id": "0103-636X-2020-v34-n68",
            "order": "20203",
            "year": "2020",
            "volume": "34",
            "number": "68"
        },
        {
            "id": "0103-636X-2021-v35-n69",
            "order": "20211",
            "year": "2021",
            "volume": "35",
            "number": "69"
        }
    ],
    "metadata": {
        "title": "Bolema: Boletim de Educação Matemática",
        "mission": [
            {
                "language": "es",
                "value": "El objetivo de BOLEMA es difundir la producción cientifica de la región de investigación denominada Educación Matemática o áreas afines. El trabalho submetido debe ser resultado de investigación empírica o ensayos aceptables en esta area de conocimiento."
            },
            {
                "language": "pt",
                "value": "O objetivo do BOLEMA é disseminar a produção na região de inquérito denominada Educação Matemática ou áreas afins. Os trabalhos podem ser resultados de pesquisa empírica, ensaios ou outras formas padrão neste domínio do conhecimento."
            },
            {
                "language": "en",
                "value": "The objective of BOLEMA journal is to disseminate scientific knowledge in Mathematics Education and related fields. The content can include results of empirical research, essays, and other standard forms in this domain of knowledge."
            }
        ],
        "title_iso": "Bolema",
        "short_title": "Bolema",
        "acronym": "bolema",
        "scielo_issn": "0103-636X",
        "print_issn": "0103-636X",
        "electronic_issn": "1980-4415",
        "status_history": [
            {
                "status": "current",
                "date": "2012-06-01T00:00:00.000000Z"
            }
        ],
        "subject_areas": [
            "Human Sciences"
        ],
        "sponsors": [
            {
                "name": "UNESP / PROPe -\tUniversidade Estadual Paulista /  Pró-Reitoria de Pesquisa Pró-reitoria de Pesquisa"
            }
        ],
        "subject_categories": [
            "EDUCATION & EDUCATIONAL RESEARCH"
        ],
        "institution_responsible_for": [
            {
                "name": "UNESP - Universidade Estadual Paulista, Pró-Reitoria de Pesquisa",
                "city": "Rio Claro",
                "state": "SP",
                "country_code": "BR",
                "country": "Brazil"
            },
            {
                "name": "Programa de Pós-Graduação em Educação Matemática",
                "city": "Rio Claro",
                "state": "SP",
                "country_code": "BR",
                "country": "Brazil"
            }
        ],
        "online_submission_url": "http://mc04.manuscriptcentral.com/bolema-scielo",
        "contact": {
            "email": "bolema.contato@gmail.com",
            "address": "Avenida 24-A, 1515, Caixa Postal 178, 13506-900  Rio Claro - SP  Brasil, Tel. (55 19)  3526-9381"
        }
    },
    "aop": "0103-636X-aop"

}
```

### Recurso não encontrado

`Status: 404 Not Found`