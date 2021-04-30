## Obtém _front-matter_ do documento

Obtém metadados presentes no _front-matter_ do documento a partir de seu identificador.
Os metadados retornados estarão codificados em JSON e todas as marcações de formatação
serão removidas.

`GET /documents/{doc}/front`

### Parâmetros

| Nome   | Tipo   | Contexto | Descrição                                                 |
|--------|--------|----------|-----------------------------------------------------------|
| accept | string | header   | É opcional. O único valor suportado é `application/json`. | 

### Exemplos

Shell

```bash
curl \
  -H "Accept: application/json" \
  https://kernel.scielo.br/documents/JHVKpRBtgd47h5F6YDz6mSm/front
```

### Resposta

`Status: 200 OK`

```json
{
    "article": [{
        "type": ["research-article"],
        "lang": ["pt"]
    }],
    "article_meta": [{
        "article_doi": ["10.1590/1980-4415v34n67a18"],
        "article_publisher_id": ["JHVKpRBtgd47h5F6YDz6mSm", "S0103-636X2020000200719", "1980-4415v34n67a18"],
        "scielo_pid_v1": [],
        "scielo_pid_v2": ["S0103-636X2020000200719"],
        "scielo_pid_v3": ["JHVKpRBtgd47h5F6YDz6mSm"],
        "article_title": ["Uma Reflex\u00e3o de Professores sobre Demonstra\u00e7\u00f5es Relativas \u00e0 Irracionalidade de 2"],
        "article_title_lang": [],
        "abstract": ["Resumo Neste artigo, s\u00e3o apresentadas pondera\u00e7\u00f5es a respeito de uma reflex\u00e3o em grupo sobre a an\u00e1lise dos erros cometidos em uma atividade proposta a professores que s\u00e3o alunos de um mestrado profissional em Matem\u00e1tica. A discuss\u00e3o realizada diz respeito a um conte\u00fado matem\u00e1tico que \u00e9 ensinado na Educa\u00e7\u00e3o B\u00e1sica, bem como \u00e0 reflex\u00e3o dos sujeitos quanto \u00e0s respostas apresentadas a uma atividade desenvolvida relacionada a esse conte\u00fado. De car\u00e1ter qualitativo, este trabalho teve como instrumentos de coleta de dados a produ\u00e7\u00e3o textual dos sujeitos, as observa\u00e7\u00f5es realizadas pelas autoras e anotadas em um di\u00e1rio de campo, al\u00e9m de um question\u00e1rio (online). Como aportes te\u00f3ricos, utilizaram-se metodologias decorrentes da An\u00e1lise de Erros, visando classificar os erros cometidos, para posterior discuss\u00e3o e reflex\u00e3o em grupo. Os resultados indicam que os participantes perceberam como relevante a reflex\u00e3o realizada, pois manifestaram reconhecer como fundamental que o professor leve em considera\u00e7\u00e3o os erros dos alunos em suas atividades de sala de aula. Constatou-se, tamb\u00e9m uma fragilidade com rela\u00e7\u00e3o \u00e0 argumenta\u00e7\u00e3o dos participantes em Matem\u00e1tica, o que reitera, para as autoras deste estudo, a necessidade de o profissional manter-se em forma\u00e7\u00e3o continuada."],
        "abstract_title": ["Resumo"],
        "abstract_p": ["Neste artigo, s\u00e3o apresentadas pondera\u00e7\u00f5es a respeito de uma reflex\u00e3o em grupo sobre a an\u00e1lise dos erros cometidos em uma atividade proposta a professores que s\u00e3o alunos de um mestrado profissional em Matem\u00e1tica. A discuss\u00e3o realizada diz respeito a um conte\u00fado matem\u00e1tico que \u00e9 ensinado na Educa\u00e7\u00e3o B\u00e1sica, bem como \u00e0 reflex\u00e3o dos sujeitos quanto \u00e0s respostas apresentadas a uma atividade desenvolvida relacionada a esse conte\u00fado. De car\u00e1ter qualitativo, este trabalho teve como instrumentos de coleta de dados a produ\u00e7\u00e3o textual dos sujeitos, as observa\u00e7\u00f5es realizadas pelas autoras e anotadas em um di\u00e1rio de campo, al\u00e9m de um question\u00e1rio (online). Como aportes te\u00f3ricos, utilizaram-se metodologias decorrentes da An\u00e1lise de Erros, visando classificar os erros cometidos, para posterior discuss\u00e3o e reflex\u00e3o em grupo. Os resultados indicam que os participantes perceberam como relevante a reflex\u00e3o realizada, pois manifestaram reconhecer como fundamental que o professor leve em considera\u00e7\u00e3o os erros dos alunos em suas atividades de sala de aula. Constatou-se, tamb\u00e9m uma fragilidade com rela\u00e7\u00e3o \u00e0 argumenta\u00e7\u00e3o dos participantes em Matem\u00e1tica, o que reitera, para as autoras deste estudo, a necessidade de o profissional manter-se em forma\u00e7\u00e3o continuada."],
        "abstract_seq": [],
        "pub_elocation": [],
        "pub_fpage": ["719"],
        "pub_fpage_seq": [],
        "pub_lpage": ["739"],
        "pub_subject": ["Artigo"],
        "pub_volume": ["34"],
        "pub_issue": ["67"]
    }],
    "journal_meta": [{
        "issn_epub": ["1980-4415"],
        "issn_ppub": ["0103-636X"],
        "journal_nlm_ta": [],
        "journal_publisher_id": ["bolema"],
        "journal_title": ["Bolema: Boletim de Educa\u00e7\u00e3o Matem\u00e1tica"],
        "publisher_name": ["UNESP - Universidade Estadual Paulista, Pr\u00f3-Reitoria de Pesquisa Programa de P\u00f3s-Gradua\u00e7\u00e3o em Educa\u00e7\u00e3o Matem\u00e1tica"]
    }],
    "contrib": [{
        "contrib_bio": [],
        "contrib_degrees": [],
        "contrib_email": [],
        "contrib_name": ["Mathias Carmen Vieira"],
        "contrib_given_names": ["Carmen Vieira"],
        "contrib_orcid": ["0000-0001-5667-159X"],
        "contrib_prefix": [],
        "contrib_role": [],
        "contrib_suffix": [],
        "contrib_surname": ["Mathias"],
        "contrib_type": ["author"],
        "xref_corresp": ["c1"],
        "xref_corresp_text": [""],
        "xref_aff": ["aff1"],
        "xref_aff_text": ["*"]
    }, {
        "contrib_bio": [],
        "contrib_degrees": [],
        "contrib_email": [],
        "contrib_name": ["Doering Luisa Rodr\u00edguez"],
        "contrib_given_names": ["Luisa Rodr\u00edguez"],
        "contrib_orcid": ["0000-0002-9678-7682"],
        "contrib_prefix": [],
        "contrib_role": [],
        "contrib_suffix": [],
        "contrib_surname": ["Doering"],
        "contrib_type": ["author"],
        "xref_corresp": ["c2"],
        "xref_corresp_text": [""],
        "xref_aff": ["aff2"],
        "xref_aff_text": ["**"]
    }, {
        "contrib_bio": [],
        "contrib_degrees": [],
        "contrib_email": [],
        "contrib_name": ["Ripoll Cydara Cavedon"],
        "contrib_given_names": ["Cydara Cavedon"],
        "contrib_orcid": ["0000-0002-7645-5322"],
        "contrib_prefix": [],
        "contrib_role": [],
        "contrib_suffix": [],
        "contrib_surname": ["Ripoll"],
        "contrib_type": ["author"],
        "xref_corresp": ["c3"],
        "xref_corresp_text": [""],
        "xref_aff": ["aff3"],
        "xref_aff_text": ["***"]
    }],
    "aff": [{
        "addr_city": ["Santa Maria"],
        "addr_country": ["Brasil"],
        "addr_country_code": ["BR"],
        "addr_postal_code": [],
        "addr_state": ["Rio Grande do Sul"],
        "aff_id": ["aff1"],
        "aff_text": ["* Universidade Federal de Santa Maria Santa Maria Rio Grande do Sul Brasil Doutora em Matem\u00e1tica pela Universidade Federal do Rio Grande do Sul (UFRGS). Professora Associada da Universidade Federal de Santa Maria (UFSM), Santa Maria, Rio Grande do Sul, Brasil."],
        "aff_email": [],
        "institution_original": ["Doutora em Matem\u00e1tica pela Universidade Federal do Rio Grande do Sul (UFRGS). Professora Associada da Universidade Federal de Santa Maria (UFSM), Santa Maria, Rio Grande do Sul, Brasil."],
        "institution_orgdiv1": [],
        "institution_orgdiv2": [],
        "institution_orgname": ["Universidade Federal de Santa Maria"],
        "institution_orgname_rewritten": [],
        "label": ["*"],
        "phone": []
    }, {
        "addr_city": ["Porto Alegre"],
        "addr_country": ["Brasil"],
        "addr_country_code": ["BR"],
        "addr_postal_code": [],
        "addr_state": ["Rio Grande do Sul"],
        "aff_id": ["aff2"],
        "aff_text": ["** Universidade Federal do Rio Grande do Sul Porto Alegre Rio Grande do Sul Brasil Doutora em Matem\u00e1tica por RUTGERS, New Jersey, EUA. Professora Associada da Universidade Federal do Rio Grande do Sul (UFRGS), Porto Alegre, Rio Grande do Sul, Brasil."],
        "aff_email": [],
        "institution_original": ["Doutora em Matem\u00e1tica por RUTGERS, New Jersey, EUA. Professora Associada da Universidade Federal do Rio Grande do Sul (UFRGS), Porto Alegre, Rio Grande do Sul, Brasil."],
        "institution_orgdiv1": [],
        "institution_orgdiv2": [],
        "institution_orgname": ["Universidade Federal do Rio Grande do Sul"],
        "institution_orgname_rewritten": [],
        "label": ["**"],
        "phone": []
    }, {
        "addr_city": ["Porto Alegre"],
        "addr_country": ["Brasil"],
        "addr_country_code": ["BR"],
        "addr_postal_code": [],
        "addr_state": ["Rio Grande do Sul"],
        "aff_id": ["aff3"],
        "aff_text": ["*** Universidade Federal do Rio Grande do Sul Programa de P\u00f3s-gradua\u00e7\u00e3o em Ensino de Matem\u00e1tica Porto Alegre Rio Grande do Sul Brasil Doutora em Matem\u00e1tica pelo Instituto de Matem\u00e1tica Pura e Aplicada (IMPA). Docente convidada do Programa de P\u00f3s-gradua\u00e7\u00e3o em Ensino de Matem\u00e1tica da Universidade Federal do Rio Grande do Sul (UFRGS), Porto Alegre, Rio Grande do Sul, Brasil."],
        "aff_email": [],
        "institution_original": ["Doutora em Matem\u00e1tica pelo Instituto de Matem\u00e1tica Pura e Aplicada (IMPA). Docente convidada do Programa de P\u00f3s-gradua\u00e7\u00e3o em Ensino de Matem\u00e1tica da Universidade Federal do Rio Grande do Sul (UFRGS), Porto Alegre, Rio Grande do Sul, Brasil."],
        "institution_orgdiv1": ["Programa de P\u00f3s-gradua\u00e7\u00e3o em Ensino de Matem\u00e1tica"],
        "institution_orgdiv2": [],
        "institution_orgname": ["Universidade Federal do Rio Grande do Sul"],
        "institution_orgname_rewritten": [],
        "label": ["***"],
        "phone": []
    }],
    "pub_date": [{
        "text": ["14 08 2020"],
        "pub_type": [],
        "pub_format": ["electronic"],
        "date_type": ["pub"],
        "day": ["14"],
        "month": ["08"],
        "year": ["2020"],
        "season": []
    }, {
        "text": ["08 2020"],
        "pub_type": [],
        "pub_format": ["electronic"],
        "date_type": ["collection"],
        "day": [],
        "month": ["08"],
        "year": ["2020"],
        "season": []
    }],
    "history_date": [{
        "date_type": ["received"],
        "day": ["17"],
        "month": ["07"],
        "year": ["2019"]
    }, {
        "date_type": ["accepted"],
        "day": ["03"],
        "month": ["02"],
        "year": ["2020"]
    }],
    "kwd_group": [{
        "lang": ["pt"],
        "title": ["Palavras-chave:"],
        "kwd": ["Conhecimento Matem\u00e1tico para o Ensino", "An\u00e1lise de Erros", "Reflex\u00e3o em Grupo", "Forma\u00e7\u00e3o Continuada"]
    }, {
        "lang": ["en"],
        "title": ["Keywords:"],
        "kwd": ["Mathematical Knowledge", "Error Analysis", "Group Reflection", "In-service Teachers-Education"]
    }],
    "trans_abstract": [{
        "lang": ["en"],
        "text": ["Abstract In this article, we offer considerations of a group reflection on the analysis of the errors committed in an activity proposed to teachers who are enrolled in a professional master's degree in mathematics. The discussion is related to a mathematical content that is taught in the basic school and to the manifestation of the subjects regarding their responses to a certain activity. In this research, of a qualitative character, the instruments of data collection were the subjects' textual production, the observations made by the authors and annotated in a field diary, as well as an online questionnaire. As theoretical contribution,we made use of methodologies that emerge from the Error Analysis theory, aiming to classify the errors committed for further discussion and reflection in the group. The results indicate that the participants perceived as relevant the carried-out reflection, because they expressed the recognition that it is fundamental for the teacher to take into account the students' mistakes in their classroom activities. The fragility of the argumentation in mathematics among these teachers was verified as well, and this reinforces the need for these professionals to embrace in-service teachers' education."],
        "title": ["Abstract"],
        "p": ["In this article, we offer considerations of a group reflection on the analysis of the errors committed in an activity proposed to teachers who are enrolled in a professional master's degree in mathematics. The discussion is related to a mathematical content that is taught in the basic school and to the manifestation of the subjects regarding their responses to a certain activity. In this research, of a qualitative character, the instruments of data collection were the subjects' textual production, the observations made by the authors and annotated in a field diary, as well as an online questionnaire. As theoretical contribution,we made use of methodologies that emerge from the Error Analysis theory, aiming to classify the errors committed for further discussion and reflection in the group. The results indicate that the participants perceived as relevant the carried-out reflection, because they expressed the recognition that it is fundamental for the teacher to take into account the students' mistakes in their classroom activities. The fragility of the argumentation in mathematics among these teachers was verified as well, and this reinforces the need for these professionals to embrace in-service teachers' education."],
        "seq": []
    }],
    "sub_article": [],
    "aff_contrib_full": [{
        "addr_city": ["Santa Maria"],
        "addr_country": ["Brasil"],
        "addr_country_code": ["BR"],
        "addr_postal_code": [],
        "addr_state": ["Rio Grande do Sul"],
        "aff_id": ["aff1"],
        "aff_text": ["* Universidade Federal de Santa Maria Santa Maria Rio Grande do Sul Brasil Doutora em Matem\u00e1tica pela Universidade Federal do Rio Grande do Sul (UFRGS). Professora Associada da Universidade Federal de Santa Maria (UFSM), Santa Maria, Rio Grande do Sul, Brasil."],
        "aff_email": [],
        "institution_original": ["Doutora em Matem\u00e1tica pela Universidade Federal do Rio Grande do Sul (UFRGS). Professora Associada da Universidade Federal de Santa Maria (UFSM), Santa Maria, Rio Grande do Sul, Brasil."],
        "institution_orgdiv1": [],
        "institution_orgdiv2": [],
        "institution_orgname": ["Universidade Federal de Santa Maria"],
        "institution_orgname_rewritten": [],
        "label": ["*"],
        "phone": [],
        "contrib_bio": [],
        "contrib_degrees": [],
        "contrib_email": [],
        "contrib_name": ["Mathias Carmen Vieira"],
        "contrib_given_names": ["Carmen Vieira"],
        "contrib_orcid": ["0000-0001-5667-159X"],
        "contrib_prefix": [],
        "contrib_role": [],
        "contrib_suffix": [],
        "contrib_surname": ["Mathias"],
        "contrib_type": ["author"],
        "xref_corresp": ["c1"],
        "xref_corresp_text": [""],
        "xref_aff": ["aff1"],
        "xref_aff_text": ["*"]
    }, {
        "addr_city": ["Porto Alegre"],
        "addr_country": ["Brasil"],
        "addr_country_code": ["BR"],
        "addr_postal_code": [],
        "addr_state": ["Rio Grande do Sul"],
        "aff_id": ["aff2"],
        "aff_text": ["** Universidade Federal do Rio Grande do Sul Porto Alegre Rio Grande do Sul Brasil Doutora em Matem\u00e1tica por RUTGERS, New Jersey, EUA. Professora Associada da Universidade Federal do Rio Grande do Sul (UFRGS), Porto Alegre, Rio Grande do Sul, Brasil."],
        "aff_email": [],
        "institution_original": ["Doutora em Matem\u00e1tica por RUTGERS, New Jersey, EUA. Professora Associada da Universidade Federal do Rio Grande do Sul (UFRGS), Porto Alegre, Rio Grande do Sul, Brasil."],
        "institution_orgdiv1": [],
        "institution_orgdiv2": [],
        "institution_orgname": ["Universidade Federal do Rio Grande do Sul"],
        "institution_orgname_rewritten": [],
        "label": ["**"],
        "phone": [],
        "contrib_bio": [],
        "contrib_degrees": [],
        "contrib_email": [],
        "contrib_name": ["Doering Luisa Rodr\u00edguez"],
        "contrib_given_names": ["Luisa Rodr\u00edguez"],
        "contrib_orcid": ["0000-0002-9678-7682"],
        "contrib_prefix": [],
        "contrib_role": [],
        "contrib_suffix": [],
        "contrib_surname": ["Doering"],
        "contrib_type": ["author"],
        "xref_corresp": ["c2"],
        "xref_corresp_text": [""],
        "xref_aff": ["aff2"],
        "xref_aff_text": ["**"]
    }, {
        "addr_city": ["Porto Alegre"],
        "addr_country": ["Brasil"],
        "addr_country_code": ["BR"],
        "addr_postal_code": [],
        "addr_state": ["Rio Grande do Sul"],
        "aff_id": ["aff3"],
        "aff_text": ["*** Universidade Federal do Rio Grande do Sul Programa de P\u00f3s-gradua\u00e7\u00e3o em Ensino de Matem\u00e1tica Porto Alegre Rio Grande do Sul Brasil Doutora em Matem\u00e1tica pelo Instituto de Matem\u00e1tica Pura e Aplicada (IMPA). Docente convidada do Programa de P\u00f3s-gradua\u00e7\u00e3o em Ensino de Matem\u00e1tica da Universidade Federal do Rio Grande do Sul (UFRGS), Porto Alegre, Rio Grande do Sul, Brasil."],
        "aff_email": [],
        "institution_original": ["Doutora em Matem\u00e1tica pelo Instituto de Matem\u00e1tica Pura e Aplicada (IMPA). Docente convidada do Programa de P\u00f3s-gradua\u00e7\u00e3o em Ensino de Matem\u00e1tica da Universidade Federal do Rio Grande do Sul (UFRGS), Porto Alegre, Rio Grande do Sul, Brasil."],
        "institution_orgdiv1": ["Programa de P\u00f3s-gradua\u00e7\u00e3o em Ensino de Matem\u00e1tica"],
        "institution_orgdiv2": [],
        "institution_orgname": ["Universidade Federal do Rio Grande do Sul"],
        "institution_orgname_rewritten": [],
        "label": ["***"],
        "phone": [],
        "contrib_bio": [],
        "contrib_degrees": [],
        "contrib_email": [],
        "contrib_name": ["Ripoll Cydara Cavedon"],
        "contrib_given_names": ["Cydara Cavedon"],
        "contrib_orcid": ["0000-0002-7645-5322"],
        "contrib_prefix": [],
        "contrib_role": [],
        "contrib_suffix": [],
        "contrib_surname": ["Ripoll"],
        "contrib_type": ["author"],
        "xref_corresp": ["c3"],
        "xref_corresp_text": [""],
        "xref_aff": ["aff3"],
        "xref_aff_text": ["***"]
    }]
}
```

### Recurso não encontrado

`Status: 404 Not Found`