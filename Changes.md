## Obtém as listas de mudanças

Os metadados retornados estarão codificados em JSON e todas as marcações de formatação
serão removidas.

`GET /changes?since={date}Z`

### Parâmetros

| Nome   | Tipo   | Contexto | Descrição                                                 |
|--------|--------|----------|-----------------------------------------------------------|
| accept | string | header   | É opcional. O único valor suportado é `application/json`. | 

### Exemplos

Shell

```bash
curl \
  -H "Accept: application/json" \
  https://kernel.scielo.br/changes/?since=2020-08-09T06:48:05.130961Z
```

### Resposta

`Status: 200 OK`

```json

{

    "since": "",
    "limit": 500,
    "results": [
        {
            "id": "/journals/0102-6720",
            "timestamp": "2020-08-09T06:48:05.130961Z",
            "change_id": "5f2f9c256a52967bc774862d"
        },
        {
            "id": "/journals/1678-5320",
            "timestamp": "2020-08-09T06:48:06.238826Z",
            "change_id": "5f2f9c266a52967bc774862e"
        },
        {
            "id": "/journals/0044-5967",
            "timestamp": "2020-08-09T06:48:06.451731Z",
            "change_id": "5f2f9c266a52967bc774862f"
        },
        {
            "id": "/journals/0102-3306",
            "timestamp": "2020-08-09T06:48:06.696891Z",
            "change_id": "5f2f9c266a52967bc7748630"
        },
        {
            "id": "/journals/0102-8650",
            "timestamp": "2020-08-09T06:48:06.944927Z",
            "change_id": "5f2f9c266a52967bc7748631"
        },
        {
            "id": "/journals/2179-975X",
            "timestamp": "2020-08-09T06:48:07.185164Z",
            "change_id": "5f2f9c276a52967bc7748632"
        },
        {
            "id": "/journals/1413-7852",
            "timestamp": "2020-08-09T06:48:07.367291Z",
            "change_id": "5f2f9c276a52967bc7748633"
        },
        {
            "id": "/journals/0103-2100",
            "timestamp": "2020-08-09T06:48:07.552266Z",
            "change_id": "5f2f9c276a52967bc7748634"
        },
        {
            "id": "/journals/1807-8621",
            "timestamp": "2020-08-09T06:48:07.766316Z",
            "change_id": "5f2f9c276a52967bc7748635"
        },
        {
            "id": "/journals/1807-8672",
            "timestamp": "2020-08-09T06:48:07.990225Z",
            "change_id": "5f2f9c276a52967bc7748636"
        },
        {
            "id": "/journals/2523-3106",
            "timestamp": "2020-08-09T06:48:08.195963Z",
            "change_id": "5f2f9c286a52967bc7748637"
        },
        {
            "id": "/journals/0002-0591",
            "timestamp": "2020-08-09T06:48:08.418568Z",
            "change_id": "5f2f9c286a52967bc7748638"
        },
        {
            "id": "/journals/1517-106X",
            "timestamp": "2020-08-09T06:48:08.656470Z",
            "change_id": "5f2f9c286a52967bc7748639"
        },
        {
            "id": "/journals/1981-5794",
            "timestamp": "2020-08-09T06:48:08.870149Z",
            "change_id": "5f2f9c286a52967bc774863a"
        },
        {
            "id": "/journals/2236-4633",
            "timestamp": "2020-08-09T06:48:09.083081Z",
            "change_id": "5f2f9c296a52967bc774863b"
        },
        {
            "id": "/journals/1414-753X",
            "timestamp": "2020-08-09T06:48:09.286672Z",
            "change_id": "5f2f9c296a52967bc774863c"
        },
        {
            "id": "/journals/1678-8621",
            "timestamp": "2020-08-09T06:48:09.472384Z",
            "change_id": "5f2f9c296a52967bc774863d"
        },
        {
            "id": "/journals/0365-0596",
            "timestamp": "2020-08-09T06:48:09.649979Z",
            "change_id": "5f2f9c296a52967bc774863e"
        },
        {
            "id": "/journals/0001-3765",
            "timestamp": "2020-08-09T06:48:10.064563Z",
            "change_id": "5f2f9c2a6a52967bc774863f"
        },
        {
            "id": "/journals/0071-1276",
            "timestamp": "2020-08-09T06:48:10.265331Z",
            "change_id": "5f2f9c2a6a52967bc7748640"
        },
        {
            "id": "/journals/0301-8059",
            "timestamp": "2020-08-09T06:48:10.443318Z",
            "change_id": "5f2f9c2a6a52967bc7748641"
        },
        {
            "id": "/journals/0101-4714",
            "timestamp": "2020-08-09T06:48:10.629870Z",
            "change_id": "5f2f9c2a6a52967bc7748642"
        },
        {
            "id": "/journals/1984-3143",
            "timestamp": "2020-08-09T06:48:10.831380Z",
            "change_id": "5f2f9c2a6a52967bc7748643"
        },
        {
            "id": "/journals/0101-6083",
            "timestamp": "2020-08-09T06:48:11.013816Z",
            "change_id": "5f2f9c2b6a52967bc7748644"
        },
        {
            "id": "/journals/2359-3997",
            "timestamp": "2020-08-09T06:48:11.209406Z",
            "change_id": "5f2f9c2b6a52967bc7748645"
        },
        {
            "id": "/journals/0102-0935",
            "timestamp": "2020-08-09T06:48:11.441098Z",
            "change_id": "5f2f9c2b6a52967bc7748646"
        },
        {
            "id": "/journals/0066-782X",
            "timestamp": "2020-08-09T06:48:11.668657Z",
            "change_id": "5f2f9c2b6a52967bc7748647"
        },
        {
            "id": "/journals/0004-2730",
            "timestamp": "2020-08-09T06:48:11.847981Z",
            "change_id": "5f2f9c2b6a52967bc7748648"
        },
        {
            "id": "/journals/0004-2749",
            "timestamp": "2020-08-09T06:48:12.043932Z",
            "change_id": "5f2f9c2c6a52967bc7748649"
        },
        {
            "id": "/journals/1809-4872",
            "timestamp": "2020-08-09T06:48:12.320653Z",
            "change_id": "5f2f9c2c6a52967bc774864a"
        },
        {
            "id": "/journals/0004-2803",
            "timestamp": "2020-08-09T06:48:12.486634Z",
            "change_id": "5f2f9c2c6a52967bc774864b"
        },
        {
            "id": "/journals/0004-282X",
            "timestamp": "2020-08-09T06:48:12.671315Z",
            "change_id": "5f2f9c2c6a52967bc774864c"
        },
        {
            "id": "/journals/1808-1657",
            "timestamp": "2020-08-09T06:48:12.860215Z",
            "change_id": "5f2f9c2c6a52967bc774864d"
        },
        {
            "id": "/journals/2317-6431",
            "timestamp": "2020-08-09T06:48:13.098754Z",
            "change_id": "5f2f9c2d6a52967bc774864e"
        },
        {
            "id": "/journals/1414-4077",
            "timestamp": "2020-08-09T06:48:13.286678Z",
            "change_id": "5f2f9c2d6a52967bc774864f"
        },
        {
            "id": "/journals/1807-7692",
            "timestamp": "2020-08-09T06:48:13.458478Z",
            "change_id": "5f2f9c2d6a52967bc7748650"
        },
        {
            "id": "/journals/1808-2386",
            "timestamp": "2020-08-09T06:48:13.846228Z",
            "change_id": "5f2f9c2d6a52967bc7748651"
        },
        {
            "id": "/journals/2176-4573",
            "timestamp": "2020-08-09T06:48:14.084368Z",
            "change_id": "5f2f9c2e6a52967bc7748652"
        },
        {
            "id": "/journals/1676-0603",
            "timestamp": "2020-08-09T06:48:14.279645Z",
            "change_id": "5f2f9c2e6a52967bc7748653"
        },
        {
            "id": "/journals/0103-636X",
            "timestamp": "2020-08-09T06:48:14.495661Z",
            "change_id": "5f2f9c2e6a52967bc7748654"
        },
        {
            "id": "/journals/1982-2170",
            "timestamp": "2020-08-09T06:48:14.723191Z",
            "change_id": "5f2f9c2e6a52967bc7748655"
        },
        {
            "id": "/journals/0373-5524",
            "timestamp": "2020-08-09T06:48:14.996243Z",
            "change_id": "5f2f9c2e6a52967bc7748656"
        },
        {
            "id": "/journals/0100-4239",
            "timestamp": "2020-08-09T06:48:15.230617Z",
            "change_id": "5f2f9c2f6a52967bc7748657"
        },
        {
            "id": "/journals/1981-8122",
            "timestamp": "2020-08-09T06:48:15.426145Z",
            "change_id": "5f2f9c2f6a52967bc7748658"
        },
        {
            "id": "/journals/2595-3192",
            "timestamp": "2020-08-09T06:48:15.608804Z",
            "change_id": "5f2f9c2f6a52967bc7748659"
        },
        {
            "id": "/journals/0006-8705",
            "timestamp": "2020-08-09T06:48:15.793108Z",
            "change_id": "5f2f9c2f6a52967bc774865a"
        },
        {
            "id": "/journals/1516-8913",
            "timestamp": "2020-08-09T06:48:15.997601Z",
            "change_id": "5f2f9c2f6a52967bc774865b"
        },
        {
            "id": "/journals/0103-6440",
            "timestamp": "2020-08-09T06:48:16.174979Z",
            "change_id": "5f2f9c306a52967bc774865c"
        },
        {
            "id": "/journals/1519-6984",
            "timestamp": "2020-08-09T06:48:16.430508Z",
            "change_id": "5f2f9c306a52967bc774865d"
        },
        {
            "id": "/journals/0100-8404",
            "timestamp": "2020-08-09T06:48:16.623919Z",
            "change_id": "5f2f9c306a52967bc774865e"
        },
        {
            "id": "/journals/0102-7638",
            "timestamp": "2020-08-09T06:48:16.827764Z",
            "change_id": "5f2f9c306a52967bc774865f"
        },
        {
            "id": "/journals/0104-6632",
            "timestamp": "2020-08-09T06:48:17.013533Z",
            "change_id": "5f2f9c316a52967bc7748660"
        },
        {
            "id": "/journals/1981-6723",
            "timestamp": "2020-08-09T06:48:17.183080Z",
            "change_id": "5f2f9c316a52967bc7748661"
        },
        {
            "id": "/journals/0100-8455",
            "timestamp": "2020-08-09T06:48:17.376871Z",
            "change_id": "5f2f9c316a52967bc7748662"
        },
        {
            "id": "/journals/2317-4889",
            "timestamp": "2020-08-09T06:48:17.556153Z",
            "change_id": "5f2f9c316a52967bc7748663"
        },
        {
            "id": "/journals/1413-8670",
            "timestamp": "2020-08-09T06:48:17.723031Z",
            "change_id": "5f2f9c316a52967bc7748664"
        },
        {
            "id": "/journals/0100-879X",
            "timestamp": "2020-08-09T06:48:17.922647Z",
            "change_id": "5f2f9c316a52967bc7748665"
        },
        {
            "id": "/journals/1517-8382",
            "timestamp": "2020-08-09T06:48:18.129571Z",
            "change_id": "5f2f9c326a52967bc7748666"
        },
        {
            "id": "/journals/0101-2800",
            "timestamp": "2020-08-09T06:48:18.312452Z",
            "change_id": "5f2f9c326a52967bc7748667"
        },
        {
            "id": "/journals/1679-8759",
            "timestamp": "2020-08-09T06:48:18.500042Z",
            "change_id": "5f2f9c326a52967bc7748668"
        },
        {
            "id": "/journals/1677-3225",
            "timestamp": "2020-08-09T06:48:18.752513Z",
            "change_id": "5f2f9c326a52967bc7748669"
        },
        {
            "id": "/journals/1808-8694",
            "timestamp": "2020-08-09T06:48:18.954236Z",
            "change_id": "5f2f9c326a52967bc774866a"
        },
        {
            "id": "/journals/1984-8250",
            "timestamp": "2020-08-09T06:48:19.156077Z",
            "change_id": "5f2f9c336a52967bc774866b"
        },
        {
            "id": "/journals/1413-3555",
            "timestamp": "2020-08-09T06:48:19.342616Z",
            "change_id": "5f2f9c336a52967bc774866c"
        },
        {
            "id": "/journals/0103-9733",
            "timestamp": "2020-08-09T06:48:19.541732Z",
            "change_id": "5f2f9c336a52967bc774866d"
        },
        {
            "id": "/journals/1677-0420",
            "timestamp": "2020-08-09T06:48:19.754878Z",
            "change_id": "5f2f9c336a52967bc774866e"
        },
        {
            "id": "/journals/0101-3157",
            "timestamp": "2020-08-09T06:48:19.985912Z",
            "change_id": "5f2f9c336a52967bc774866f"
        },
        {
            "id": "/journals/1516-635X",
            "timestamp": "2020-08-09T06:48:20.168441Z",
            "change_id": "5f2f9c346a52967bc7748670"
        },
        {
            "id": "/journals/1516-4446",
            "timestamp": "2020-08-09T06:48:20.384254Z",
            "change_id": "5f2f9c346a52967bc7748671"
        },
        {
            "id": "/journals/1413-9596",
            "timestamp": "2020-08-09T06:48:20.716610Z",
            "change_id": "5f2f9c346a52967bc7748672"
        },
        {
            "id": "/journals/1806-8324",
            "timestamp": "2020-08-09T06:48:20.917473Z",
            "change_id": "5f2f9c346a52967bc7748673"
        },
        {
            "id": "/journals/1981-3821",
            "timestamp": "2020-08-09T06:48:21.131758Z",
            "change_id": "5f2f9c356a52967bc7748674"
        },
        {
            "id": "/journals/0104-7760",
            "timestamp": "2020-08-09T06:48:21.346922Z",
            "change_id": "5f2f9c356a52967bc7748675"
        },
        {
            "id": "/journals/0103-4979",
            "timestamp": "2020-08-09T06:48:21.536249Z",
            "change_id": "5f2f9c356a52967bc7748676"
        },
        {
            "id": "/journals/1413-9251",
            "timestamp": "2020-08-09T06:48:21.710672Z",
            "change_id": "5f2f9c356a52967bc7748677"
        },
        {
            "id": "/journals/2526-8910",
            "timestamp": "2020-08-09T06:48:21.897135Z",
            "change_id": "5f2f9c356a52967bc7748678"
        },
        {
            "id": "/journals/0101-3262",
            "timestamp": "2020-08-09T06:48:22.086766Z",
            "change_id": "5f2f9c366a52967bc7748679"
        },
        {
            "id": "/journals/1679-3951",
            "timestamp": "2020-08-09T06:48:22.289491Z",
            "change_id": "5f2f9c366a52967bc774867a"
        },
        {
            "id": "/journals/2236-9996",
            "timestamp": "2020-08-09T06:48:22.484626Z",
            "change_id": "5f2f9c366a52967bc774867b"
        },
        {
            "id": "/journals/2316-8242",
            "timestamp": "2020-08-09T06:48:22.666372Z",
            "change_id": "5f2f9c366a52967bc774867c"
        },
        {
            "id": "/journals/0104-8333",
            "timestamp": "2020-08-09T06:48:22.873408Z",
            "change_id": "5f2f9c366a52967bc774867d"
        },
        {
            "id": "/journals/1414-462X",
            "timestamp": "2020-08-09T06:48:23.050372Z",
            "change_id": "5f2f9c376a52967bc774867e"
        },
        {
            "id": "/journals/0100-1574",
            "timestamp": "2020-08-09T06:48:23.255368Z",
            "change_id": "5f2f9c376a52967bc774867f"
        },
        {
            "id": "/journals/0102-311X",
            "timestamp": "2020-08-09T06:48:23.473820Z",
            "change_id": "5f2f9c376a52967bc7748680"
        },
        {
            "id": "/journals/2175-7968",
            "timestamp": "2020-08-09T06:48:23.668470Z",
            "change_id": "5f2f9c376a52967bc7748681"
        },
        {
            "id": "/journals/0366-6913",
            "timestamp": "2020-08-09T06:48:23.912955Z",
            "change_id": "5f2f9c376a52967bc7748682"
        },
        {
            "id": "/journals/1519-6089",
            "timestamp": "2020-08-09T06:48:24.158984Z",
            "change_id": "5f2f9c386a52967bc7748683"
        },
        {
            "id": "/journals/1516-7313",
            "timestamp": "2020-08-09T06:48:24.363178Z",
            "change_id": "5f2f9c386a52967bc7748684"
        },
        {
            "id": "/journals/1413-8123",
            "timestamp": "2020-08-09T06:48:24.571096Z",
            "change_id": "5f2f9c386a52967bc7748685"
        },
        {
            "id": "/journals/1809-6891",
            "timestamp": "2020-08-09T06:48:24.785644Z",
            "change_id": "5f2f9c386a52967bc7748686"
        },
        {
            "id": "/journals/1980-5098",
            "timestamp": "2020-08-09T06:48:25.012991Z",
            "change_id": "5f2f9c396a52967bc7748687"
        },
        {
            "id": "/journals/0103-8478",
            "timestamp": "2020-08-09T06:48:25.228089Z",
            "change_id": "5f2f9c396a52967bc7748688"
        },
        {
            "id": "/journals/0100-1965",
            "timestamp": "2020-08-09T06:48:25.456631Z",
            "change_id": "5f2f9c396a52967bc7748689"
        },
        {
            "id": "/journals/1413-7054",
            "timestamp": "2020-08-09T06:48:25.649988Z",
            "change_id": "5f2f9c396a52967bc774868a"
        },
        {
            "id": "/journals/1807-5932",
            "timestamp": "2020-08-09T06:48:25.857885Z",
            "change_id": "5f2f9c396a52967bc774868b"
        },
        {
            "id": "/journals/2317-1782",
            "timestamp": "2020-08-09T06:48:26.086266Z",
            "change_id": "5f2f9c3a6a52967bc774868c"
        },
        {
            "id": "/journals/1808-1851",
            "timestamp": "2020-08-09T06:48:26.316266Z",
            "change_id": "5f2f9c3a6a52967bc774868d"
        },
        {
            "id": "/journals/1807-0302",
            "timestamp": "2020-08-09T06:48:26.542389Z",
            "change_id": "5f2f9c3a6a52967bc774868e"
        },
        {
            "id": "/journals/0102-8529",
            "timestamp": "2020-08-09T06:48:26.797818Z",
            "change_id": "5f2f9c3a6a52967bc774868f"
        },
        {
            "id": "/journals/1984-7033",
            "timestamp": "2020-08-09T06:48:27.059244Z",
            "change_id": "5f2f9c3b6a52967bc7748690"
        },
        {
            "id": "/journals/0102-4450",
            "timestamp": "2020-08-09T06:48:27.258745Z",
            "change_id": "5f2f9c3b6a52967bc7748691"
        },
        {
            "id": "/journals/0011-5258",
            "timestamp": "2020-08-09T06:48:27.484057Z",
            "change_id": "5f2f9c3b6a52967bc7748692"
        },
        {
            "id": "/journals/1980-5764",
            "timestamp": "2020-08-09T06:48:27.741898Z",
            "change_id": "5f2f9c3b6a52967bc7748693"
        },
        {
            "id": "/journals/2176-9451",
            "timestamp": "2020-08-09T06:48:27.969002Z",
            "change_id": "5f2f9c3b6a52967bc7748694"
        },
        {
            "id": "/journals/0100-4670",
            "timestamp": "2020-08-09T06:48:28.189680Z",
            "change_id": "5f2f9c3c6a52967bc7748695"
        },
        {
            "id": "/journals/1413-8050",
            "timestamp": "2020-08-09T06:48:28.415310Z",
            "change_id": "5f2f9c3c6a52967bc7748696"
        },
        {
            "id": "/journals/0104-0618",
            "timestamp": "2020-08-09T06:48:28.631275Z",
            "change_id": "5f2f9c3c6a52967bc7748697"
        },
        {
            "id": "/journals/0104-4060",
            "timestamp": "2020-08-09T06:48:28.862870Z",
            "change_id": "5f2f9c3c6a52967bc7748698"
        },
        {
            "id": "/journals/2175-6236",
            "timestamp": "2020-08-09T06:48:29.089520Z",
            "change_id": "5f2f9c3d6a52967bc7748699"
        },
        {
            "id": "/journals/0101-7330",
            "timestamp": "2020-08-09T06:48:29.311451Z",
            "change_id": "5f2f9c3d6a52967bc774869a"
        },
        {
            "id": "/journals/1517-9702",
            "timestamp": "2020-08-09T06:48:29.510078Z",
            "change_id": "5f2f9c3d6a52967bc774869b"
        },
        {
            "id": "/journals/0102-4698",
            "timestamp": "2020-08-09T06:48:29.687916Z",
            "change_id": "5f2f9c3d6a52967bc774869c"
        },
        {
            "id": "/journals/1679-4508",
            "timestamp": "2020-08-09T06:48:29.876541Z",
            "change_id": "5f2f9c3d6a52967bc774869d"
        },
        {
            "id": "/journals/0100-6916",
            "timestamp": "2020-08-09T06:48:30.100940Z",
            "change_id": "5f2f9c3e6a52967bc774869e"
        },
        {
            "id": "/journals/1413-4152",
            "timestamp": "2020-08-09T06:48:30.296103Z",
            "change_id": "5f2f9c3e6a52967bc774869f"
        },
        {
            "id": "/journals/1983-2117",
            "timestamp": "2020-08-09T06:48:30.504248Z",
            "change_id": "5f2f9c3e6a52967bc77486a0"
        },
        {
            "id": "/journals/0104-4036",
            "timestamp": "2020-08-09T06:48:30.688727Z",
            "change_id": "5f2f9c3e6a52967bc77486a1"
        },
        {
            "id": "/journals/0328-0381",
            "timestamp": "2020-08-09T06:48:30.872009Z",
            "change_id": "5f2f9c3e6a52967bc77486a2"
        },
        {
            "id": "/journals/2237-9622",
            "timestamp": "2020-08-09T06:48:31.080168Z",
            "change_id": "5f2f9c3f6a52967bc77486a3"
        },
        {
            "id": "/journals/1414-8145",
            "timestamp": "2020-08-09T06:48:31.293008Z",
            "change_id": "5f2f9c3f6a52967bc77486a4"
        },
        {
            "id": "/journals/0101-546X",
            "timestamp": "2020-08-09T06:48:31.483926Z",
            "change_id": "5f2f9c3f6a52967bc77486a5"
        },
        {
            "id": "/journals/0103-4014",
            "timestamp": "2020-08-09T06:48:31.664548Z",
            "change_id": "5f2f9c3f6a52967bc77486a6"
        },
        {
            "id": "/journals/0101-4161",
            "timestamp": "2020-08-09T06:48:31.880298Z",
            "change_id": "5f2f9c3f6a52967bc77486a7"
        },
        {
            "id": "/journals/0103-2186",
            "timestamp": "2020-08-09T06:48:32.060723Z",
            "change_id": "5f2f9c406a52967bc77486a8"
        },
        {
            "id": "/journals/2316-4018",
            "timestamp": "2020-08-09T06:48:32.252251Z",
            "change_id": "5f2f9c406a52967bc77486a9"
        },
        {
            "id": "/journals/0103-166X",
            "timestamp": "2020-08-09T06:48:32.450041Z",
            "change_id": "5f2f9c406a52967bc77486aa"
        },
        {
            "id": "/journals/1413-294X",
            "timestamp": "2020-08-09T06:48:32.628326Z",
            "change_id": "5f2f9c406a52967bc77486ab"
        },
        {
            "id": "/journals/1809-2950",
            "timestamp": "2020-08-09T06:48:32.802965Z",
            "change_id": "5f2f9c406a52967bc77486ac"
        },
        {
            "id": "/journals/0103-5150",
            "timestamp": "2020-08-09T06:48:33.001818Z",
            "change_id": "5f2f9c416a52967bc77486ad"
        },
        {
            "id": "/journals/0100-4158",
            "timestamp": "2020-08-09T06:48:33.185755Z",
            "change_id": "5f2f9c416a52967bc77486ae"
        },
        {
            "id": "/journals/2179-8087",
            "timestamp": "2020-08-09T06:48:33.373066Z",
            "change_id": "5f2f9c416a52967bc77486af"
        },
        {
            "id": "/journals/0101-2061",
            "timestamp": "2020-08-09T06:48:33.562981Z",
            "change_id": "5f2f9c416a52967bc77486b0"
        },
        {
            "id": "/journals/1984-0292",
            "timestamp": "2020-08-09T06:48:33.761868Z",
            "change_id": "5f2f9c416a52967bc77486b1"
        },
        {
            "id": "/journals/1982-2553",
            "timestamp": "2020-08-09T06:48:34.141831Z",
            "change_id": "5f2f9c426a52967bc77486b2"
        },
        {
            "id": "/journals/1415-4757",
            "timestamp": "2020-08-09T06:48:34.327147Z",
            "change_id": "5f2f9c426a52967bc77486b3"
        },
        {
            "id": "/journals/0104-530X",
            "timestamp": "2020-08-09T06:48:34.573730Z",
            "change_id": "5f2f9c426a52967bc77486b4"
        },
        {
            "id": "/journals/2531-1379",
            "timestamp": "2020-08-09T06:48:34.755111Z",
            "change_id": "5f2f9c426a52967bc77486b5"
        },
        {
            "id": "/journals/0101-9074",
            "timestamp": "2020-08-09T06:48:34.947014Z",
            "change_id": "5f2f9c426a52967bc77486b6"
        },
        {
            "id": "/journals/2236-3459",
            "timestamp": "2020-08-09T06:48:35.127649Z",
            "change_id": "5f2f9c436a52967bc77486b7"
        },
        {
            "id": "/journals/0104-5970",
            "timestamp": "2020-08-09T06:48:35.320279Z",
            "change_id": "5f2f9c436a52967bc77486b8"
        },
        {
            "id": "/journals/2236-8906",
            "timestamp": "2020-08-09T06:48:35.519296Z",
            "change_id": "5f2f9c436a52967bc77486b9"
        },
        {
            "id": "/journals/0104-7183",
            "timestamp": "2020-08-09T06:48:35.708586Z",
            "change_id": "5f2f9c436a52967bc77486ba"
        },
        {
            "id": "/journals/0102-0536",
            "timestamp": "2020-08-09T06:48:35.882735Z",
            "change_id": "5f2f9c436a52967bc77486bb"
        },
        {
            "id": "/journals/0073-4721",
            "timestamp": "2020-08-09T06:48:36.097238Z",
            "change_id": "5f2f9c446a52967bc77486bc"
        },
        {
            "id": "/journals/2175-8026",
            "timestamp": "2020-08-09T06:48:36.285994Z",
            "change_id": "5f2f9c446a52967bc77486bd"
        },
        {
            "id": "/journals/1518-7012",
            "timestamp": "2020-08-09T06:48:36.522337Z",
            "change_id": "5f2f9c446a52967bc77486be"
        },
        {
            "id": "/journals/1809-5844",
            "timestamp": "2020-08-09T06:48:36.812097Z",
            "change_id": "5f2f9c446a52967bc77486bf"
        },
        {
            "id": "/journals/1414-3283",
            "timestamp": "2020-08-09T06:48:37.057788Z",
            "change_id": "5f2f9c456a52967bc77486c0"
        },
        {
            "id": "/journals/1809-4864",
            "timestamp": "2020-08-09T06:48:37.287267Z",
            "change_id": "5f2f9c456a52967bc77486c1"
        },
        {
            "id": "/journals/2359-5647",
            "timestamp": "2020-08-09T06:48:37.493719Z",
            "change_id": "5f2f9c456a52967bc77486c2"
        },
        {
            "id": "/journals/1677-5538",
            "timestamp": "2020-08-09T06:48:37.694914Z",
            "change_id": "5f2f9c456a52967bc77486c3"
        },
        {
            "id": "/journals/1807-1775",
            "timestamp": "2020-08-09T06:48:37.905214Z",
            "change_id": "5f2f9c456a52967bc77486c4"
        },
        {
            "id": "/journals/1676-2444",
            "timestamp": "2020-08-09T06:48:38.119721Z",
            "change_id": "5f2f9c466a52967bc77486c5"
        },
        {
            "id": "/journals/1806-3713",
            "timestamp": "2020-08-09T06:48:38.384406Z",
            "change_id": "5f2f9c466a52967bc77486c6"
        },
        {
            "id": "/journals/0047-2085",
            "timestamp": "2020-08-09T06:48:38.576165Z",
            "change_id": "5f2f9c466a52967bc77486c7"
        },
        {
            "id": "/journals/1677-5449",
            "timestamp": "2020-08-09T06:48:38.796836Z",
            "change_id": "5f2f9c466a52967bc77486c8"
        },
        {
            "id": "/journals/2179-6491",
            "timestamp": "2020-08-09T06:48:38.958895Z",
            "change_id": "5f2f9c466a52967bc77486c9"
        },
        {
            "id": "/journals/0021-7557",
            "timestamp": "2020-08-09T06:48:39.155830Z",
            "change_id": "5f2f9c476a52967bc77486ca"
        },
        {
            "id": "/journals/0102-3586",
            "timestamp": "2020-08-09T06:48:39.372500Z",
            "change_id": "5f2f9c476a52967bc77486cb"
        },
        {
            "id": "/journals/2175-9146",
            "timestamp": "2020-08-09T06:48:39.601180Z",
            "change_id": "5f2f9c476a52967bc77486cc"
        },
        {
            "id": "/journals/1678-7757",
            "timestamp": "2020-08-09T06:48:39.793669Z",
            "change_id": "5f2f9c476a52967bc77486cd"
        },
        {
            "id": "/journals/2237-9363",
            "timestamp": "2020-08-09T06:48:40.107073Z",
            "change_id": "5f2f9c486a52967bc77486ce"
        },
        {
            "id": "/journals/1676-2649",
            "timestamp": "2020-08-09T06:48:40.324847Z",
            "change_id": "5f2f9c486a52967bc77486cf"
        },
        {
            "id": "/journals/2326-4594",
            "timestamp": "2020-08-09T06:48:41.087784Z",
            "change_id": "5f2f9c496a52967bc77486d0"
        },
        {
            "id": "/journals/2179-1074",
            "timestamp": "2020-08-09T06:48:41.320760Z",
            "change_id": "5f2f9c496a52967bc77486d1"
        },
        {
            "id": "/journals/2448-2455",
            "timestamp": "2020-08-09T06:48:41.515335Z",
            "change_id": "5f2f9c496a52967bc77486d2"
        },
        {
            "id": "/journals/2317-1537",
            "timestamp": "2020-08-09T06:48:41.736204Z",
            "change_id": "5f2f9c496a52967bc77486d3"
        },
        {
            "id": "/journals/2238-1031",
            "timestamp": "2020-08-09T06:48:41.966321Z",
            "change_id": "5f2f9c496a52967bc77486d4"
        },
        {
            "id": "/journals/0104-7930",
            "timestamp": "2020-08-09T06:48:42.178053Z",
            "change_id": "5f2f9c4a6a52967bc77486d5"
        },
        {
            "id": "/journals/1678-9199",
            "timestamp": "2020-08-09T06:48:42.380603Z",
            "change_id": "5f2f9c4a6a52967bc77486d6"
        },
        {
            "id": "/journals/0103-5053",
            "timestamp": "2020-08-09T06:48:42.563509Z",
            "change_id": "5f2f9c4a6a52967bc77486d7"
        },
        {
            "id": "/journals/0104-6500",
            "timestamp": "2020-08-09T06:48:42.754801Z",
            "change_id": "5f2f9c4a6a52967bc77486d8"
        },
        {
            "id": "/journals/0100-7386",
            "timestamp": "2020-08-09T06:48:42.990574Z",
            "change_id": "5f2f9c4a6a52967bc77486d9"
        },
        {
            "id": "/journals/1678-5878",
            "timestamp": "2020-08-09T06:48:43.249871Z",
            "change_id": "5f2f9c4b6a52967bc77486da"
        },
        {
            "id": "/journals/0100-512X",
            "timestamp": "2020-08-09T06:48:43.440378Z",
            "change_id": "5f2f9c4b6a52967bc77486db"
        },
        {
            "id": "/journals/1679-7825",
            "timestamp": "2020-08-09T06:48:43.638625Z",
            "change_id": "5f2f9c4b6a52967bc77486dc"
        },
        {
            "id": "/journals/1984-7726",
            "timestamp": "2020-08-09T06:48:43.826349Z",
            "change_id": "5f2f9c4b6a52967bc77486dd"
        },
        {
            "id": "/journals/1518-7632",
            "timestamp": "2020-08-09T06:48:44.007746Z",
            "change_id": "5f2f9c4c6a52967bc77486de"
        },
        {
            "id": "/journals/0102-6445",
            "timestamp": "2020-08-09T06:48:44.184538Z",
            "change_id": "5f2f9c4c6a52967bc77486df"
        },
        {
            "id": "/journals/1983-6821",
            "timestamp": "2020-08-09T06:48:44.379440Z",
            "change_id": "5f2f9c4c6a52967bc77486e0"
        },
        {
            "id": "/journals/0104-9313",
            "timestamp": "2020-08-09T06:48:44.579244Z",
            "change_id": "5f2f9c4c6a52967bc77486e1"
        },
        {
            "id": "/journals/0100-6045",
            "timestamp": "2020-08-09T06:48:44.808178Z",
            "change_id": "5f2f9c4c6a52967bc77486e2"
        },
        {
            "id": "/journals/1516-1439",
            "timestamp": "2020-08-09T06:48:45.052806Z",
            "change_id": "5f2f9c4d6a52967bc77486e3"
        },
        {
            "id": "/journals/1517-7076",
            "timestamp": "2020-08-09T06:48:45.310213Z",
            "change_id": "5f2f9c4d6a52967bc77486e4"
        },
        {
            "id": "/journals/2358-0429",
            "timestamp": "2020-08-09T06:48:45.581303Z",
            "change_id": "5f2f9c4d6a52967bc77486e5"
        },
        {
            "id": "/journals/0074-0276",
            "timestamp": "2020-08-09T06:48:45.853056Z",
            "change_id": "5f2f9c4d6a52967bc77486e6"
        },
        {
            "id": "/journals/1984-2201",
            "timestamp": "2020-08-09T06:48:46.046634Z",
            "change_id": "5f2f9c4e6a52967bc77486e7"
        },
        {
            "id": "/journals/1980-6574",
            "timestamp": "2020-08-09T06:48:46.243710Z",
            "change_id": "5f2f9c4e6a52967bc77486e8"
        },
        {
            "id": "/journals/0104-6497",
            "timestamp": "2020-08-09T06:48:46.494282Z",
            "change_id": "5f2f9c4e6a52967bc77486e9"
        },
        {
            "id": "/journals/1519-566X",
            "timestamp": "2020-08-09T06:48:46.700204Z",
            "change_id": "5f2f9c4e6a52967bc77486ea"
        },
        {
            "id": "/journals/1679-6225",
            "timestamp": "2020-08-09T06:48:46.879948Z",
            "change_id": "5f2f9c4e6a52967bc77486eb"
        },
        {
            "id": "/journals/0103-6351",
            "timestamp": "2020-08-09T06:48:47.040750Z",
            "change_id": "5f2f9c4f6a52967bc77486ec"
        },
        {
            "id": "/journals/0101-3300",
            "timestamp": "2020-08-09T06:48:47.204117Z",
            "change_id": "5f2f9c4f6a52967bc77486ed"
        },
        {
            "id": "/journals/2675-2824",
            "timestamp": "2020-08-09T06:48:47.390506Z",
            "change_id": "5f2f9c4f6a52967bc77486ee"
        },
        {
            "id": "/journals/0104-6276",
            "timestamp": "2020-08-09T06:48:47.595688Z",
            "change_id": "5f2f9c4f6a52967bc77486ef"
        },
        {
            "id": "/journals/1984-9230",
            "timestamp": "2020-08-09T06:48:47.886351Z",
            "change_id": "5f2f9c4f6a52967bc77486f0"
        },
        {
            "id": "/journals/2447-536X",
            "timestamp": "2020-08-09T06:48:48.075473Z",
            "change_id": "5f2f9c506a52967bc77486f1"
        },
        {
            "id": "/journals/0103-863X",
            "timestamp": "2020-08-09T06:48:48.248572Z",
            "change_id": "5f2f9c506a52967bc77486f2"
        },
        {
            "id": "/journals/1982-8837",
            "timestamp": "2020-08-09T06:48:48.466726Z",
            "change_id": "5f2f9c506a52967bc77486f3"
        },
        {
            "id": "/journals/0031-1049",
            "timestamp": "2020-08-09T06:48:48.679047Z",
            "change_id": "5f2f9c506a52967bc77486f4"
        },
        {
            "id": "/journals/1517-7599",
            "timestamp": "2020-08-09T06:48:48.847995Z",
            "change_id": "5f2f9c506a52967bc77486f5"
        },
        {
            "id": "/journals/1413-9936",
            "timestamp": "2020-08-09T06:48:49.043153Z",
            "change_id": "5f2f9c516a52967bc77486f6"
        },
        {
            "id": "/journals/0100-204X",
            "timestamp": "2020-08-09T06:48:49.303100Z",
            "change_id": "5f2f9c516a52967bc77486f7"
        },
        {
            "id": "/journals/1983-4063",
            "timestamp": "2020-08-09T06:48:49.527551Z",
            "change_id": "5f2f9c516a52967bc77486f8"
        },
        {
            "id": "/journals/1983-4632",
            "timestamp": "2020-08-09T06:48:49.708252Z",
            "change_id": "5f2f9c516a52967bc77486f9"
        },
        {
            "id": "/journals/1517-7491",
            "timestamp": "2020-08-09T06:48:49.939555Z",
            "change_id": "5f2f9c516a52967bc77486fa"
        },
        {
            "id": "/journals/0101-7438",
            "timestamp": "2020-08-09T06:48:50.148739Z",
            "change_id": "5f2f9c526a52967bc77486fb"
        },
        {
            "id": "/journals/0100-736X",
            "timestamp": "2020-08-09T06:48:50.926772Z",
            "change_id": "5f2f9c526a52967bc77486fc"
        },
        {
            "id": "/journals/0103-7331",
            "timestamp": "2020-08-09T06:48:51.412031Z",
            "change_id": "5f2f9c536a52967bc77486fd"
        },
        {
            "id": "/journals/0100-8358",
            "timestamp": "2020-08-09T06:48:51.625535Z",
            "change_id": "5f2f9c536a52967bc77486fe"
        },
        {
            "id": "/journals/0104-1428",
            "timestamp": "2020-08-09T06:48:52.401179Z",
            "change_id": "5f2f9c546a52967bc77486ff"
        },
        {
            "id": "/journals/0103-7307",
            "timestamp": "2020-08-09T06:48:52.643328Z",
            "change_id": "5f2f9c546a52967bc7748700"
        },
        {
            "id": "/journals/0103-6513",
            "timestamp": "2020-08-09T06:48:53.376682Z",
            "change_id": "5f2f9c556a52967bc7748701"
        },
        {
            "id": "/journals/0104-5687",
            "timestamp": "2020-08-09T06:48:53.588352Z",
            "change_id": "5f2f9c556a52967bc7748702"
        },
        {
            "id": "/journals/1413-8271",
            "timestamp": "2020-08-09T06:48:53.878603Z",
            "change_id": "5f2f9c556a52967bc7748703"
        },
        {
            "id": "/journals/0102-7182",
            "timestamp": "2020-08-09T06:48:54.256020Z",
            "change_id": "5f2f9c566a52967bc7748704"
        },
        {
            "id": "/journals/0103-5665",
            "timestamp": "2020-08-09T06:48:54.487522Z",
            "change_id": "5f2f9c566a52967bc7748705"
        },
        {
            "id": "/journals/1413-8557",
            "timestamp": "2020-08-09T06:48:54.755942Z",
            "change_id": "5f2f9c566a52967bc7748706"
        },
        {
            "id": "/journals/0103-6564",
            "timestamp": "2020-08-09T06:48:54.987501Z",
            "change_id": "5f2f9c566a52967bc7748707"
        },
        {
            "id": "/journals/1413-7372",
            "timestamp": "2020-08-09T06:48:55.206612Z",
            "change_id": "5f2f9c576a52967bc7748708"
        },
        {
            "id": "/journals/1414-9893",
            "timestamp": "2020-08-09T06:48:55.423702Z",
            "change_id": "5f2f9c576a52967bc7748709"
        },
        {
            "id": "/journals/0102-7972",
            "timestamp": "2020-08-09T06:48:55.628501Z",
            "change_id": "5f2f9c576a52967bc774870a"
        },
        {
            "id": "/journals/0102-3772",
            "timestamp": "2020-08-09T06:48:55.829270Z",
            "change_id": "5f2f9c576a52967bc774870b"
        },
        {
            "id": "/journals/1983-3288",
            "timestamp": "2020-08-09T06:48:56.060619Z",
            "change_id": "5f2f9c586a52967bc774870c"
        },
        {
            "id": "/journals/0100-4042",
            "timestamp": "2020-08-09T06:48:56.290102Z",
            "change_id": "5f2f9c586a52967bc774870d"
        },
        {
            "id": "/journals/1676-5648",
            "timestamp": "2020-08-09T06:48:56.501186Z",
            "change_id": "5f2f9c586a52967bc774870e"
        },
        {
            "id": "/journals/1678-6971",
            "timestamp": "2020-08-09T06:48:56.730303Z",
            "change_id": "5f2f9c586a52967bc774870f"
        },
        {
            "id": "/journals/2531-0488",
            "timestamp": "2020-08-09T06:48:56.961947Z",
            "change_id": "5f2f9c586a52967bc7748710"
        },
        {
            "id": "/journals/2318-0331",
            "timestamp": "2020-08-09T06:48:57.204529Z",
            "change_id": "5f2f9c596a52967bc7748711"
        },
        {
            "id": "/journals/1413-2311",
            "timestamp": "2020-08-09T06:48:57.418632Z",
            "change_id": "5f2f9c596a52967bc7748712"
        },
        {
            "id": "/journals/2448-167X",
            "timestamp": "2020-08-09T06:48:57.631238Z",
            "change_id": "5f2f9c596a52967bc7748713"
        },
        {
            "id": "/journals/1980-8585",
            "timestamp": "2020-08-09T06:48:57.860714Z",
            "change_id": "5f2f9c596a52967bc7748714"
        },
        {
            "id": "/journals/1981-8637",
            "timestamp": "2020-08-09T06:48:58.068131Z",
            "change_id": "5f2f9c5a6a52967bc7748715"
        },
        {
            "id": "/journals/0100-3984",
            "timestamp": "2020-08-09T06:48:58.270341Z",
            "change_id": "5f2f9c5a6a52967bc7748716"
        },
        {
            "id": "/journals/0100-8587",
            "timestamp": "2020-08-09T06:48:58.497544Z",
            "change_id": "5f2f9c5a6a52967bc7748717"
        },
        {
            "id": "/journals/0370-4467",
            "timestamp": "2020-08-09T06:48:58.695943Z",
            "change_id": "5f2f9c5a6a52967bc7748718"
        },
        {
            "id": "/journals/2446-4740",
            "timestamp": "2020-08-09T06:48:58.912215Z",
            "change_id": "5f2f9c5a6a52967bc7748719"
        },
        {
            "id": "/journals/1980-993X",
            "timestamp": "2020-08-09T06:48:59.145092Z",
            "change_id": "5f2f9c5b6a52967bc774871a"
        },
        {
            "id": "/journals/1984-249X",
            "timestamp": "2020-08-09T06:48:59.337759Z",
            "change_id": "5f2f9c5b6a52967bc774871b"
        },
        {
            "id": "/journals/1983-8042",
            "timestamp": "2020-08-09T06:48:59.533380Z",
            "change_id": "5f2f9c5b6a52967bc774871c"
        },
        {
            "id": "/journals/0034-7094",
            "timestamp": "2020-08-09T06:48:59.751026Z",
            "change_id": "5f2f9c5b6a52967bc774871d"
        },
        {
            "id": "/journals/0034-7108",
            "timestamp": "2020-08-09T06:48:59.946913Z",
            "change_id": "5f2f9c5b6a52967bc774871e"
        },
        {
            "id": "/journals/2179-8397",
            "timestamp": "2020-08-09T06:49:00.133756Z",
            "change_id": "5f2f9c5c6a52967bc774871f"
        },
        {
            "id": "/journals/1980-0037",
            "timestamp": "2020-08-09T06:49:00.403871Z",
            "change_id": "5f2f9c5c6a52967bc7748720"
        },
        {
            "id": "/journals/1983-5175",
            "timestamp": "2020-08-09T06:49:00.685975Z",
            "change_id": "5f2f9c5c6a52967bc7748721"
        },
        {
            "id": "/journals/0103-3352",
            "timestamp": "2020-08-09T06:49:00.888769Z",
            "change_id": "5f2f9c5c6a52967bc7748722"
        },
        {
            "id": "/journals/0100-0683",
            "timestamp": "2020-08-09T06:49:01.128330Z",
            "change_id": "5f2f9c5d6a52967bc7748723"
        },
        {
            "id": "/journals/1516-9332",
            "timestamp": "2020-08-09T06:49:01.384822Z",
            "change_id": "5f2f9c5d6a52967bc7748724"
        },
        {
            "id": "/journals/0102-6909",
            "timestamp": "2020-08-09T06:49:01.566110Z",
            "change_id": "5f2f9c5d6a52967bc7748725"
        },
        {
            "id": "/journals/0101-3289",
            "timestamp": "2020-08-09T06:49:01.796226Z",
            "change_id": "5f2f9c5d6a52967bc7748726"
        },
        {
            "id": "/journals/0101-9880",
            "timestamp": "2020-08-09T06:49:01.975141Z",
            "change_id": "5f2f9c5d6a52967bc7748727"
        },
        {
            "id": "/journals/0034-7140",
            "timestamp": "2020-08-09T06:49:02.165436Z",
            "change_id": "5f2f9c5e6a52967bc7748728"
        },
        {
            "id": "/journals/1413-2478",
            "timestamp": "2020-08-09T06:49:02.388489Z",
            "change_id": "5f2f9c5e6a52967bc7748729"
        },
        {
            "id": "/journals/1413-6538",
            "timestamp": "2020-08-09T06:49:02.577368Z",
            "change_id": "5f2f9c5e6a52967bc774872a"
        },
        {
            "id": "/journals/1807-5509",
            "timestamp": "2020-08-09T06:49:02.786703Z",
            "change_id": "5f2f9c5e6a52967bc774872b"
        },
        {
            "id": "/journals/0100-5502",
            "timestamp": "2020-08-09T06:49:03.006555Z",
            "change_id": "5f2f9c5f6a52967bc774872c"
        },
        {
            "id": "/journals/0034-7167",
            "timestamp": "2020-08-09T06:49:03.233938Z",
            "change_id": "5f2f9c5f6a52967bc774872d"
        },
        {
            "id": "/journals/1415-4366",
            "timestamp": "2020-08-09T06:49:03.459420Z",
            "change_id": "5f2f9c5f6a52967bc774872e"
        },
        {
            "id": "/journals/1517-3151",
            "timestamp": "2020-08-09T06:49:03.665449Z",
            "change_id": "5f2f9c5f6a52967bc774872f"
        },
        {
            "id": "/journals/1806-1117",
            "timestamp": "2020-08-09T06:49:03.874512Z",
            "change_id": "5f2f9c5f6a52967bc7748730"
        },
        {
            "id": "/journals/0085-5626",
            "timestamp": "2020-08-09T06:49:04.077614Z",
            "change_id": "5f2f9c606a52967bc7748731"
        },
        {
            "id": "/journals/1415-790X",
            "timestamp": "2020-08-09T06:49:04.333279Z",
            "change_id": "5f2f9c606a52967bc7748732"
        },
        {
            "id": "/journals/2176-6681",
            "timestamp": "2020-08-09T06:49:04.556452Z",
            "change_id": "5f2f9c606a52967bc7748733"
        },
        {
            "id": "/journals/2317-1529",
            "timestamp": "2020-08-09T06:49:04.864542Z",
            "change_id": "5f2f9c606a52967bc7748734"
        },
        {
            "id": "/journals/2237-2660",
            "timestamp": "2020-08-09T06:49:05.104973Z",
            "change_id": "5f2f9c616a52967bc7748735"
        },
        {
            "id": "/journals/0102-3098",
            "timestamp": "2020-08-09T06:49:05.333736Z",
            "change_id": "5f2f9c616a52967bc7748736"
        },
        {
            "id": "/journals/0102-695X",
            "timestamp": "2020-08-09T06:49:05.541384Z",
            "change_id": "5f2f9c616a52967bc7748737"
        },
        {
            "id": "/journals/0103-3131",
            "timestamp": "2020-08-09T06:49:05.833390Z",
            "change_id": "5f2f9c616a52967bc7748738"
        },
        {
            "id": "/journals/0100-2945",
            "timestamp": "2020-08-09T06:49:06.034666Z",
            "change_id": "5f2f9c626a52967bc7748739"
        },
        {
            "id": "/journals/0102-261X",
            "timestamp": "2020-08-09T06:49:06.222351Z",
            "change_id": "5f2f9c626a52967bc774873a"
        },
        {
            "id": "/journals/1809-9823",
            "timestamp": "2020-08-09T06:49:06.405139Z",
            "change_id": "5f2f9c626a52967bc774873b"
        },
        {
            "id": "/journals/1806-4892",
            "timestamp": "2020-08-09T06:49:06.567909Z",
            "change_id": "5f2f9c626a52967bc774873c"
        },
        {
            "id": "/journals/0100-7203",
            "timestamp": "2020-08-09T06:49:06.775728Z",
            "change_id": "5f2f9c626a52967bc774873d"
        },
        {
            "id": "/journals/1516-8484",
            "timestamp": "2020-08-09T06:49:06.961047Z",
            "change_id": "5f2f9c626a52967bc774873e"
        },
        {
            "id": "/journals/0102-0188",
            "timestamp": "2020-08-09T06:49:07.152068Z",
            "change_id": "5f2f9c636a52967bc774873f"
        },
        {
            "id": "/journals/2238-0094",
            "timestamp": "2020-08-09T06:49:07.343833Z",
            "change_id": "5f2f9c636a52967bc7748740"
        },
        {
            "id": "/journals/1984-6398",
            "timestamp": "2020-08-09T06:49:07.553055Z",
            "change_id": "5f2f9c636a52967bc7748741"
        },
        {
            "id": "/journals/2596-304X",
            "timestamp": "2020-08-09T06:49:07.778188Z",
            "change_id": "5f2f9c636a52967bc7748742"
        },
        {
            "id": "/journals/1517-8692",
            "timestamp": "2020-08-09T06:49:08.025981Z",
            "change_id": "5f2f9c646a52967bc7748743"
        },
        {
            "id": "/journals/0102-7786",
            "timestamp": "2020-08-09T06:49:08.226641Z",
            "change_id": "5f2f9c646a52967bc7748744"
        },
        {
            "id": "/journals/1413-7739",
            "timestamp": "2020-08-09T06:49:08.417852Z",
            "change_id": "5f2f9c646a52967bc7748745"
        },
        {
            "id": "/journals/0034-7280",
            "timestamp": "2020-08-09T06:49:08.631684Z",
            "change_id": "5f2f9c646a52967bc7748746"
        },
        {
            "id": "/journals/0102-3616",
            "timestamp": "2020-08-09T06:49:08.861262Z",
            "change_id": "5f2f9c646a52967bc7748747"
        },
        {
            "id": "/journals/0034-7299",
            "timestamp": "2020-08-09T06:49:09.051267Z",
            "change_id": "5f2f9c656a52967bc7748748"
        },
        {
            "id": "/journals/1984-2961",
            "timestamp": "2020-08-09T06:49:09.301099Z",
            "change_id": "5f2f9c656a52967bc7748749"
        },
        {
            "id": "/journals/1982-6125",
            "timestamp": "2020-08-09T06:49:09.495423Z",
            "change_id": "5f2f9c656a52967bc774874a"
        },
        {
            "id": "/journals/1516-0572",
            "timestamp": "2020-08-09T06:49:09.716011Z",
            "change_id": "5f2f9c656a52967bc774874b"
        },
        {
            "id": "/journals/0034-7329",
            "timestamp": "2020-08-09T06:49:09.981315Z",
            "change_id": "5f2f9c656a52967bc774874c"
        },
        {
            "id": "/journals/0482-5004",
            "timestamp": "2020-08-09T06:49:10.172267Z",
            "change_id": "5f2f9c666a52967bc774874d"
        },
        {
            "id": "/journals/1519-3829",
            "timestamp": "2020-08-09T06:49:10.443089Z",
            "change_id": "5f2f9c666a52967bc774874e"
        },
        {
            "id": "/journals/0303-7657",
            "timestamp": "2020-08-09T06:49:10.655115Z",
            "change_id": "5f2f9c666a52967bc774874f"
        },
        {
            "id": "/journals/1519-9940",
            "timestamp": "2020-08-09T06:49:10.894982Z",
            "change_id": "5f2f9c666a52967bc7748750"
        },
        {
            "id": "/journals/0101-3122",
            "timestamp": "2020-08-09T06:49:11.126968Z",
            "change_id": "5f2f9c676a52967bc7748751"
        },
        {
            "id": "/journals/0103-507X",
            "timestamp": "2020-08-09T06:49:11.325922Z",
            "change_id": "5f2f9c676a52967bc7748752"
        },
        {
            "id": "/journals/0101-8175",
            "timestamp": "2020-08-09T06:49:11.492626Z",
            "change_id": "5f2f9c676a52967bc7748753"
        },
        {
            "id": "/journals/1516-3598",
            "timestamp": "2020-08-09T06:49:11.714473Z",
            "change_id": "5f2f9c676a52967bc7748754"
        },
        {
            "id": "/journals/1516-1846",
            "timestamp": "2020-08-09T06:49:11.951227Z",
            "change_id": "5f2f9c676a52967bc7748755"
        },
        {
            "id": "/journals/1983-2125",
            "timestamp": "2020-08-09T06:49:12.136223Z",
            "change_id": "5f2f9c686a52967bc7748756"
        },
        {
            "id": "/journals/0034-737X",
            "timestamp": "2020-08-09T06:49:12.338312Z",
            "change_id": "5f2f9c686a52967bc7748757"
        },
        {
            "id": "/journals/1806-6690",
            "timestamp": "2020-08-09T06:49:12.505584Z",
            "change_id": "5f2f9c686a52967bc7748758"
        },
        {
            "id": "/journals/1519-7077",
            "timestamp": "2020-08-09T06:49:12.715266Z",
            "change_id": "5f2f9c686a52967bc7748759"
        },
        {
            "id": "/journals/1415-5419",
            "timestamp": "2020-08-09T06:49:13.004831Z",
            "change_id": "5f2f9c696a52967bc774875a"
        },
        {
            "id": "/journals/1808-2432",
            "timestamp": "2020-08-09T06:49:13.269893Z",
            "change_id": "5f2f9c696a52967bc774875b"
        },
        {
            "id": "/journals/2179-8966",
            "timestamp": "2020-08-09T06:49:13.498871Z",
            "change_id": "5f2f9c696a52967bc774875c"
        },
        {
            "id": "/journals/1806-0013",
            "timestamp": "2020-08-09T06:49:13.952837Z",
            "change_id": "5f2f9c696a52967bc774875d"
        },
        {
            "id": "/journals/0104-026X",
            "timestamp": "2020-08-09T06:49:14.172134Z",
            "change_id": "5f2f9c6a6a52967bc774875e"
        },
        {
            "id": "/journals/1983-1447",
            "timestamp": "2020-08-09T06:49:14.376874Z",
            "change_id": "5f2f9c6a6a52967bc774875f"
        },
        {
            "id": "/journals/1983-4195",
            "timestamp": "2020-08-09T06:49:14.570431Z",
            "change_id": "5f2f9c6a6a52967bc7748760"
        },
        {
            "id": "/journals/1414-4980",
            "timestamp": "2020-08-09T06:49:14.755827Z",
            "change_id": "5f2f9c6a6a52967bc7748761"
        },
        {
            "id": "/journals/0104-1169",
            "timestamp": "2020-08-09T06:49:14.957791Z",
            "change_id": "5f2f9c6a6a52967bc7748762"
        },
        {
            "id": "/journals/1415-4714",
            "timestamp": "2020-08-09T06:49:15.172222Z",
            "change_id": "5f2f9c6b6a52967bc7748763"
        },
        {
            "id": "/journals/1980-6523",
            "timestamp": "2020-08-09T06:49:15.377892Z",
            "change_id": "5f2f9c6b6a52967bc7748764"
        },
        {
            "id": "/journals/0103-0582",
            "timestamp": "2020-08-09T06:49:15.602042Z",
            "change_id": "5f2f9c6b6a52967bc7748765"
        },
        {
            "id": "/journals/0104-4230",
            "timestamp": "2020-08-09T06:49:15.800482Z",
            "change_id": "5f2f9c6b6a52967bc7748766"
        },
        {
            "id": "/journals/1983-3083",
            "timestamp": "2020-08-09T06:49:15.970871Z",
            "change_id": "5f2f9c6b6a52967bc7748767"
        },
        {
            "id": "/journals/0080-6234",
            "timestamp": "2020-08-09T06:49:16.147027Z",
            "change_id": "5f2f9c6c6a52967bc7748768"
        },
        {
            "id": "/journals/0102-2555",
            "timestamp": "2020-08-09T06:49:16.326810Z",
            "change_id": "5f2f9c6c6a52967bc7748769"
        },
        {
            "id": "/journals/1516-8034",
            "timestamp": "2020-08-09T06:49:16.509775Z",
            "change_id": "5f2f9c6c6a52967bc774876a"
        },
        {
            "id": "/journals/0037-8682",
            "timestamp": "2020-08-09T06:49:16.734950Z",
            "change_id": "5f2f9c6c6a52967bc774876b"
        },
        {
            "id": "/journals/0080-2107",
            "timestamp": "2020-08-09T06:49:16.956622Z",
            "change_id": "5f2f9c6c6a52967bc774876c"
        },
        {
            "id": "/journals/1415-6555",
            "timestamp": "2020-08-09T06:49:17.153380Z",
            "change_id": "5f2f9c6d6a52967bc774876d"
        },
        {
            "id": "/journals/0034-7612",
            "timestamp": "2020-08-09T06:49:17.324419Z",
            "change_id": "5f2f9c6d6a52967bc774876e"
        },
        {
            "id": "/journals/0034-7590",
            "timestamp": "2020-08-09T06:49:17.506960Z",
            "change_id": "5f2f9c6d6a52967bc774876f"
        },
        {
            "id": "/journals/0034-7701",
            "timestamp": "2020-08-09T06:49:17.698613Z",
            "change_id": "5f2f9c6d6a52967bc7748770"
        },
        {
            "id": "/journals/1415-9848",
            "timestamp": "2020-08-09T06:49:17.912378Z",
            "change_id": "5f2f9c6d6a52967bc7748771"
        },
        {
            "id": "/journals/0103-2003",
            "timestamp": "2020-08-09T06:49:18.110741Z",
            "change_id": "5f2f9c6e6a52967bc7748772"
        },
        {
            "id": "/journals/0034-8309",
            "timestamp": "2020-08-09T06:49:18.296854Z",
            "change_id": "5f2f9c6e6a52967bc7748773"
        },
        {
            "id": "/journals/2359-5639",
            "timestamp": "2020-08-09T06:49:18.497714Z",
            "change_id": "5f2f9c6e6a52967bc7748774"
        },
        {
            "id": "/journals/0001-3714",
            "timestamp": "2020-08-09T06:49:18.712698Z",
            "change_id": "5f2f9c6e6a52967bc7748775"
        },
        {
            "id": "/journals/1415-5273",
            "timestamp": "2020-08-09T06:49:18.887374Z",
            "change_id": "5f2f9c6e6a52967bc7748776"
        },
        {
            "id": "/journals/1807-2577",
            "timestamp": "2020-08-09T06:49:19.077787Z",
            "change_id": "5f2f9c6f6a52967bc7748777"
        },
        {
            "id": "/journals/0103-0663",
            "timestamp": "2020-08-09T06:49:19.269724Z",
            "change_id": "5f2f9c6f6a52967bc7748778"
        },
        {
            "id": "/journals/0101-8108",
            "timestamp": "2020-08-09T06:49:19.451474Z",
            "change_id": "5f2f9c6f6a52967bc7748779"
        },
        {
            "id": "/journals/0034-8910",
            "timestamp": "2020-08-09T06:49:19.684830Z",
            "change_id": "5f2f9c6f6a52967bc774877a"
        },
        {
            "id": "/journals/0104-4478",
            "timestamp": "2020-08-09T06:49:19.899293Z",
            "change_id": "5f2f9c6f6a52967bc774877b"
        },
        {
            "id": "/journals/0100-6991",
            "timestamp": "2020-08-09T06:49:20.088543Z",
            "change_id": "5f2f9c706a52967bc774877c"
        },
        {
            "id": "/journals/0104-8023",
            "timestamp": "2020-08-09T06:49:20.311748Z",
            "change_id": "5f2f9c706a52967bc774877d"
        },
        {
            "id": "/journals/0041-8781",
            "timestamp": "2020-08-09T06:49:20.551138Z",
            "change_id": "5f2f9c706a52967bc774877e"
        },
        {
            "id": "/journals/0020-3874",
            "timestamp": "2020-08-09T06:49:20.764060Z",
            "change_id": "5f2f9c706a52967bc774877f"
        },
        {
            "id": "/journals/0036-4665",
            "timestamp": "2020-08-09T06:49:20.944511Z",
            "change_id": "5f2f9c706a52967bc7748780"
        },
        {
            "id": "/journals/0100-6762",
            "timestamp": "2020-08-09T06:49:21.128826Z",
            "change_id": "5f2f9c716a52967bc7748781"
        },
        {
            "id": "/journals/2175-7860",
            "timestamp": "2020-08-09T06:49:21.323687Z",
            "change_id": "5f2f9c716a52967bc7748782"
        },
        {
            "id": "/journals/1516-3180",
            "timestamp": "2020-08-09T06:49:21.519202Z",
            "change_id": "5f2f9c716a52967bc7748783"
        },
        {
            "id": "/journals/0104-1290",
            "timestamp": "2020-08-09T06:49:21.693502Z",
            "change_id": "5f2f9c716a52967bc7748784"
        },
        {
            "id": "/journals/0103-1104",
            "timestamp": "2020-08-09T06:49:21.899234Z",
            "change_id": "5f2f9c716a52967bc7748785"
        },
        {
            "id": "/journals/0103-1759",
            "timestamp": "2020-08-09T06:49:22.109774Z",
            "change_id": "5f2f9c726a52967bc7748786"
        },
        {
            "id": "/journals/0103-9016",
            "timestamp": "2020-08-09T06:49:22.313618Z",
            "change_id": "5f2f9c726a52967bc7748787"
        },
        {
            "id": "/journals/1678-3166",
            "timestamp": "2020-08-09T06:49:22.514387Z",
            "change_id": "5f2f9c726a52967bc7748788"
        },
        {
            "id": "/journals/2177-7055",
            "timestamp": "2020-08-09T06:49:22.729753Z",
            "change_id": "5f2f9c726a52967bc7748789"
        },
        {
            "id": "/journals/0101-6628",
            "timestamp": "2020-08-09T06:49:22.948581Z",
            "change_id": "5f2f9c726a52967bc774878a"
        },
        {
            "id": "/journals/1984-6487",
            "timestamp": "2020-08-09T06:49:23.183930Z",
            "change_id": "5f2f9c736a52967bc774878b"
        },
        {
            "id": "/journals/1982-4513",
            "timestamp": "2020-08-09T06:49:23.394325Z",
            "change_id": "5f2f9c736a52967bc774878c"
        },
        {
            "id": "/journals/0102-6992",
            "timestamp": "2020-08-09T06:49:23.575958Z",
            "change_id": "5f2f9c736a52967bc774878d"
        },
        {
            "id": "/journals/2238-3875",
            "timestamp": "2020-08-09T06:49:23.786671Z",
            "change_id": "5f2f9c736a52967bc774878e"
        },
        {
            "id": "/journals/1517-4522",
            "timestamp": "2020-08-09T06:49:24.005618Z",
            "change_id": "5f2f9c746a52967bc774878f"
        },
        {
            "id": "/journals/0104-9224",
            "timestamp": "2020-08-09T06:49:24.194609Z",
            "change_id": "5f2f9c746a52967bc7748790"
        },
        {
            "id": "/journals/0100-5405",
            "timestamp": "2020-08-09T06:49:24.409194Z",
            "change_id": "5f2f9c746a52967bc7748791"
        },
        {
            "id": "/journals/1806-6445",
            "timestamp": "2020-08-09T06:49:24.622171Z",
            "change_id": "5f2f9c746a52967bc7748792"
        },
        {
            "id": "/journals/0102-8839",
            "timestamp": "2020-08-09T06:49:24.837179Z",
            "change_id": "5f2f9c746a52967bc7748793"
        },
        {
            "id": "/journals/2179-8451",
            "timestamp": "2020-08-09T06:49:25.056107Z",
            "change_id": "5f2f9c756a52967bc7748794"
        },
        {
            "id": "/journals/1413-7704",
            "timestamp": "2020-08-09T06:49:25.253761Z",
            "change_id": "5f2f9c756a52967bc7748795"
        },
        {
            "id": "/journals/0103-2070",
            "timestamp": "2020-08-09T06:49:25.490543Z",
            "change_id": "5f2f9c756a52967bc7748796"
        },
        {
            "id": "/journals/0104-0707",
            "timestamp": "2020-08-09T06:49:25.715184Z",
            "change_id": "5f2f9c756a52967bc7748797"
        },
        {
            "id": "/journals/2197-0025",
            "timestamp": "2020-08-09T06:49:25.964785Z",
            "change_id": "5f2f9c756a52967bc7748798"
        },
        {
            "id": "/journals/2237-101X",
            "timestamp": "2020-08-09T06:49:26.189219Z",
            "change_id": "5f2f9c766a52967bc7748799"
        },
        {
            "id": "/journals/1981-7746",
            "timestamp": "2020-08-09T06:49:26.366505Z",
            "change_id": "5f2f9c766a52967bc774879a"
        },
        {
            "id": "/journals/0103-1813",
            "timestamp": "2020-08-09T06:49:26.577448Z",
            "change_id": "5f2f9c766a52967bc774879b"
        },
        {
            "id": "/journals/0101-3173",
            "timestamp": "2020-08-09T06:49:26.776963Z",
            "change_id": "5f2f9c766a52967bc774879c"
        },
        {
            "id": "/journals/0103-3786",
            "timestamp": "2020-08-09T06:49:26.963473Z",
            "change_id": "5f2f9c766a52967bc774879d"
        },
        {
            "id": "/journals/2237-6089",
            "timestamp": "2020-08-09T06:49:27.216696Z",
            "change_id": "5f2f9c776a52967bc774879e"
        },
        {
            "id": "/journals/2358-1883",
            "timestamp": "2020-08-09T06:49:27.439186Z",
            "change_id": "5f2f9c776a52967bc774879f"
        },
        {
            "id": "/journals/1982-5676",
            "timestamp": "2020-08-09T06:49:27.613993Z",
            "change_id": "5f2f9c776a52967bc77487a0"
        },
        {
            "id": "/journals/1983-7151",
            "timestamp": "2020-08-09T06:49:27.811949Z",
            "change_id": "5f2f9c776a52967bc77487a1"
        },
        {
            "id": "/journals/0104-8775",
            "timestamp": "2020-08-09T06:49:28.010864Z",
            "change_id": "5f2f9c786a52967bc77487a2"
        },
        {
            "id": "/journals/1809-4341",
            "timestamp": "2020-08-09T06:49:28.231203Z",
            "change_id": "5f2f9c786a52967bc77487a3"
        },
        {
            "id": "/journals/1984-4670",
            "timestamp": "2020-08-09T06:49:28.470852Z",
            "change_id": "5f2f9c786a52967bc77487a4"
        },
        {
            "id": "/journals/2175-3369",
            "timestamp": "2020-08-09T06:49:28.656954Z",
            "change_id": "5f2f9c786a52967bc77487a5"
        },
        {
            "id": "/journals/1516-1498",
            "timestamp": "2020-08-09T06:49:28.895105Z",
            "change_id": "5f2f9c786a52967bc77487a6"
        },
        {
            "id": "/bundles/0001-3714-1998-v29-n3",
            "timestamp": "2020-08-09T06:49:54.453614Z",
            "change_id": "5f2f9c926a52967bc77487a7"
        },
        {
            "id": "/bundles/0001-3714-1998-v29-n4",
            "timestamp": "2020-08-09T06:49:54.714990Z",
            "change_id": "5f2f9c926a52967bc77487a8"
        },
        {
            "id": "/bundles/0001-3714-1999-v30-n1",
            "timestamp": "2020-08-09T06:49:54.945572Z",
            "change_id": "5f2f9c926a52967bc77487a9"
        },
        {
            "id": "/bundles/0001-3714-1999-v30-n2",
            "timestamp": "2020-08-09T06:49:55.206168Z",
            "change_id": "5f2f9c936a52967bc77487aa"
        },
        {
            "id": "/bundles/0001-3714-1999-v30-n3",
            "timestamp": "2020-08-09T06:49:55.463786Z",
            "change_id": "5f2f9c936a52967bc77487ab"
        },
        {
            "id": "/bundles/0001-3714-1999-v30-n4",
            "timestamp": "2020-08-09T06:49:55.656757Z",
            "change_id": "5f2f9c936a52967bc77487ac"
        },
        {
            "id": "/bundles/0001-3765-2000-v72-n1",
            "timestamp": "2020-08-09T06:49:55.852791Z",
            "change_id": "5f2f9c936a52967bc77487ad"
        },
        {
            "id": "/bundles/0001-3765-2000-v72-n2",
            "timestamp": "2020-08-09T06:49:56.090695Z",
            "change_id": "5f2f9c946a52967bc77487ae"
        },
        {
            "id": "/bundles/0001-3765-2000-v72-n3",
            "timestamp": "2020-08-09T06:49:56.306523Z",
            "change_id": "5f2f9c946a52967bc77487af"
        },
        {
            "id": "/bundles/0001-3765-2000-v72-n4",
            "timestamp": "2020-08-09T06:49:56.522599Z",
            "change_id": "5f2f9c946a52967bc77487b0"
        },
        {
            "id": "/bundles/0001-3765-2001-v73-n1",
            "timestamp": "2020-08-09T06:49:56.767350Z",
            "change_id": "5f2f9c946a52967bc77487b1"
        },
        {
            "id": "/bundles/0001-3765-2001-v73-n2",
            "timestamp": "2020-08-09T06:49:56.986061Z",
            "change_id": "5f2f9c946a52967bc77487b2"
        },
        {
            "id": "/bundles/0001-3765-2001-v73-n3",
            "timestamp": "2020-08-09T06:49:57.216884Z",
            "change_id": "5f2f9c956a52967bc77487b3"
        },
        {
            "id": "/bundles/0001-3765-2001-v73-n4",
            "timestamp": "2020-08-09T06:49:57.497142Z",
            "change_id": "5f2f9c956a52967bc77487b4"
        },
        {
            "id": "/bundles/0001-3765-2002-v74-n1",
            "timestamp": "2020-08-09T06:49:57.675373Z",
            "change_id": "5f2f9c956a52967bc77487b5"
        },
        {
            "id": "/bundles/0001-3765-2002-v74-n2",
            "timestamp": "2020-08-09T06:49:57.884822Z",
            "change_id": "5f2f9c956a52967bc77487b6"
        },
        {
            "id": "/bundles/0001-3765-2002-v74-n3",
            "timestamp": "2020-08-09T06:49:58.141703Z",
            "change_id": "5f2f9c966a52967bc77487b7"
        },
        {
            "id": "/bundles/0001-3765-2002-v74-n4",
            "timestamp": "2020-08-09T06:49:58.351977Z",
            "change_id": "5f2f9c966a52967bc77487b8"
        },
        {
            "id": "/bundles/0001-3765-2003-v75-n1",
            "timestamp": "2020-08-09T06:49:58.566022Z",
            "change_id": "5f2f9c966a52967bc77487b9"
        },
        {
            "id": "/bundles/0001-3765-2003-v75-n2",
            "timestamp": "2020-08-09T06:49:59.145557Z",
            "change_id": "5f2f9c976a52967bc77487ba"
        },
        {
            "id": "/bundles/0001-3765-2003-v75-n3",
            "timestamp": "2020-08-09T06:50:00.288751Z",
            "change_id": "5f2f9c986a52967bc77487bb"
        },
        {
            "id": "/bundles/0001-3765-2003-v75-n4",
            "timestamp": "2020-08-09T06:50:00.545169Z",
            "change_id": "5f2f9c986a52967bc77487bc"
        },
        {
            "id": "/bundles/0001-3765-2004-v76-n1",
            "timestamp": "2020-08-09T06:50:00.830074Z",
            "change_id": "5f2f9c986a52967bc77487bd"
        },
        {
            "id": "/bundles/0001-3765-2004-v76-n2",
            "timestamp": "2020-08-09T06:50:01.065927Z",
            "change_id": "5f2f9c996a52967bc77487be"
        },
        {
            "id": "/bundles/0001-3765-2004-v76-n3",
            "timestamp": "2020-08-09T06:50:01.293690Z",
            "change_id": "5f2f9c996a52967bc77487bf"
        },
        {
            "id": "/bundles/0001-3765-2004-v76-n4",
            "timestamp": "2020-08-09T06:50:01.534951Z",
            "change_id": "5f2f9c996a52967bc77487c0"
        },
        {
            "id": "/bundles/0001-3765-2005-v77-n1",
            "timestamp": "2020-08-09T06:50:01.731827Z",
            "change_id": "5f2f9c996a52967bc77487c1"
        },
        {
            "id": "/bundles/0001-3765-2005-v77-n2",
            "timestamp": "2020-08-09T06:50:01.942703Z",
            "change_id": "5f2f9c996a52967bc77487c2"
        },
        {
            "id": "/bundles/0001-3765-2005-v77-n3",
            "timestamp": "2020-08-09T06:50:02.195567Z",
            "change_id": "5f2f9c9a6a52967bc77487c3"
        },
        {
            "id": "/bundles/0001-3765-2005-v77-n4",
            "timestamp": "2020-08-09T06:50:02.419385Z",
            "change_id": "5f2f9c9a6a52967bc77487c4"
        },
        {
            "id": "/bundles/0001-3765-2006-v78-n1",
            "timestamp": "2020-08-09T06:50:02.661611Z",
            "change_id": "5f2f9c9a6a52967bc77487c5"
        },
        {
            "id": "/bundles/0001-3765-2006-v78-n2",
            "timestamp": "2020-08-09T06:50:02.892440Z",
            "change_id": "5f2f9c9a6a52967bc77487c6"
        },
        {
            "id": "/bundles/0001-3765-2006-v78-n3",
            "timestamp": "2020-08-09T06:50:03.110024Z",
            "change_id": "5f2f9c9b6a52967bc77487c7"
        },
        {
            "id": "/bundles/0001-3765-2006-v78-n4",
            "timestamp": "2020-08-09T06:50:03.308123Z",
            "change_id": "5f2f9c9b6a52967bc77487c8"
        },
        {
            "id": "/bundles/0001-3765-2007-v79-n1",
            "timestamp": "2020-08-09T06:50:03.498991Z",
            "change_id": "5f2f9c9b6a52967bc77487c9"
        },
        {
            "id": "/bundles/0001-3765-2007-v79-n2",
            "timestamp": "2020-08-09T06:50:03.981580Z",
            "change_id": "5f2f9c9b6a52967bc77487ca"
        },
        {
            "id": "/bundles/0001-3765-2007-v79-n3",
            "timestamp": "2020-08-09T06:50:04.194615Z",
            "change_id": "5f2f9c9c6a52967bc77487cb"
        },
        {
            "id": "/bundles/0001-3765-2007-v79-n4",
            "timestamp": "2020-08-09T06:50:04.432190Z",
            "change_id": "5f2f9c9c6a52967bc77487cc"
        },
        {
            "id": "/bundles/0001-3765-2008-v80-n1",
            "timestamp": "2020-08-09T06:50:04.685316Z",
            "change_id": "5f2f9c9c6a52967bc77487cd"
        },
        {
            "id": "/bundles/0001-3765-2008-v80-n2",
            "timestamp": "2020-08-09T06:50:04.896518Z",
            "change_id": "5f2f9c9c6a52967bc77487ce"
        },
        {
            "id": "/bundles/0001-3765-2008-v80-n3",
            "timestamp": "2020-08-09T06:50:05.110915Z",
            "change_id": "5f2f9c9d6a52967bc77487cf"
        },
        {
            "id": "/bundles/0001-3765-2008-v80-n4",
            "timestamp": "2020-08-09T06:50:05.342408Z",
            "change_id": "5f2f9c9d6a52967bc77487d0"
        },
        {
            "id": "/bundles/0001-3765-2009-v81-n1",
            "timestamp": "2020-08-09T06:50:05.548026Z",
            "change_id": "5f2f9c9d6a52967bc77487d1"
        },
        {
            "id": "/bundles/0001-3765-2009-v81-n2",
            "timestamp": "2020-08-09T06:50:05.800774Z",
            "change_id": "5f2f9c9d6a52967bc77487d2"
        },
        {
            "id": "/bundles/0001-3765-2009-v81-n3",
            "timestamp": "2020-08-09T06:50:06.066704Z",
            "change_id": "5f2f9c9e6a52967bc77487d3"
        },
        {
            "id": "/bundles/0001-3765-2009-v81-n4",
            "timestamp": "2020-08-09T06:50:06.270181Z",
            "change_id": "5f2f9c9e6a52967bc77487d4"
        },
        {
            "id": "/bundles/0001-3765-2010-v82-n1",
            "timestamp": "2020-08-09T06:50:06.472297Z",
            "change_id": "5f2f9c9e6a52967bc77487d5"
        },
        {
            "id": "/bundles/0001-3765-2010-v82-n2",
            "timestamp": "2020-08-09T06:50:06.712393Z",
            "change_id": "5f2f9c9e6a52967bc77487d6"
        },
        {
            "id": "/bundles/0001-3765-2010-v82-n3",
            "timestamp": "2020-08-09T06:50:06.906268Z",
            "change_id": "5f2f9c9e6a52967bc77487d7"
        },
        {
            "id": "/bundles/0001-3765-2010-v82-n4",
            "timestamp": "2020-08-09T06:50:07.122634Z",
            "change_id": "5f2f9c9f6a52967bc77487d8"
        },
        {
            "id": "/bundles/0001-3765-2011-v83-n1",
            "timestamp": "2020-08-09T06:50:07.388720Z",
            "change_id": "5f2f9c9f6a52967bc77487d9"
        },
        {
            "id": "/bundles/0001-3765-2011-v83-n2",
            "timestamp": "2020-08-09T06:50:07.617504Z",
            "change_id": "5f2f9c9f6a52967bc77487da"
        },
        {
            "id": "/bundles/0001-3765-2011-v83-n3",
            "timestamp": "2020-08-09T06:50:07.830243Z",
            "change_id": "5f2f9c9f6a52967bc77487db"
        },
        {
            "id": "/bundles/0001-3765-2011-v83-n4",
            "timestamp": "2020-08-09T06:50:08.087350Z",
            "change_id": "5f2f9ca06a52967bc77487dc"
        },
        {
            "id": "/bundles/0001-3765-2012-v84-n1",
            "timestamp": "2020-08-09T06:50:08.303864Z",
            "change_id": "5f2f9ca06a52967bc77487dd"
        },
        {
            "id": "/bundles/0001-3765-2012-v84-n2",
            "timestamp": "2020-08-09T06:50:08.491663Z",
            "change_id": "5f2f9ca06a52967bc77487de"
        },
        {
            "id": "/bundles/0001-3765-2012-v84-n3",
            "timestamp": "2020-08-09T06:50:08.773906Z",
            "change_id": "5f2f9ca06a52967bc77487df"
        },
        {
            "id": "/bundles/0001-3765-2012-v84-n4",
            "timestamp": "2020-08-09T06:50:09.017093Z",
            "change_id": "5f2f9ca16a52967bc77487e0"
        },
        {
            "id": "/bundles/0001-3765-2013-v85-n1",
            "timestamp": "2020-08-09T06:50:09.243412Z",
            "change_id": "5f2f9ca16a52967bc77487e1"
        },
        {
            "id": "/bundles/0001-3765-2013-v85-n2",
            "timestamp": "2020-08-09T06:50:09.520635Z",
            "change_id": "5f2f9ca16a52967bc77487e2"
        },
        {
            "id": "/bundles/0001-3765-2013-v85-n3",
            "timestamp": "2020-08-09T06:50:09.794684Z",
            "change_id": "5f2f9ca16a52967bc77487e3"
        },
        {
            "id": "/bundles/0001-3765-2013-v85-n4",
            "timestamp": "2020-08-09T06:50:10.002260Z",
            "change_id": "5f2f9ca26a52967bc77487e4"
        },
        {
            "id": "/bundles/0001-3765-2014-v86-n1",
            "timestamp": "2020-08-09T06:50:10.194881Z",
            "change_id": "5f2f9ca26a52967bc77487e5"
        },
        {
            "id": "/bundles/0001-3765-2014-v86-n2",
            "timestamp": "2020-08-09T06:50:10.373730Z",
            "change_id": "5f2f9ca26a52967bc77487e6"
        },
        {
            "id": "/bundles/0001-3765-2014-v86-n3",
            "timestamp": "2020-08-09T06:50:10.584807Z",
            "change_id": "5f2f9ca26a52967bc77487e7"
        },
        {
            "id": "/bundles/0001-3765-2014-v86-n4",
            "timestamp": "2020-08-09T06:50:10.801841Z",
            "change_id": "5f2f9ca26a52967bc77487e8"
        },
        {
            "id": "/bundles/0001-3765-2015-v87-n1",
            "timestamp": "2020-08-09T06:50:11.018231Z",
            "change_id": "5f2f9ca36a52967bc77487e9"
        },
        {
            "id": "/bundles/0001-3765-2015-v87-n2",
            "timestamp": "2020-08-09T06:50:11.222877Z",
            "change_id": "5f2f9ca36a52967bc77487ea"
        },
        {
            "id": "/bundles/0001-3765-2015-v87-n2-s0",
            "timestamp": "2020-08-09T06:50:11.425320Z",
            "change_id": "5f2f9ca36a52967bc77487eb"
        },
        {
            "id": "/bundles/0001-3765-2015-v87-n3",
            "timestamp": "2020-08-09T06:50:11.605061Z",
            "change_id": "5f2f9ca36a52967bc77487ec"
        },
        {
            "id": "/bundles/0001-3765-2015-v87-n4",
            "timestamp": "2020-08-09T06:50:11.797572Z",
            "change_id": "5f2f9ca36a52967bc77487ed"
        },
        {
            "id": "/bundles/0001-3765-2016-v88-n1",
            "timestamp": "2020-08-09T06:50:12.039983Z",
            "change_id": "5f2f9ca46a52967bc77487ee"
        },
        {
            "id": "/bundles/0001-3765-2016-v88-s1",
            "timestamp": "2020-08-09T06:50:12.234052Z",
            "change_id": "5f2f9ca46a52967bc77487ef"
        },
        {
            "id": "/bundles/0001-3765-2016-v88-n2",
            "timestamp": "2020-08-09T06:50:12.417455Z",
            "change_id": "5f2f9ca46a52967bc77487f0"
        },
        {
            "id": "/bundles/0001-3765-2016-v88-n3",
            "timestamp": "2020-08-09T06:50:12.618010Z",
            "change_id": "5f2f9ca46a52967bc77487f1"
        },
        {
            "id": "/bundles/0001-3765-2016-v88-n3-s0",
            "timestamp": "2020-08-09T06:50:12.814577Z",
            "change_id": "5f2f9ca46a52967bc77487f2"
        },
        {
            "id": "/bundles/0001-3765-2016-v88-n4",
            "timestamp": "2020-08-09T06:50:13.004121Z",
            "change_id": "5f2f9ca56a52967bc77487f3"
        },
        {
            "id": "/bundles/0001-3765-2017-v89-n1",
            "timestamp": "2020-08-09T06:50:13.185124Z",
            "change_id": "5f2f9ca56a52967bc77487f4"
        },
        {
            "id": "/bundles/0001-3765-2017-v89-n1-s0",
            "timestamp": "2020-08-09T06:50:13.387476Z",
            "change_id": "5f2f9ca56a52967bc77487f5"
        },
        {
            "id": "/bundles/0001-3765-2017-v89-n2",
            "timestamp": "2020-08-09T06:50:13.548506Z",
            "change_id": "5f2f9ca56a52967bc77487f6"
        },
        {
            "id": "/bundles/0001-3765-2017-v89-n3",
            "timestamp": "2020-08-09T06:50:13.743823Z",
            "change_id": "5f2f9ca56a52967bc77487f7"
        },
        {
            "id": "/bundles/0001-3765-2017-v89-n3-s0",
            "timestamp": "2020-08-09T06:50:13.928486Z",
            "change_id": "5f2f9ca56a52967bc77487f8"
        },
        {
            "id": "/bundles/0001-3765-2017-v89-n4",
            "timestamp": "2020-08-09T06:50:14.111357Z",
            "change_id": "5f2f9ca66a52967bc77487f9"
        },
        {
            "id": "/bundles/0001-3765-2018-v90-n1",
            "timestamp": "2020-08-09T06:50:14.364736Z",
            "change_id": "5f2f9ca66a52967bc77487fa"
        },
        {
            "id": "/bundles/0001-3765-2018-v90-n1-s1",
            "timestamp": "2020-08-09T06:50:14.555200Z",
            "change_id": "5f2f9ca66a52967bc77487fb"
        },
        {
            "id": "/bundles/0001-3765-2018-v90-n1-s2",
            "timestamp": "2020-08-09T06:50:14.746847Z",
            "change_id": "5f2f9ca66a52967bc77487fc"
        },
        {
            "id": "/bundles/0001-3765-2018-v90-n2",
            "timestamp": "2020-08-09T06:50:14.952361Z",
            "change_id": "5f2f9ca66a52967bc77487fd"
        },
        {
            "id": "/bundles/0001-3765-2018-v90-n2-s1",
            "timestamp": "2020-08-09T06:50:15.179352Z",
            "change_id": "5f2f9ca76a52967bc77487fe"
        },
        {
            "id": "/bundles/0001-3765-2018-v90-n3",
            "timestamp": "2020-08-09T06:50:15.388092Z",
            "change_id": "5f2f9ca76a52967bc77487ff"
        },
        {
            "id": "/bundles/0001-3765-2018-v90-n4",
            "timestamp": "2020-08-09T06:50:15.665074Z",
            "change_id": "5f2f9ca76a52967bc7748800"
        },
        {
            "id": "/bundles/0001-3765-2019-v91-n1",
            "timestamp": "2020-08-09T06:50:15.857161Z",
            "change_id": "5f2f9ca76a52967bc7748801"
        },
        {
            "id": "/bundles/0001-3765-2019-v91-s1",
            "timestamp": "2020-08-09T06:50:16.052146Z",
            "change_id": "5f2f9ca86a52967bc7748802"
        },
        {
            "id": "/bundles/0001-3765-2019-v91-n2",
            "timestamp": "2020-08-09T06:50:16.303732Z",
            "change_id": "5f2f9ca86a52967bc7748803"
        },
        {
            "id": "/bundles/0001-3765-2019-v91-s2",
            "timestamp": "2020-08-09T06:50:16.869459Z",
            "change_id": "5f2f9ca86a52967bc7748804"
        },
        {
            "id": "/bundles/0001-3765-2019-v91-n3",
            "timestamp": "2020-08-09T06:50:17.065922Z",
            "change_id": "5f2f9ca96a52967bc7748805"
        },
        {
            "id": "/bundles/0001-3765-2019-v91-s3",
            "timestamp": "2020-08-09T06:50:17.259132Z",
            "change_id": "5f2f9ca96a52967bc7748806"
        },
        {
            "id": "/bundles/0001-3765-2019-v91-n4",
            "timestamp": "2020-08-09T06:50:17.468745Z",
            "change_id": "5f2f9ca96a52967bc7748807"
        },
        {
            "id": "/bundles/0001-3765-2020-v92-n1",
            "timestamp": "2020-08-09T06:50:17.631486Z",
            "change_id": "5f2f9ca96a52967bc7748808"
        },
        {
            "id": "/bundles/0001-3765-2020-v92-s1",
            "timestamp": "2020-08-09T06:50:17.793449Z",
            "change_id": "5f2f9ca96a52967bc7748809"
        },
        {
            "id": "/bundles/0001-3765-2020-v92-n2",
            "timestamp": "2020-08-09T06:50:17.944329Z",
            "change_id": "5f2f9ca96a52967bc774880a"
        },
        {
            "id": "/bundles/0001-3765-2020-v92-s2",
            "timestamp": "2020-08-09T06:50:18.131285Z",
            "change_id": "5f2f9caa6a52967bc774880b"
        },
        {
            "id": "/bundles/0001-3765-2020-v92-n3",
            "timestamp": "2020-08-09T06:50:18.330079Z",
            "change_id": "5f2f9caa6a52967bc774880c"
        },
        {
            "id": "/bundles/0002-0591-2012-n45",
            "timestamp": "2020-08-09T06:50:18.523072Z",
            "change_id": "5f2f9caa6a52967bc774880d"
        },
        {
            "id": "/bundles/0002-0591-2012-n46",
            "timestamp": "2020-08-09T06:50:18.735041Z",
            "change_id": "5f2f9caa6a52967bc774880e"
        },
        {
            "id": "/bundles/0002-0591-2013-n47",
            "timestamp": "2020-08-09T06:50:18.905785Z",
            "change_id": "5f2f9caa6a52967bc774880f"
        },
        {
            "id": "/bundles/0002-0591-2013-n48",
            "timestamp": "2020-08-09T06:50:19.106191Z",
            "change_id": "5f2f9cab6a52967bc7748810"
        },
        {
            "id": "/bundles/0002-0591-2014-n49",
            "timestamp": "2020-08-09T06:50:19.314349Z",
            "change_id": "5f2f9cab6a52967bc7748811"
        },
        {
            "id": "/bundles/0002-0591-2014-n50",
            "timestamp": "2020-08-09T06:50:19.505137Z",
            "change_id": "5f2f9cab6a52967bc7748812"
        },
        {
            "id": "/bundles/0004-2730-1998-v42-n4",
            "timestamp": "2020-08-09T06:50:19.691895Z",
            "change_id": "5f2f9cab6a52967bc7748813"
        },
        {
            "id": "/bundles/0004-2730-1998-v42-n6",
            "timestamp": "2020-08-09T06:50:19.883108Z",
            "change_id": "5f2f9cab6a52967bc7748814"
        },
        {
            "id": "/bundles/0004-2730-1999-v43-n1",
            "timestamp": "2020-08-09T06:50:20.104950Z",
            "change_id": "5f2f9cac6a52967bc7748815"
        },
        {
            "id": "/bundles/0004-2730-1999-v43-n2",
            "timestamp": "2020-08-09T06:50:20.290184Z",
            "change_id": "5f2f9cac6a52967bc7748816"
        },
        {
            "id": "/bundles/0004-2730-1999-v43-n3",
            "timestamp": "2020-08-09T06:50:20.501842Z",
            "change_id": "5f2f9cac6a52967bc7748817"
        },
        {
            "id": "/bundles/0004-2730-1999-v43-n4",
            "timestamp": "2020-08-09T06:50:20.732193Z",
            "change_id": "5f2f9cac6a52967bc7748818"
        },
        {
            "id": "/bundles/0004-2730-1999-v43-n5",
            "timestamp": "2020-08-09T06:50:20.937190Z",
            "change_id": "5f2f9cac6a52967bc7748819"
        },
        {
            "id": "/bundles/0004-2730-1999-v43-n6",
            "timestamp": "2020-08-09T06:50:21.113790Z",
            "change_id": "5f2f9cad6a52967bc774881a"
        },
        {
            "id": "/bundles/0004-2730-2000-v44-n1",
            "timestamp": "2020-08-09T06:50:21.347371Z",
            "change_id": "5f2f9cad6a52967bc774881b"
        },
        {
            "id": "/bundles/0004-2730-2000-v44-n2",
            "timestamp": "2020-08-09T06:50:21.535783Z",
            "change_id": "5f2f9cad6a52967bc774881c"
        },
        {
            "id": "/bundles/0004-2730-2000-v44-n3",
            "timestamp": "2020-08-09T06:50:21.725245Z",
            "change_id": "5f2f9cad6a52967bc774881d"
        },
        {
            "id": "/bundles/0004-2730-2000-v44-n4",
            "timestamp": "2020-08-09T06:50:21.951805Z",
            "change_id": "5f2f9cad6a52967bc774881e"
        },
        {
            "id": "/bundles/0004-2730-2000-v44-n5",
            "timestamp": "2020-08-09T06:50:22.164089Z",
            "change_id": "5f2f9cae6a52967bc774881f"
        },
        {
            "id": "/bundles/0004-2730-2000-v44-n6",
            "timestamp": "2020-08-09T06:50:23.005931Z",
            "change_id": "5f2f9caf6a52967bc7748820"
        }
    ]

}


```

### Recurso não encontrado

`Status: 404 Not Found`