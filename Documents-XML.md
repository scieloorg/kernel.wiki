## Obtém XML do documento

Os metadados retornados estarão codificados em XML (utf-8).

`GET /documents/{doc}`

### Parâmetros

| Nome   | Tipo   | Contexto | Descrição                                                 |
|--------|--------|----------|-----------------------------------------------------------|
| accept | string | header   | É opcional. O único valor suportado é `text/xml`. | 

### Exemplos

Shell

```bash
curl \
  -H "Accept: text/xml" \
  https://kernel.scielo.br/documents/JHVKpRBtgd47h5F6YDz6mSm
```

### Resposta

`Status: 200 OK`

```xml

<!DOCTYPE article PUBLIC "-//NLM//DTD JATS (Z39.96) Journal Publishing DTD v1.1 20151215//EN" "https://jats.nlm.nih.gov/publishing/1.1/JATS-journalpublishing1.dtd">
<article xmlns:mml="http://www.w3.org/1998/Math/MathML" xmlns:xlink="http://www.w3.org/1999/xlink" article-type="research-article" dtd-version="1.1" specific-use="sps-1.9" xml:lang="pt">
  <front>
    <journal-meta>
      <journal-id journal-id-type="publisher-id">bolema</journal-id>
      <journal-title-group>
        <journal-title>Bolema: Boletim de Educação Matemática</journal-title>
        <abbrev-journal-title abbrev-type="publisher">Bolema</abbrev-journal-title>
      </journal-title-group>
      <issn pub-type="ppub">0103-636X</issn>
      <issn pub-type="epub">1980-4415</issn>
      <publisher>
        <publisher-name>UNESP - Universidade Estadual Paulista, Pró-Reitoria de Pesquisa Programa de Pós-Graduação em Educação Matemática</publisher-name>
      </publisher>
    </journal-meta>
    <article-meta>
      <article-id specific-use="scielo-v3" pub-id-type="publisher-id">JHVKpRBtgd47h5F6YDz6mSm</article-id>
      <article-id specific-use="scielo-v2" pub-id-type="publisher-id">S0103-636X2020000200719</article-id>
      <article-id pub-id-type="publisher-id">1980-4415v34n67a18</article-id>
      <article-id pub-id-type="doi">10.1590/1980-4415v34n67a18</article-id>
      <article-categories>
        <subj-group subj-group-type="heading">
          <subject>Artigo</subject>
        </subj-group>
      </article-categories>
      <title-group>
        <article-title>Uma Reflexão de Professores sobre Demonstrações Relativas à Irracionalidade de <inline-formula><mml:math display="inline" id="m1"><mml:mrow><mml:msqrt><mml:mn>2</mml:mn></mml:msqrt></mml:mrow></mml:math></inline-formula> </article-title>
        <trans-title-group xml:lang="en">
          <trans-title>Teachers' Considerations on the Irrationality Proof of <inline-formula><mml:math display="inline" id="m2"><mml:mrow><mml:msqrt><mml:mn>2</mml:mn></mml:msqrt></mml:mrow></mml:math></inline-formula> </trans-title>
        </trans-title-group>
      </title-group>
      <contrib-group>
        <contrib contrib-type="author">
          <contrib-id contrib-id-type="orcid">0000-0001-5667-159X</contrib-id>
          <name>
            <surname>Mathias</surname>
            <given-names>Carmen Vieira</given-names>
          </name>
          <xref ref-type="aff" rid="aff1">*</xref>
          <xref ref-type="corresp" rid="c1"/>
        </contrib>
        <contrib contrib-type="author">
          <contrib-id contrib-id-type="orcid">0000-0002-9678-7682</contrib-id>
          <name>
            <surname>Doering</surname>
            <given-names>Luisa Rodríguez</given-names>
          </name>
          <xref ref-type="aff" rid="aff2">**</xref>
          <xref ref-type="corresp" rid="c2"/>
        </contrib>
        <contrib contrib-type="author">
          <contrib-id contrib-id-type="orcid">0000-0002-7645-5322</contrib-id>
          <name>
            <surname>Ripoll</surname>
            <given-names>Cydara Cavedon</given-names>
          </name>
          <xref ref-type="aff" rid="aff3">***</xref>
          <xref ref-type="corresp" rid="c3"/>
        </contrib>
        <aff id="aff1">
          <label>*</label>
          <institution content-type="orgname">Universidade Federal de Santa Maria</institution>
          <addr-line>
            <named-content content-type="city">Santa Maria</named-content>
            <named-content content-type="state">Rio Grande do Sul</named-content>
          </addr-line>
          <country country="BR">Brasil</country>
          <institution content-type="original">Doutora em Matemática pela Universidade Federal do Rio Grande do Sul (UFRGS). Professora Associada da Universidade Federal de Santa Maria (UFSM), Santa Maria, Rio Grande do Sul, Brasil.</institution>
        </aff>
        <aff id="aff2">
          <label>**</label>
          <institution content-type="orgname">Universidade Federal do Rio Grande do Sul</institution>
          <addr-line>
            <named-content content-type="city">Porto Alegre</named-content>
            <named-content content-type="state">Rio Grande do Sul</named-content>
          </addr-line>
          <country country="BR">Brasil</country>
          <institution content-type="original">Doutora em Matemática por RUTGERS, New Jersey, EUA. Professora Associada da Universidade Federal do Rio Grande do Sul (UFRGS), Porto Alegre, Rio Grande do Sul, Brasil.</institution>
        </aff>
        <aff id="aff3">
          <label>***</label>
          <institution content-type="orgname">Universidade Federal do Rio Grande do Sul</institution>
          <institution content-type="orgdiv1">Programa de Pós-graduação em Ensino de Matemática</institution>
          <addr-line>
            <named-content content-type="city">Porto Alegre</named-content>
            <named-content content-type="state">Rio Grande do Sul</named-content>
          </addr-line>
          <country country="BR">Brasil</country>
          <institution content-type="original">Doutora em Matemática pelo Instituto de Matemática Pura e Aplicada (IMPA). Docente convidada do Programa de Pós-graduação em Ensino de Matemática da Universidade Federal do Rio Grande do Sul (UFRGS), Porto Alegre, Rio Grande do Sul, Brasil.</institution>
        </aff>
      </contrib-group>
      <author-notes>
        <corresp id="c1">Endereço para correspondência: Av. Roraima n° 1000 – Prédio 13 – Departamento de Matemática, Cidade Universitária – Camobi, Santa Maria, Rio Grande do Sul, Brasil, CEP: <postal-code>97105-900</postal-code>. E-mail: <email>carmen@ufsm.br</email>.</corresp>
        <corresp id="c2">Endereço para correspondência: Av. Bento Gonçalves, 9500 – Prédio 43-111 – Departamento de Matemática Pura e Aplicada, Bairro Agronomia, Porto Alegre, Rio Grande do Sul, Brasil, CEP: <postal-code>91509-900</postal-code>. E-mail: <email>ldoering@mat.ufrgs.br</email>.</corresp>
        <corresp id="c3">Endereço para correspondência: Av. Bento Gonçalves, 9500 – Prédio 43-111 – Departamento de Matemática Pura e Aplicada, Bairro Agronomia, Porto Alegre, Rio Grande do Sul, Brasil, CEP: <postal-code>91509-900</postal-code>. E-mail: <email>cydara@mat.ufrgs.br</email>.</corresp>
      </author-notes>
      <pub-date date-type="pub" publication-format="electronic">
        <day>14</day>
        <month>08</month>
        <year>2020</year>
      </pub-date>
      <pub-date date-type="collection" publication-format="electronic">
        <month>08</month>
        <year>2020</year>
      </pub-date>
      <volume>34</volume>
      <issue>67</issue>
      <fpage>719</fpage>
      <lpage>739</lpage>
      <history>
        <date date-type="received">
          <day>17</day>
          <month>07</month>
          <year>2019</year>
        </date>
        <date date-type="accepted">
          <day>03</day>
          <month>02</month>
          <year>2020</year>
        </date>
      </history>
      <permissions>
        <license license-type="open-access" xlink:href="https://creativecommons.org/licenses/by/4.0/" xml:lang="en">
          <license-p>This is an Open Access article distributed under the terms of the Creative Commons Attribution License, which permits unrestricted use, distribution, and reproduction in any medium, provided the original work is properly cited.</license-p>
        </license>
      </permissions>
      <abstract>
        <title>Resumo</title>
        <p>Neste artigo, são apresentadas ponderações a respeito de uma reflexão em grupo sobre a análise dos erros cometidos em uma atividade proposta a professores que são alunos de um mestrado profissional em Matemática. A discussão realizada diz respeito a um conteúdo matemático que é ensinado na Educação Básica, bem como à reflexão dos sujeitos quanto às respostas apresentadas a uma atividade desenvolvida relacionada a esse conteúdo. De caráter qualitativo, este trabalho teve como instrumentos de coleta de dados a produção textual dos sujeitos, as observações realizadas pelas autoras e anotadas em um diário de campo, além de um questionário (online). Como aportes teóricos, utilizaram-se metodologias decorrentes da Análise de Erros, visando classificar os erros cometidos, para posterior discussão e reflexão em grupo. Os resultados indicam que os participantes perceberam como relevante a reflexão realizada, pois manifestaram reconhecer como fundamental que o professor leve em consideração os erros dos alunos em suas atividades de sala de aula. Constatou-se, também uma fragilidade com relação à argumentação dos participantes em Matemática, o que reitera, para as autoras deste estudo, a necessidade de o profissional manter-se em formação continuada.</p>
      </abstract>
      <trans-abstract xml:lang="en">
        <title>Abstract</title>
        <p>In this article, we offer considerations of a group reflection on the analysis of the errors committed in an activity proposed to teachers who are enrolled in a professional master's degree in mathematics. The discussion is related to a mathematical content that is taught in the basic school and to the manifestation of the subjects regarding their responses to a certain activity. In this research, of a qualitative character, the instruments of data collection were the subjects' textual production, the observations made by the authors and annotated in a field diary, as well as an online questionnaire. As theoretical contribution,we made use of methodologies that emerge from the Error Analysis theory, aiming to classify the errors committed for further discussion and reflection in the group. The results indicate that the participants perceived as relevant the carried-out reflection, because they expressed the recognition that it is fundamental for the teacher to take into account the students' mistakes in their classroom activities. The fragility of the argumentation in mathematics among these teachers was verified as well, and this reinforces the need for these professionals to embrace in-service teachers' education.</p>
      </trans-abstract>
      <kwd-group xml:lang="pt">
        <title>Palavras-chave:</title>
        <kwd>Conhecimento Matemático para o Ensino</kwd>
        <kwd>Análise de Erros</kwd>
        <kwd>Reflexão em Grupo</kwd>
        <kwd>Formação Continuada</kwd>
      </kwd-group>
      <kwd-group xml:lang="en">
        <title>Keywords:</title>
        <kwd>Mathematical Knowledge</kwd>
        <kwd>Error Analysis</kwd>
        <kwd>Group Reflection</kwd>
        <kwd>In-service Teachers-Education</kwd>
      </kwd-group>
      <counts>
        <fig-count count="10"/>
        <table-count count="1"/>
        <equation-count count="0"/>
        <ref-count count="23"/>
        <page-count count="21"/>
      </counts>
    </article-meta>
  </front>
  <body>
    <sec sec-type="intro">
      <title>1 Introdução</title>
      <p>As pesquisas de <xref ref-type="bibr" rid="B4">Carraro e Andrade (2011)</xref>; <xref ref-type="bibr" rid="B13">Pivetta e Isaia (2014)</xref>; <xref ref-type="bibr" rid="B19">Simão et al. (2009)</xref> focam na prática reflexiva coletiva em um espaço onde os professores compartilham suas experiências de sala de aula, de modo a motivá-los no sentido de reconstruir, desconstruir e [re]significar o seu papel enquanto educadores, transformando a prática pedagógica em aprendizagem docente reflexiva. Porém, <xref ref-type="bibr" rid="B21">Stylianides (2007)</xref> aponta que são poucas as pesquisas que tratam do conhecimento adquirido pelo professor ao refletir sobre algum conteúdo matemático.</p>
      <p>Motivadas por esse trabalho,uma questão de investigação é aqui colocada: Quão necessário é o professor manter-se em formação continuada? A partir desse questionamento, o presente estudo tem como objetivo ponderar sobre uma reflexão realizada em grupo, por meio da análise dos erros cometidos em uma atividade proposta aos professores integrantes desse grupo, a respeito de um conteúdo matemático que é ensinado na Educação Básica.</p>
      <p>No presente artigo, são relatados os resultados de cada etapa da atividade realizada, que objetivou investigar as seguintes questões: <italic>i) Como os sujeitos interagiram ao trabalhar em grupo e expor seus questionamentos sobre o conhecimento matemático relativo a um tema de sala de aula? ii) As reflexões realizadas pelo grupo contribuíram para a formação docente dos sujeitos?</italic></p>
      <p>Em um dos encontros com os sujeitos da pesquisa que antecedeu a atividade aqui relatada, discutiu-se o pensamento matemático na Educação Básica e foram explicitadas as ideias de Hanna<xref ref-type="fn" rid="fn1"><sup>1</sup></xref> <xref ref-type="bibr" rid="B10">(1995)</xref> sobre o tipo de demonstração que se espera ser levada para a sala de aula. Tais ideias revelaram-se uma novidade para os sujeitos. A seguir, foi proposta a eles a seguinte tarefa:</p>
      <disp-quote>
        <p>
          <italic>“A título de exercitar-se o pensamento matemático, solicita-se a demonstração da afirmação: Não existe um número racional cujo quadrado é igual a 2”.</italic>
        </p>
      </disp-quote>
      <p>O objetivo dessa tarefa, em um primeiro momento, era de exercitar com os participantes da pesquisa o pensamento matemático na produção de uma demonstração, e, em um segundo momento, oportunizar uma reflexão coletiva sobre as resoluções apresentadas na primeira etapa, bem como escolher, dentre as diferentes demonstrações por eles produzidas, a(s) mais adequada(s) para determinado ano escolar, na perspectiva de Hanna.</p>
      <p>Devido à surpresa das ministrantes quanto à variação do nível de precisão da linguagem utilizada e quanto aos erros cometidos, seguiu-se as orientações fornecidas por <xref ref-type="bibr" rid="B8">Cury (2013)</xref> e <xref ref-type="bibr" rid="B22">Torre (2007)</xref> na resolução da tarefa proposta (detalhada na seção 4), optando-se pela análise e categorização dos erros. Assim, para a segunda etapa da atividade, foi utilizada a Análise de Erros como metodologia de ensino, ponderando-se com os sujeitos as estratégias de resoluções utilizadas por eles, mais especificamente no que diz respeito aos erros e às dificuldades encontradas durante a resolução do problema proposto.</p>
      <p>No que segue, apresentam-se, inicialmente, os aportes teóricos desta pesquisa, seguidos de sua metodologia e da descrição e análise da atividade proposta. Também se exibe uma avaliação dos sujeitos participantes com relação à atividade proposta.</p>
    </sec>
    <sec>
      <title>2 Aportes teóricos</title>
      <p>Levando em conta que neste trabalho utilizou-se a Análise de Erros como uma metodologia de ensino com alunos de um curso de formação continuada, proporcionando uma reflexão em grupo, de forma coletiva, a fim de analisar/ponderar sobre os erros cometidos por eles próprios, são apresentados alguns apontamentos sobre a análise de erros e a reflexão em grupo.</p>
      <sec>
        <title>2.1 Sobre a Análise de Erros como metodologia de ensino</title>
        <p>Ao procurar o significado da palavra <italic>erro</italic> na literatura existente, é possível encontrar, em pesquisas como <xref ref-type="bibr" rid="B22">Torre (2007)</xref>, esse termo sendo interpretado como uma variável concomitante ao processo educativo, uma vez que, segundo o autor, “não há aprendizagem isenta de erros”.</p>
        <p>Em <xref ref-type="bibr" rid="B7">Cury (2010</xref>, p.2), na resolução de uma questão, entende-se como erro</p>
        <disp-quote>
          <p>(…) o que não corresponde à produção esperada de um aluno (ou professor) que já deve ter tido contato com os conteúdos apresentados na referida questão ou com estratégias de resolução de problemas em Matemática.</p>
        </disp-quote>
        <p>Percebe-se, com isso, que o erro no ambiente escolar é, geralmente, conectado aos equívocos realizados pelo aluno. A crítica por não ter acertado incide sobre o aluno sempre que este não consegue chegar ao resultado conforme as expectativas do professor. Já em cursos de formação continuada de professores, nos quais os educadores encontram-se na qualidade de alunos, os erros cometidos por eles muitas vezes não são aceitos e são encarados de forma negativa. Porém, em <xref ref-type="bibr" rid="B22">Torre (2007)</xref>, o erro é considerado como estímulo criativo, ou seja, como fonte de novas indagações, e já foi utilizado como fonte de inspiração em outras áreas, por exemplo, arte e literatura. Não se trata de transformar algo negativo em positivo, mas de valer-se do equívoco como instrumento produtivo ou de progresso.</p>
        <p>Segundo <xref ref-type="bibr" rid="B8">Cury (2013)</xref>, na Matemática, possíveis erros ou pontos questionáveis cometidos no processo de construção de um certo conhecimento, em geral, não são divulgados e explorados nem pelos professores, nem pela literatura. Assim, acredita-se que, ao trabalhar com as noções de obstáculo e erro durante a formação de professores de Matemática, tais sujeitos poderão perceber que o erro faz parte do processo e, a partir da reflexão sobre ele, serão capazes de sugerir estratégias na direção de melhor explorá-lo. Nesse sentido, em <xref ref-type="bibr" rid="B8">Cury (2013</xref>, p.98) é apresentada a Análise de Erros como uma metodologia de ensino que proporciona</p>
        <disp-quote>
          <p>aos futuros docentes de matemática a oportunidade de olharem seus próprios erros para, com base em uma discussão sobre eles, retomarem os conteúdos nos quais apresentam dificuldades que, se não superadas, somente servirão para alimentar novas ocorrências de erros por parte de seus futuros alunos.</p>
        </disp-quote>
        <p>Em <xref ref-type="bibr" rid="B8">Cury (2013)</xref>, é relatada uma experiência sobre a Análise de Erros com tópicos relativos a Pré-Cálculo no nível superior,e é exposta, de forma minuciosa, a metodologia que pode ser empregada em uma pesquisa de Análise de Erros. A metodologia por ela proposta é derivada da análise de conteúdo exibida em <xref ref-type="bibr" rid="B2">Bardin (1979)</xref>, que é apresentada em três etapas: pré-análise, exploração do material e tratamento dos resultados. Na primeira fase, as respostas dos alunos são organizadas e formam os dados sobre os quais os pesquisadores realizam a análise. A seguir, as respostas são corrigidas, para uma primeira separação dos tipos de solução. A fase de exploração do material envolve o chamado processo de unitarização, o qual “consiste em reler o material para definir as unidades de análise (aqui chamadas de <italic>classes</italic>), que podem ser palavras, termos ou mesmo documentos em sua forma integral” (<xref ref-type="bibr" rid="B8">CURY, 2013</xref>, p. 66). Nessa etapa, também é feita uma classificação das respostas, quando o material é lido, mais uma vez, para a criação de categorias.</p>
        <p>Já na fase de tratamento dos resultados, as categorias de respostas são descritas, em geral, com o apoio de exemplos retirados dos dados, podendo ser apresentadas por meio de quadros ou tabelas de distribuição de frequência.</p>
        <p>Para o desenvolvimento de estratégias metodológicas/didáticas, <xref ref-type="bibr" rid="B8">Cury (2013)</xref> apresenta vários exemplos que podem ser trabalhados com professores de Matemática em cursos de formação inicial ou continuada. Nesse sentido, a autora destaca que a ideia é que o erro se constitua como um conhecimento, que é um saber que o aluno possui e que foi construído de alguma forma; assim, “é necessário elaborar intervenções didáticas que desestabilizem as certezas, levando o estudante a um questionamento das suas respostas” (<xref ref-type="bibr" rid="B8">CURY, 2013</xref>, p.82).</p>
        <p>A pesquisadora também ressalta que a estratégia a ser seguida não consiste em afirmar para o estudante que o modo como ele está fazendo é errado e que o correto é de outra forma. De fato, acredita-se que refletir sobre o erro e discuti-lo de forma conjunta pode ser uma estratégia eficaz, corroborando a visão de <xref ref-type="bibr" rid="B22">Torre (2007</xref>, p. 90):</p>
        <disp-quote>
          <p>O erro informa ao aluno que algo falhou na realização da tarefa ou na resolução de problema e, por isso mesmo, o aluno deve mudar de enfoque ou estratégia no modo de abordá-la. Leva-o a perguntar: “No que errei? Onde falhei? Como começar de novo?”. O erro induz a reflexão sobre o procedimento seguido. (…). Nesse sentido, o aluno passa da postura receptiva própria de um modelo expositivo para um papel ativo (…).</p>
        </disp-quote>
        <p>Sobre a análise de erros como metodologia de ensino, <xref ref-type="bibr" rid="B5">Cavassoto e Vialli (2011</xref>, p.18) afirmam que</p>
        <disp-quote>
          <p>Do ponto de vista da didática de ensino da Matemática podemos aproveitar positivamente os erros cometidos pelos estudantes. Sentar com os alunos e discutir os caminhos que eles seguiram para solucionar uma determinada questão pode promover o diálogo entre educador e educando.</p>
        </disp-quote>
        <p>Quanto a dialogar/refletir sobre o erro, Kent (1978) apud <xref ref-type="bibr" rid="B8">Cury (2013)</xref> usou a tática de discutir com os estudantes as razões pelas quais estes foram cometidos, utilizando-os como um método de ensino e aprendizagem. Em <xref ref-type="bibr" rid="B6">Cury (1988)</xref> e <xref ref-type="bibr" rid="B3">Borasi (1987)</xref>, têm-se pesquisas que focam em erros cometidos em demonstrações; já em Stylianies (2007, p. 290), é mencionado que existem poucos estudos desse tipo:</p>
        <disp-quote>
          <p>Poucas pesquisas, se é que existem, têm focado em como conceituar o significado da demonstração de uma forma que seja apropriada até para a matemática do ensino fundamental, ou em como uma tal conceituação poderia apoiar o estudo do papel dos professores no fomento da cultura da demonstração entre seus alunos. Em outras palavras, há uma escassez de pesquisas acerca das questões conceituais e instrucionais da demonstração e de suas conexões com a matemática na escola desde as séries elementares (Tradução das autoras).</p>
        </disp-quote>
        <p>No que segue, aborda-se a reflexão em grupo de professores e faz-se referência a obras que a apresentam como uma estratégia que pode ser utilizada em cursos de formação continuada.</p>
      </sec>
      <sec>
        <title>2.2 Sobre o processo de reflexão em grupo</title>
        <p>De acordo com <xref ref-type="bibr" rid="B1">Almeida (2006)</xref>, o termo “reflexão” tem sido empregado frequentemente nas pesquisas sobre formação de professores. Também é possível encontrar esse termo em pesquisas realizadas em outras áreas do conhecimento, como em <xref ref-type="bibr" rid="B18">Silva, Araújo e Carrazoni (2016)</xref>. <xref ref-type="bibr" rid="B13">Segundo Piveta e Isaia (2014</xref>, p. 114), o conceito de professor reflexivo</p>
        <disp-quote>
          <p>(…) foi sistematicamente referenciado por John Dewey, na década de 30. Conforme Dewey, o pensamento reflexivo envolve necessariamente um estado de imprecisão, hesitação, perplexidade e até mesmo dificuldade, o que origina o ato de pensar. A necessidade de solucionar algo consiste no fator orientador do pensamento reflexivo, da mesma maneira que “a natureza do problema a resolver determina o objetivo do pensamento e este objetivo orienta o processo do ato de pensar”.</p>
        </disp-quote>
        <p>John Dewey também é citado por <xref ref-type="bibr" rid="B18">Silva, Araújo e Carrazoni (2016)</xref> por explicitar que um fator que merece atenção é o caráter individual do processo reflexivo. Porém, o artigo em questão expõe que o processo reflexivo pode ser catalisado pela participação em grupo.</p>
        <p>Nessa mesma perspectiva, <xref ref-type="bibr" rid="B15">Raelin (2001)</xref> enfatiza que a relevância da reflexão em grupo decorre da possibilidade de dar e receber <italic>feedback</italic>, fazendo com que os indivíduos percebam as situações e os argumentos de forma diferente e aceitem que seus pares possam exercer efeito sobre eles.</p>
        <p>No entanto, conforme <xref ref-type="bibr" rid="B22">Torre (2007</xref>, p. 91), “na formação de professores, seguem-se modelos pouco reflexivos e algumas vezes excessivamente teóricos e apoiados em receitas casuísticas”. Além disso, ao pesquisar sobre o processo de reflexão em cursos de formação de matemática, são encontrados trabalhos que tratam da reflexão sobre a prática (<xref ref-type="bibr" rid="B17">ROSA; KATO, 2014</xref>; <xref ref-type="bibr" rid="B23">ZAKARIA; MAAT, 2010</xref>; <xref ref-type="bibr" rid="B14">POSTHUMA, 2012</xref>), nos quais é enfocada, essencialmente,a compreensão da reflexão sobre práticas de ensino.Em outras palavras, essas pesquisas incluem aspectos como plano de ensino, definição de metas, pontos fracos e fortes de sua prática docente e, principlamente, como lidar com os problemas dos alunos em sala aula.</p>
      </sec>
    </sec>
    <sec sec-type="methods">
      <title>3 Metodologia</title>
      <p>Nesta pesquisa, classificada como um estudo de caso quanto aos procedimentos técnicos, foi empregada a abordagem qualitativa, e, como guia para organizar e desenvolver os procedimentos metodológicos de ensino, foram utilizados os aportes teóricos da Análise de Erros.</p>
      <p>Como fontes de informação da pesquisa, foram escolhidos os 12 professores que ingressaram no Mestrado Profissional em Matemática em Rede Nacional (PROFMAT) de uma instituição federal, no ano de 2016.Tais professores são licenciados em Matemática por diferentes Instituições de Ensino e atuam em diferentes regiões do estado em que se encontra essa universidade. Nesta pesquisa, passam a ser chamados de sujeitos e a ser identificados pelas primeiras 12 letras maiúsculas do alfabeto (A, B, C, …, K, L).</p>
      <p>A escolha por esses sujeitos deve-se ao fato de estarem cursando a disciplina Tópicos de Matemática, ministrada pelas autoras deste estudo. Para a pesquisa e análise, foram obtidos “dados verbais” e “dados textuais” desses sujeitos.</p>
      <p>Cabe ressaltar que uma das características do PROFMAT é buscar contemplar as necessidades do trabalho cotidiano dos professores no espaço da escola,especialmente no que diz respeito a uma formação profissional sólida em Matemática. Assim, o tipo de ensino/aprendizagem concebido pelo programa diz respeito, na sua maior parte, ao conhecimento de Matemática do professor. Destacam-se, aqui, as disciplinas denominadas básicas, a saber: Números e Funções Reais, Geometria, Aritmética e Matemática Discreta. Nessas disciplinas, poucos são os momentos efetivamente dedicados à Educação Básica. Porém, são oferecidas, também, disciplinas denominadas eletivas, cujo caráter pode contemplar, além do conhecimento matemático do conteúdo, o conhecimento matemático para o ensino.</p>
      <p>O conhecimento matemático para o ensino, conforme <xref ref-type="bibr" rid="B20">Shulman (1986)</xref> é aquele “que vai além do conhecimento da disciplina em si para a dimensão do conhecimento da disciplina para ensinar”. Esse tipo de conhecimento foi contemplado na disciplina em questão, pois permitiu momentos de reflexão que conectaram a construção dos conhecimentos matemáticos à sala de aula. Assim, procurou-se observar como os sujeitos de pesquisa conduziriam as discussões propostas dentro de um espírito reflexivo e que priorizasse o conhecimento matemático para o ensino, sem deixar de enfatizar a necessidade do conhecimento matemático do professor.</p>
      <p>Os espaços de interação social utilizados nesta pesquisa foram a sala de aula e o ambiente virtual de aprendizagem (AVA). Para o recorte aqui relatado, utilizaram-se dois encontros presenciais, de quatro horas cada. Como instrumentos de pesquisa, utilizou-se a produção textual, advinda da tarefa solicitada e postada no AVA, as observações realizadas pelas autoras e anotadas em um diário de campo e um questionário (online) de encerramento/avaliação da atividade.</p>
      <p>Após uma aula, na qual discutiu-se o que seria considerado como parte integrante do pensamento matemático na Educação Básica<xref ref-type="fn" rid="fn2"><sup>2</sup></xref>, visto que esse não é universalmente definido, foi proposta aos sujeitos como tarefa individual,aquela já mencionada na introdução. Foi-lhes dado um prazo de cinco dias para a postagem das resoluções no AVA, para que as ministrantes pudessem, em tempo hábil,analisá-las e, a partir delas, planejar o próximo encontro com o grupo,dando continuidade à atividade.</p>
      <p>A escolha da afirmação a ser demonstrada deve-se a três pontos: a) ao fato de que todos os sujeitos já haviam cursado a disciplina obrigatória Números e Funções, cuja bibliografia básica, <xref ref-type="bibr" rid="B11">Lima (2013</xref>, p. 55-56), apresenta uma demonstração de tal afirmação; b) ao fato de ser esta uma demonstração usual na maioria dos cursos de licenciatura; c) ao fato de ser <inline-formula><mml:math display="inline" id="m3"><mml:mrow><mml:msqrt><mml:mn>2</mml:mn></mml:msqrt></mml:mrow></mml:math></inline-formula>, em geral,o primeiro exemplo de número irracional dado na Educação Básica,de modo que o professor deve estar, na concepção das autoras, preparado para o eventual questionamento dos alunos “por que esse número é irracional?”, podendo adaptar alguma dessas demonstrações ao nível do aluno.</p>
      <p>Os sujeitos foram orientados a escrever por si mesmos a resolução, sem qualquer pesquisa em livros de graduação ou em livros didáticos, pois seria importante para o próximo encontro que tivessem surgido diferentes resoluções dessa tarefa (maiores detalhes sobre o objetivo da atividade e a continuidade dada a ela são relatados na seção 4). A expectativa das ministrantes era que efetivamente surgissem diferentes demonstrações,por exemplo, como as encontradas em <xref ref-type="bibr" rid="B11">Lima (2013)</xref> ou <xref ref-type="bibr" rid="B16">Ripoll, Ripoll e Silveira (2011)</xref>. O planejamento original incluía uma discussão conjunta sobre a correção e o nível de detalhamento das argumentações utilizadas na resolução do problema, postadas no AVA, o que possibilitaria a promoção da compreensão, como sugere <xref ref-type="bibr" rid="B10">Hanna (1995)</xref>, em estudantes de um específico nível de ensino.</p>
      <p>Sendo assim, a atividade consistiu de quatro etapas:</p>
      <list list-type="order">
        <list-item>
          <p>a resolução da tarefa postada no AVA por parte de todos os sujeitos;</p>
        </list-item>
        <list-item>
          <p>a análise dos erros das resoluções postadas, realizada pelas ministrantes antes do segundo encontro presencial com os sujeitos;</p>
        </list-item>
        <list-item>
          <p>a reflexão com o grupo, no segundo encontro, sobre as resoluções apresentadas e os erros cometidos;</p>
        </list-item>
        <list-item>
          <p>a ponderação, pelas ministrantes, das respostas ao questionário de avaliação respondido pelos sujeitos sobre a atividade,postados no AVA após o segundo encontro presencial.</p>
        </list-item>
      </list>
    </sec>
    <sec>
      <title>4 Descrição de cada etapa da atividade</title>
      <sec>
        <title>4.1 Etapas 1 e 2: sobre as resoluções postadas no AVA e a análise dessas resoluções</title>
        <p>A partir da postagem das resoluções no AVA, as ministrantes puderam constatar, em uma primeira análise, que os sujeitos realmente fizeram um trabalho individual e sem consulta. Cabe salientar, também, que essa primeira análise surpreendeu as ministrantes, pois estas esperavam, como mencionado anteriormente, que a demonstração requerida fosse natural para os sujeitos. Assim, uma atividade que tinha, inicialmente, o objetivo de discutir quais das demonstrações que surgiram ajudariam a promover a compreensão e qual delas seria mais adequada a um 8° ano do Ensino Fundamental ou a um 1° ano do Ensino Médio,precisou ser reformulada, incluindo, no encontro presencial seguinte, um momento de reflexão sobre a correção dos argumentos utilizados.</p>
        <p>A partir disso, a Análise de Erros foi adotada como metodologia de ensino. Para esse momento, foi previamente realizada, pelas ministrantes, uma análise dos erros cometidos pelos sujeitos, classificando-os de acordo com a complexidade dos argumentos utilizados na resolução do exercício, em ordem crescente. Após analisar todas as resoluções, os erros encontrados foram categorizados pelas ministrantes, obtendo-se cinco classes, descritas e exemplificadas na sequência.</p>
        <sec>
          <title>Classe I: Reflexão do sujeito sobre seu conhecimento matemático.</title>
          <p>Nessa classe, foram incluídos os erros provenientes da falta de reflexão do sujeito sobre o seu conhecimento matemático associado à resolução do exercício proposto. Esse tipo de comportamento é uma característica de alunos que se preocupam apenas em resolver exercícios, sem refletir sobre eles.</p>
          <p>Nos 12 trabalhos apresentados, pôde-se observar:</p>
          <p>i) Uma falta de reflexão do sujeito A (<xref ref-type="fig" rid="f1">Figura 1</xref>), que não percebeu que a demonstração solicitada é equivalente à demonstração de que <inline-formula><mml:math display="inline" id="m4"><mml:mrow><mml:msqrt><mml:mn>2</mml:mn></mml:msqrt></mml:mrow></mml:math></inline-formula> não é um número racional, e usou esse fato como argumento na resolução do exercício.</p>
          <fig id="f1">
            <label>Figure 1</label>
            <caption>
              <title>Resposta do sujeito A</title>
            </caption>
            <attrib>Fonte: Dados da pesquisa (2018).</attrib>
            <alternatives>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/ebbbf4fbf42a4358d54e3c6d211d3e4e28d7ad73.tif"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/43822993fd69b0125c6b56b8d675bb86183d5c16.png" specific-use="scielo-web"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/646ae1a8a58b5f8b1f3628ba2f112279edf58cba.jpg" specific-use="scielo-web" content-type="scielo-267x140"/>
            </alternatives>
          </fig>
          <p>Esse sujeito, que certamente foi exposto ao conhecimento matemático em questão, pois cursou a disciplina Números e Funções, não percebeu que é justamente a proposição a ser demonstrada uma das afirmações que motiva a ampliação do universo numérico dos racionais. Portanto, não era esperado que, para demonstrá-la, fossem utilizados números irracionais.</p>
          <p>ii) A falta de reflexão do sujeito K,cuja argumentação recorreu a polinômios (<xref ref-type="fig" rid="f2">Figura 2</xref>), surpreendeu as ministrantes, tendo em vista que ele tentou resolver um exercício que diz respeito a um conteúdo do Ensino Fundamental com argumentos de Ensino Médio, nem sempre estudados.</p>
          <fig id="f2">
            <label>Figure 2</label>
            <caption>
              <title>Recorte da resposta do sujeito K</title>
            </caption>
            <attrib>Fonte: Dados da pesquisa (2018).</attrib>
            <alternatives>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/d173f567225ae412b246449782586bc18ad10db5.tif"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/cdba306a6efbfad3c579899a58ed31df818fc0e3.png" specific-use="scielo-web"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/10a6d8a7c9eb47aac31fafaef61f701f22e29cfe.jpg" specific-use="scielo-web" content-type="scielo-267x140"/>
            </alternatives>
          </fig>
          <p>Notou-se, também, que o sujeito K mencionou o Teorema que lista os candidatos a raízes racionais para um polinômio com coeficientes inteiros, mas observou-se que falta a hipótese essencial: coeficientes inteiros. Portanto, o enunciado do teorema mencionado está incompleto. Além disso, cabe esclarecer que o sujeito, em sua argumentação, não testou nenhuma raiz, não utilizando, portanto, o teorema.</p>
          <p>Cabe ressaltar que a falta de reflexão sobre o universo numérico dos sujeitos A e K não era esperada, visto que eles são professores de Educação Básica e atuantes nos anos em que esse resultado deveria ser abordado.</p>
          <p>iii) O sujeito B apresentou erro em argumentação básica, envolvendo a definição de divisibilidade (<xref ref-type="fig" rid="f3">Figura 3</xref>). A igualdade <italic>p</italic><sup>2</sup> = 2<italic>q</italic><sup>2</sup> já garante que <italic>p</italic><sup>2</sup> é um número par, independentemente de qualquer condição sobre os inteiros <italic>p</italic> e <italic>q</italic>. Esse erro foi cometido duas vezes em sua resolução.</p>
          <fig id="f3">
            <label>Figure 3</label>
            <caption>
              <title>Recorte da resposta do sujeito B</title>
            </caption>
            <attrib>Fonte: Dados da pesquisa (2018).</attrib>
            <alternatives>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/e54ca1e41d264b97225fc92b657bd38b6554e052.tif"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/b357d7adad3282cbd4514233e8b8683a33636bb6.png" specific-use="scielo-web"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/76812300c9a98d5680e0bcdb3ddd4d3e0219bb54.jpg" specific-use="scielo-web" content-type="scielo-267x140"/>
            </alternatives>
          </fig>
          <p>iv) O sujeito G apresentou uma segunda resolução, acreditando que poderia apoiar-se na construção da reta real (<xref ref-type="fig" rid="f4">Figura 4</xref>), o que é matematicamente impossível, já que a construção da reta real é motivada por uma insuficiência (algébrica, geométrica ou aritmética) do conjunto dos números racionais que, por sua vez, é equivalente à proposição a ser demonstrada.</p>
          <fig id="f4">
            <label>Figure 4</label>
            <caption>
              <title>Recorte da resposta do sujeito G</title>
            </caption>
            <attrib>Fonte: Dados da pesquisa (2018).</attrib>
            <alternatives>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/18087c9a50de41890b05cce5938d5804bcbdeda6.tif"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/cc5f274403462581ec89c13986d1fb78f467adc2.png" specific-use="scielo-web"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/d8786d2df0490ec0b8246360d2e4176e6eb32755.jpg" specific-use="scielo-web" content-type="scielo-267x140"/>
            </alternatives>
          </fig>
        </sec>
        <sec>
          <title>Classe II: Argumentação do sujeito sobre suas próprias afirmações</title>
          <p>Reconhece-se a dificuldade que qualquer pessoa enfrenta ao tentar identificar o nível adequado de detalhamento requerido em uma argumentação para com seu interlocutor. Apesar disso, foram incluídas, nessa classe, os erros provenientes do uso de afirmações sem justificativas, com justificativas incompletas ou mesmo erradas.</p>
          <p>Com exceção dos sujeitos A e K, reportados nas figuras 1 e 2, os demais sujeitos tentaram,corretamente, provar a afirmação por absurdo. No entanto, embutiram em seus argumentos afirmações (não triviais) sem qualquer demonstração para elas. Por exemplo, seis deles (B, C, D, E, F e G) afirmaram, sem demonstrar, que, se o quadrado de um número é par (ou múltiplo de 2 ou divisível por 2), então tal número é par. Outros dois sujeitos (H e L) sentiram a necessidade de demonstrar tal afirmação, mas não foram claros o suficiente, como ilustra a <xref ref-type="fig" rid="f5">Figura 5</xref>.</p>
          <fig id="f5">
            <label>Figure 5</label>
            <caption>
              <title>Recorte da resposta do sujeito H</title>
            </caption>
            <attrib>Fonte: Dados da pesquisa (2018).</attrib>
            <alternatives>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/e0d0163ef5818029b86a7791b0ced196694ba42b.tif"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/d995146df3a2564b0f402e1e7a9273457e16be7b.png" specific-use="scielo-web"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/c800c4cb52f4acc86d6899c6d57d772145e6a242.jpg" specific-use="scielo-web" content-type="scielo-267x140"/>
            </alternatives>
          </fig>
          <p>A demonstração do sujeito H foi considerada incompleta por não estar claro se ele raciocinou por exaustão (todo número natural ou é par ou é ímpar) ou por contraposição, tendo, nesse caso, escrito demais (<italic>p</italic> ímpar implica <italic>p</italic><sup>2</sup> ímpar, portanto, era desnecessário calcular o quadrado de um número par).</p>
          <p>Nas demonstrações por absurdo apresentadas, sete sujeitos fizeram uso de frações irredutíveis e outros dois (I e J) não fizeram uso da afirmação “se o quadrado de um número é par (ou múltiplo de 2 ou divisível por 2), então tal número é par”, argumentando sobre o número de fatores primos que aparecem nas fatorações das quantidades envolvidas, como ilustra a <xref ref-type="fig" rid="f6">Figura 6</xref>, o que, de fato, é possível.</p>
          <fig id="f6">
            <label>Figure 6</label>
            <caption>
              <title>Recorte da resposta do sujeito J</title>
            </caption>
            <attrib>Fonte: Dados da pesquisa (2018).</attrib>
            <alternatives>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/62c28d48214cc0ce1f6cfaee76596da92780ae3c.tif"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/73eddbd0b6a750132cdab0dd0746fa5f1d197488.png" specific-use="scielo-web"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/0d963e9d152e15d0a35f96817557af8d4b7a2621.jpg" specific-use="scielo-web" content-type="scielo-267x140"/>
            </alternatives>
          </fig>
          <p>O erro, no caso do sujeito J, está no fato de ele não ter salientado que a fatoração em números primos é única, fato que sustenta a última afirmação. Por outro lado, sua argumentação é interessante, pois dispensa a hipótese extra e um tanto artificial de o numerador e o denominador da fração que representa o número racional serem tomados primos entre si. O sujeito usa, também, um argumento de contagem de primos que é bastante natural, porém não o detalha.</p>
          <p>Esse mesmo sujeito também oferece uma demonstração alternativa ao recorrer a um argumento válido que não foi utilizado pelos demais; no entanto,não o demonstra: se um número primo divide um produto de inteiros, então divide um dos fatores (<xref ref-type="fig" rid="f7">Figura 7</xref>).</p>
          <fig id="f7">
            <label>Figure 7</label>
            <caption>
              <title>Recorte da resposta do sujeito J</title>
            </caption>
            <attrib>Fonte: Dados da pesquisa (2018).</attrib>
            <alternatives>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/87bcd29a4077a1a345c3f4dbc16ef063436c19ce.tif"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/75427cabd6056f18d4bd1398fd0809455bab442a.png" specific-use="scielo-web"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/97c3d4fd4f50f4a35341acecd88310fabfc437d7.jpg" specific-use="scielo-web" content-type="scielo-267x140"/>
            </alternatives>
          </fig>
        </sec>
        <sec>
          <title>Classe III: Familiaridade do sujeito com a escrita matemática</title>
          <p>Nessa classe, foram incluídos os erros provenientes de uma falta de familiaridade com a escrita matemática, seja pelo uso de termos típicos da linguagem matemática como “tal que” ou “cujo” mal-empregados, seja pela inadequada ordenação das frases,ou pela confusão com a simbologia matemática. Além disso, foram incluídos casos de falta de clareza nas argumentações.</p>
          <p>Neste exemplo, constata-se que existem alguns sujeitos que ainda explicitam uma não naturalidade com a simbologia matemática, como ilustra a <xref ref-type="fig" rid="f8">Figura 8</xref>.</p>
          <fig id="f8">
            <label>Figure 8</label>
            <caption>
              <title>Recorte da resposta do sujeito L</title>
            </caption>
            <attrib>Fonte: Dados da pesquisa (2018).</attrib>
            <alternatives>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/ea045a4e929b4c2a096683c5e42879d78e4299b2.tif"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/b519a023f200bb550d0dfb4534120916073c9dd2.png" specific-use="scielo-web"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/53d32962a010de5ab673ab72e6f4300d7767bff0.jpg" specific-use="scielo-web" content-type="scielo-267x140"/>
            </alternatives>
          </fig>
          <p>Nesse caso, o sujeito errou ao considerar o conjunto <inline-formula><mml:math display="inline" id="m5"><mml:mrow><mml:mrow><mml:mo>{</mml:mo><mml:mrow><mml:mi>x</mml:mi><mml:mo>=</mml:mo><mml:mo>−</mml:mo><mml:mfrac><mml:mi>a</mml:mi><mml:mi>b</mml:mi></mml:mfrac><mml:mo>;</mml:mo><mml:mi>a</mml:mi><mml:mo>∈</mml:mo><mml:mi>ℤ</mml:mi><mml:mo>,</mml:mo><mml:mi>b</mml:mi><mml:mo>∈</mml:mo><mml:mi>ℤ</mml:mi><mml:mo>,</mml:mo><mml:mi>b</mml:mi><mml:mo>≠</mml:mo><mml:mn>0</mml:mn></mml:mrow><mml:mo>}</mml:mo></mml:mrow></mml:mrow></mml:math></inline-formula> como uma proposição, como requer uma equivalência matemática.</p>
        </sec>
        <sec>
          <title>Classe IV: Preocupação do sujeito com a transposição do resultado para a sala de aula</title>
          <p>Levando em conta que o exercício apenas solicitava uma demonstração, foi considerado erro qualquer preocupação com a sala de aula. Três sujeitos (C, G e L) preocuparam-se com a sala de aula. Por exemplo, o sujeito G, mesmo considerando estar “falando para alunos que desconhecem os números irracionais”, não conseguiu evitá-los em sua argumentação (<xref ref-type="fig" rid="f9">Figura 9</xref>). Salienta-se, também, que a implicação <inline-formula><mml:math display="inline" id="m6"><mml:mrow><mml:msup><mml:mrow><mml:mrow><mml:mo>(</mml:mo><mml:mrow><mml:mfrac><mml:mi>a</mml:mi><mml:mi>b</mml:mi></mml:mfrac></mml:mrow><mml:mo>)</mml:mo></mml:mrow></mml:mrow><mml:mn>2</mml:mn></mml:msup><mml:mo>=</mml:mo><mml:mn>2</mml:mn><mml:mo>→</mml:mo><mml:mfrac><mml:mi>a</mml:mi><mml:mi>b</mml:mi></mml:mfrac><mml:mo>=</mml:mo><mml:msqrt><mml:mn>2</mml:mn></mml:msqrt></mml:mrow></mml:math></inline-formula> está errada, erro já classificadona Classe 1.</p>
          <fig id="f9">
            <label>Figure 9</label>
            <caption>
              <title>Recorte da resposta do sujeito G</title>
            </caption>
            <attrib>Fonte: Dados da pesquisa (2018).</attrib>
            <alternatives>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/6f365942643ffb80d2c576a764b2051cc3a55e26.tif"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/b13d37532187bd3050eea85e46e019ae5a01115b.png" specific-use="scielo-web"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/58a8c56c574fec487fefd00207a8263425627a13.jpg" specific-use="scielo-web" content-type="scielo-267x140"/>
            </alternatives>
          </fig>
          <p>Finaliza-se essa seção ressaltando que nenhuma demonstração foi considerada totalmente correta e que alguns sujeitos cometeram erros em mais de uma classe. Na <xref ref-type="table" rid="t1">Tabela 1</xref>, apresenta-se um resumo dos erros cometidos por cada sujeito, e em qual classe isso ocorreu.</p>
          <table-wrap id="t1">
            <label>Tabela 1</label>
            <caption>
              <title>Distribuição dos erros segundo as classe</title>
            </caption>
            <table frame="hsides" rules="groups">
              <colgroup width="20%">
                <col/>
                <col/>
                <col/>
                <col/>
                <col/>
              </colgroup>
              <thead style="border-top: thin solid; border-bottom: thin solid; border-color: #000000">
                <tr>
                  <th align="center" valign="top">Sujeito</th>
                  <th align="center" valign="top">Classe I</th>
                  <th align="center" valign="top">Classe II</th>
                  <th align="center" valign="top">Classe III</th>
                  <th align="center" valign="top">Classe IV</th>
                </tr>
              </thead>
              <tbody style="border-bottom: thin solid; border-color: #000000">
                <tr>
                  <td align="center" valign="top">A</td>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top"/>
                </tr>
                <tr>
                  <td align="center" valign="top">B</td>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top"/>
                </tr>
                <tr>
                  <td align="center" valign="top">C</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top">X</td>
                </tr>
                <tr>
                  <td align="center" valign="top">D</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top"/>
                </tr>
                <tr>
                  <td align="center" valign="top">E</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top"/>
                </tr>
                <tr>
                  <td align="center" valign="top">F</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top"/>
                </tr>
                <tr>
                  <td align="center" valign="top">G</td>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top">X</td>
                </tr>
                <tr>
                  <td align="center" valign="top">H</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top"/>
                </tr>
                <tr>
                  <td align="center" valign="top">I</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top"/>
                </tr>
                <tr>
                  <td align="center" valign="top">J</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top"/>
                </tr>
                <tr>
                  <td align="center" valign="top">K</td>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top"/>
                </tr>
                <tr style="border-bottom: thin solid; border-color: #000000">
                  <td align="center" valign="top">L</td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top">X</td>
                  <td align="center" valign="top">X</td>
                </tr>
                <tr>
                  <td align="center" valign="top">
                    <bold>Total</bold>
                  </td>
                  <td align="center" valign="top">
                    <bold>140</bold>
                  </td>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top"/>
                  <td align="center" valign="top"/>
                </tr>
              </tbody>
            </table>
            <table-wrap-foot>
              <attrib>Fonte: Elaborado pelas autoras (2019).</attrib>
            </table-wrap-foot>
          </table-wrap>
          <p>Cabe salientar,também, que o sujeito L foi o único que lembrou do que havia sido anunciado para o próximo encontro presencial (diferentes resoluções), procurando, sem êxito, segundo ele, por demonstrações variadas (<xref ref-type="fig" rid="f10">Figura 10</xref>).</p>
          <fig id="f10">
            <label>Figure 10</label>
            <caption>
              <title>Recorte da resposta do sujeito L</title>
            </caption>
            <attrib>Fonte: Dados da pesquisa (2018).</attrib>
            <alternatives>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/b1c7e684ff0b6a69306019446d474193d8222189.tif"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/d1a378b4d2015a0862378a11dd7c3aba25404a10.png" specific-use="scielo-web"/>
              <graphic xlink:href="https://minio.scielo.br/documentstore/1980-4415/JHVKpRBtgd47h5F6YDz6mSm/776bb14ea1f096c179e0485501488b2a2b3e9b67.jpg" specific-use="scielo-web" content-type="scielo-267x140"/>
            </alternatives>
          </fig>
          <p>A variedade de erros cometidos pelos sujeitos, aqui relatados, levaram as ministrantes a alterar o planejamento do encontro seguinte, optando pela reflexão com o grupo sobre os erros cometidos, no lugar de simplesmente classificar as demonstrações por ordem crescente de complexidade e, a partir delas, analisar se alguma é ou pode ser adequada a um 8° ano do Ensino Fundamental, bem como a um 1° ano do Ensino Médio. Afinal, nenhuma das resoluções apresentadas constituiu uma demonstração.</p>
          <p>Durante a reflexão de grupo, discutiu-se a adaptação da demonstração para a Educação Básica. Com o objetivo de ilustrar o que poderia ser considerado como uma demonstração da irracionalidade de “raiz de 2” para tal público, apresenta-se a seguir uma adaptação de <xref ref-type="bibr" rid="B11">Lima (2013)</xref>. Será utilizado,como pré-requisito,que a fatoração em primos do quadrado de um número natural diferente de 0 e de 1 envolve um número par de fatores primos. Como enunciado adaptado, temos: <italic>Não existe um número racional cujo quadrado é igual a 2.</italic> Da mesma forma, como prova adaptada: Se existisse um número racional – digamos, <inline-formula><mml:math display="inline" id="m7"><mml:mrow><mml:mfrac><mml:mi>a</mml:mi><mml:mi>b</mml:mi></mml:mfrac><mml:mo>,</mml:mo></mml:mrow></mml:math></inline-formula>, sendo <italic>a, b</italic> naturais e <inline-formula><mml:math display="inline" id="m8"><mml:mi>b</mml:mi><mml:mo>≠</mml:mo><mml:mn>0</mml:mn></mml:math></inline-formula>, cujo quadrado é igual a 2, então <inline-formula><mml:math display="inline" id="m9"><mml:msup><mml:mrow><mml:mo>(</mml:mo><mml:mrow><mml:mfrac><mml:mi>a</mml:mi><mml:mi>b</mml:mi></mml:mfrac></mml:mrow><mml:mo>)</mml:mo></mml:mrow><mml:mn>2</mml:mn></mml:msup><mml:mo>=</mml:mo><mml:mn>2</mml:mn></mml:math></inline-formula>, ou ainda, <italic>a</italic><sup>2</sup> = 2<italic>b</italic><sup>2</sup>.</p>
          <p>Se <italic>a</italic> fosse igual a zero ou igual a 1, não seria possível tal igualdade; se <italic>b</italic> fosse igual a 1, então teríamos <italic>a</italic><sup>2</sup> = 2, sendo <italic>a</italic> um número natural, o que também não seria possível. Assim, <italic>a</italic> e <italic>b</italic> são diferentes de 0 e de 1, portanto possuem uma fatoração em primos.</p>
          <p>Pelo pré-requisito apontado anteriormente, <italic>a</italic><sup>2</sup> e <italic>b</italic><sup>2</sup> possuem ambos um número par de fatores em sua fatoração em primos; então, 2<italic>b</italic><sup>2</sup> possui um número ímpar de fatores primos, o que impossibilita<xref ref-type="fn" rid="fn3"><sup>3</sup></xref> a igualdade <italic>a</italic><sup>2</sup> = 2<italic>b</italic><sup>2</sup>. Assim, concluímos que não existem <italic>a, b</italic> naturais tais que <inline-formula><mml:math display="inline" id="m10"><mml:msup><mml:mrow><mml:mo>(</mml:mo><mml:mrow><mml:mfrac><mml:mi>a</mml:mi><mml:mi>b</mml:mi></mml:mfrac></mml:mrow><mml:mo>)</mml:mo></mml:mrow><mml:mn>2</mml:mn></mml:msup><mml:mo>=</mml:mo><mml:mn>2</mml:mn></mml:math></inline-formula>, ou seja, não existe número racional cujo quadrado é igual a 2.</p>
        </sec>
      </sec>
      <sec>
        <title>4.2 Etapa 3: sobre a reflexão com o grupo sobre os erros cometidos</title>
        <p>Com a finalidade de promover a reflexão (sobre a atividade) com o grupo, as ministrantes propuseram, no segundo encontro presencial desta atividade, projetar as 12 resoluções, sem identificação do autor, para que o grupo as analisasse, uma a uma.</p>
        <p>A ordem das projeções foi baseada no grau de complexidade envolvido nos argumentos apresentados na resolução. Naturalmente, um novo objetivo se fez presente nesse encontro: a discussão quanto à correção e à forma de se expressar em Matemática. Nesse momento, destacou-se a importância e a relevância de começar por analisar as resoluções produzidas pelo próprio grupo. Salientou-se que o objetivo da avaliação a ser realizada em conjunto era tão somente de conscientização e de reflexão, buscando retificar-se o erro, sem qualquer intenção negativa, conforme alega <xref ref-type="bibr" rid="B22">Torre (2007</xref>, p. 138):</p>
        <disp-quote>
          <p>A aprendizagem e a formação foram descritas por nós em termos de mudanças. Enquanto essa não acontece, não há uma aprendizagem realmente significativa. É, portanto, a consciência do sujeito sobre os seus erros o que contribuirá para eliminá-los. A correção do professor por si só não introduz mudanças no sujeito, enquanto esse não refletir sobre seus erros. Isso é o que quero dizer com o termo retificação.</p>
        </disp-quote>
        <p>Ainda segundo <xref ref-type="bibr" rid="B22">Torre (2007)</xref>, a correção pode ser realizada pelo professor, pelo aluno ou pelos colegas. Neste caso, como o intuito foi conscientizar o sujeito do seu erro, tivemos como prioridade a autocorreção e a reflexão em conjunto, visto que dessa forma também se evolui com o auxílio de outras pessoas.</p>
        <p>A primeira resolução projetada pelas ministrantes foi a do sujeito A (<xref ref-type="fig" rid="f1">Figura 1</xref>). Apesar de a projeção não estar identificada, o autor do trabalho se acusou e comentou que fez a tarefa da forma “mais simples”. Questionou-se o grupo se havia erros nessa resolução, e alguns responderam que tudo o que estava escrito estava “correto”. Com tal afirmação, acredita-se que, no entendimento dos sujeitos, cada frase que compõe o argumento é verdadeira, mas o conjunto delas não constitui uma resolução correta. Ninguém comentou sobre a inadequabilidade do termo “mais simples”, utilizado oralmente pelo sujeito autor da resolução projetada. Acredita-se que, nesse primeiro momento, os sujeitos ainda estavam um pouco tímidos para expor críticas a seus pares.</p>
        <p>Ainda na discussão dessa primeira resolução, o sujeito B comentou que, quando se escreve algo, escreve-se “para a gente, não para que os outros leiam”, evidenciando que não levou em consideração que sua resolução seria lida por outras pessoas, no caso, no mínimo, pelas ministrantes. Segundo <xref ref-type="bibr" rid="B22">Torre (2007</xref>, p. 91), “Um professor que já superou a fase inicial atua mais por rotina que por reflexão, quando deveria ser a reflexão a acompanhar suas tomadas de decisões (…)”.</p>
        <p>Com a projeção da segunda resolução (a do sujeito B), o grupo foi questionado sobre o que poderia ser observado na resposta do colega. Todos teceram algum comentário sobre a técnica de demonstração utilizada, isto é, a demonstração por absurdo.</p>
        <p>Na sequência, foram projetadas, uma de cada vez, as resoluções dos sujeitos C, D e E, nessa ordem, cujos erros foram considerados pelas ministrantes semelhantes aos cometidos pelo sujeito B, e integrantes da classe II. Durante a discussão, um dos participantes indagou “até onde vai uma demonstração? O que se assume quando vai demonstrar-se algo?”,evidenciando que todas as demonstrações que lhes foram apresentadas, tanto em sua graduação como em seu mestrado, não foram suficientes para elucidar tais questões. De fato, <xref ref-type="bibr" rid="B9">Dewey (1959)</xref> afirma que o pensamento reflexivo tem como objetivo final concluir algo e que leva a indagar, pois“[…] examinar até que ponto uma coisa pode ser considerada garantia para acreditarmos em outra é, por conseguinte, o fator central de todo o ato de pensar reflexivo ou nitidamente intelectual” (<xref ref-type="bibr" rid="B9">DEWEY, 1959</xref>, p.20).</p>
        <p>Pôde-se perceber, no decorrer dessa discussão, uma empolgação por parte dos sujeitos, que efetivamente aproveitaram o espaço para refletir sobre o trabalho dos colegas e o seu próprio, atingindo-se um dos objetivos da reflexão em grupo, corroborando a afirmação de <xref ref-type="bibr" rid="B15">Raelin (2001)</xref> no que diz respeito à possibilidade de dar e receber <italic>feedback</italic>.</p>
        <p>No momento em que foi projetada a resolução do sujeito E, ele antecipou-se nos comentários: “essa é a minha solução e eu cometi os mesmos erros dos colegas”.</p>
        <p>Percebeu-se que essa reflexão possibilitou aos sujeitos reconhecerem que ainda existe falta de conhecimento e de cuidado com aquilo que é produzido por eles próprios. Isso ficou mais evidente ainda ao projetar-se a resolução do sujeito F e ele declarar: “já sei, não provei que o quadrado é par e meu português está bem ruim”. Isso ratifica a afirmação de Lopes e Silva (<xref ref-type="bibr" rid="B12">2016</xref>, p. 297):</p>
        <disp-quote>
          <p>O aprendizado ocorre quando se permite que o indivíduo seja capaz de aprender, quando se oportuniza diferentes maneiras de usar uma mesma experiência, pois isso o leva a realizar diversas associações e combinações de ideias, de acordo com as circunstâncias a que lhe são apresentadas.</p>
        </disp-quote>
        <p>Essa fala indica que o momento de reflexão oportunizou ao sujeito F um olhar diferente sobre sua produção. O mesmo ocorreu com o sujeito G, que percebeu a confusão de ideias apresentadas em sua resolução e, com o auxílio dos colegas, conseguiu compreender qual era, de fato, a intenção da atividade.</p>
        <p>Embora as produções dos sujeitos H, I, J e K tenham sido tão comentadas quanto as anteriores, destaca-se aqui apenas o que parece mais relevante para o contexto deste estudo, isto é,o fato de que o aluno J utilizou-se de um apelo geométrico em sua resolução,algo que reforça a relevância do exercício proposto: aplicando o Teorema de Pitágoras a um quadrado de lado unitário, o enunciado do exercício traduz-se para a questão sobre a racionalidade do comprimento da diagonal do quadrado.Ao projetar-se a última resolução, a do sujeito L, ele afirmou não ter entendido a proposta da atividade, porém reconheceu que a exposição das produções dos colegas fez com que suas dúvidas fossem esclarecidas.</p>
      </sec>
      <sec>
        <title>4.3 Etapa 4: Relato das respostas dos sujeitos no questionário de avaliação da atividade</title>
        <p>Como uma das propostas da atividade relatada nesta seção é dar voz aos sujeitos, ouvindo suas reflexões acerca do saber matemático que têm, foi-lhes solicitado responderem, após o segundo encontro presencial, um questionário disponibilizado no AVA. Tal questionário serviu como mais uma fonte de informações para as ministrantes.Esse instrumento teve como objetivo avaliar o impacto da reflexão que a tarefa proposta teve sobre os sujeitos. Ele foi respondido por todos os 12 sujeitos que participaram da atividade. No que segue, é apresentada uma síntese das respostas obtidas. Ressalta-se que os questionários foram respondidos anonimamente, para que os sujeitos tivessem maior liberdade para fazê-lo.</p>
        <p>Ao serem questionados se acreditam que a realização da tarefa foi proveitosa para a sua formação acadêmica, 11 responderam <italic>sim,</italic> enquanto apenas um respondeu <italic>talvez</italic>. Quando foram solicitados a justificar suas respostas, foi possível perceber,a partir dessas justificativas, que nem todos atingiram o objetivo da tarefa, mas houve,pelo menos, uma exceção, a saber, o sujeito que respondeu <italic>talvez</italic>. Para ele, a demonstração solicitada é simples e de conteúdo conhecido, então não desenvolveu muito o conhecimento, mas <italic>“se considerar a plenária, aí ajudou muito, a discussão enriqueceu muito o conhecimento a respeito de demonstrações”</italic> (Questionário do AVA, 2018).</p>
        <p>Cabe ressaltar que esse sujeito não só se manteve coerente em sua justificativa como atendeu à expectativa das ministrantes de que a demonstração solicitada não deveria vir a constituir um problema para os sujeitos.</p>
        <p>Ao serem questionados se acreditam que a atividade proposta foi proveitosa para a sua formação como professores, todos os sujeitos responderam que <italic>sim</italic>, sendo que dois deles ainda ressaltaram a importância da demonstração nesse processo, afirmando que <italic>“Sempre é importante relembrarmos algumas demonstrações de assuntos que podem e devem vir à tona quando estamos frente a alunos indagadores”</italic> (Questionário do AVA, 2018).</p>
        <p>No que diz respeito, especificamente, à discussão realizada a partir das respostas projetadas, todos os sujeitos concordaram que ela foi proveitosa para a sua formação como professores. Um deles evidenciou que o momento oportunizou sua reflexão como professor ao afirmar que <italic>“Sempre que temos a oportunidade de refletir sobre nossa didática, está contribuindo para nossa formação como professor”</italic> (Questionário do AVA, 2018).</p>
        <p>Outro sujeito ressaltou que a discussão oportunizou uma reflexão sobre a linguagem empregada, reconhecendo que diversas linguagens foram apresentadas, sendo umas mais simples, outras mais complexas. Ele também acrescentou que <italic>“Nós, professores, enquanto alunos, conseguimos observar qual o linguajar mais adequado para tratar o assunto em sala de aula nos diversos níveis”</italic> (Questionário do AVA, 2018).</p>
        <p>No que concerne aos erros por eles cometidos ou pela imprecisão nos argumentos, dois sujeitos foram explícitos quanto a esta reflexão, e um deles reconheceu: <italic>“Nem sempre estamos passando informações completas aos nossos alunos, ou considerando conteúdos já estudados. A discussão fez com que percebesse que devemos ter mais cuidado com isso”</italic> (Questionário do AVA, 2018). Cabe salientar, na última resposta relatada, que o sujeito reconhece que, em uma demonstração,as argumentações que se revelam naturais nem sempre são as mesmas.</p>
        <p>Todos os sujeitos questionados manifestaram que a reflexão oportunizada pela discussão foi importante para a sua prática docente, e dois ressaltaram a importância da troca com os colegas. Destes últimos, um deles inclusive declarou: <italic>“Pretendo aplicar sistemática parecida com meus colegas na escola onde leciono”</italic> (Questionário do AVA, 2018).</p>
        <p>Ao serem questionados sobre como as discussões realizadas iriam contribuir (ou não) para a sua formação enquanto professores, uma resposta se destacou por evidenciar a reflexão do docente: <italic>“Foram importantes por permitirem uma reflexão sobre o quanto detalhes podem causar confusões ou interpretações errôneas na Matemática”</italic> (Questionário do AVA, 2018).</p>
        <p>Quando convidados a registrarem outras observações sobre a atividade realizada, apenas quatro sujeitos se manifestaram. Destaca-se aquela que exaltou a discussão oportunizada: <italic>“Discussão altamente produtiva e enriquecedora pelo volume de ideias e orientações apresentadas”</italic> (Questionário do AVA, 2018).</p>
        <p>A partir das respostas dadas ao questionário, acredita-se que os sujeitos conseguiram discutir suas próprias concepções de erro. Reitera-se que, nessa atividade,o objetivo inicial não foi o de realizar a reflexão a partir dos erros, nem ao menos dar voz aos sujeitos, seja na reflexão em grupo, seja no questionário. Porém,a mudança para essa prática mostrou o quanto a troca de experiência e as diferentes visões foram enriquecedoras a todos os envolvidos.</p>
      </sec>
    </sec>
    <sec sec-type="conclusions">
      <title>5 Considerações finais</title>
      <p>Neste trabalho, relatou-se uma atividade realizada com professores da Educação Básica em um curso de formação continuada que iniciou com a tarefa: <italic>A título de exercitar-se o pensamento matemático, solicita-se a demonstração da afirmação: Não existe um número racional cujo quadrado é igual a 2.</italic></p>
      <p>A atividade foi planejada, inicialmente, com o objetivo de exercitar com os sujeitos o pensamento matemático por meio da produção de uma demonstração.Era um propósito da atividade, também, oportunizar uma reflexão coletiva sobre as resoluções apresentadas na primeira etapa, bem como escolher, dentre as diferentes demonstrações produzidas pelos sujeitos, aquela(s) que promovesse(m) a compreensão de estudantes de um 8° ano do Ensino Fundamental ou de um 1° ano do Ensino Médio, quanto ao tópico em questão.</p>
      <p>No entanto, a atividade teve seu objetivo alterado após a análise, por parte das autoras, das 12 resoluções, passando-se a incluir, como objetivo, uma reflexão em grupo baseada na Análise de Erros. Essa atividade foi apoiada nas ideias de <xref ref-type="bibr" rid="B8">Cury (2013)</xref>, que aborda a Análise de Erros como uma metodologia de ensino que oportuniza aos estudantes reconhecerem os seus próprios erros e que gera uma reflexão sobre o processo de ensinar e aprender.</p>
      <p>Para os sujeitos da pesquisa, foi relevante e salutar a interação com seus pares, em uma postura reflexiva, que provocou uma avaliação de suas próprias concepções e oportunizou uma prática do pensamento matemático, pois permitiu uma retomada de lógica, de técnicas de demonstração,de conceitos matemáticos e de sua pertinência na escola. Além disso, o termo “salutar” deve-se ao fato de que, apesar das resoluções não serem identificadas no momento da projeção, os sujeitos sentiram-se à vontade para se identificarem para os colegas e escutarem os comentários, bem como em externarem suas próprias reflexões, advindas do momento de discussão.Na perspectiva das autoras, isso evidencia que a reflexão em grupo e a Análise de Erros foi encarada pelos sujeitos de forma receptiva.</p>
      <p>Pelas respostas obtidas no questionário de avaliação da atividade, foi possível perceber que todos os sujeitos questionados consideraram a reflexão oportunizada pela discussão importante para a sua prática docente, e dois ressaltaram também a importância da troca com os colegas. Assim, a atividade realizada reiterou para as autoras o quanto a troca de experiência e as diferentes visões podem ser enriquecedoras a todos os envolvidos.Pode-se, também, constatar a fragilidade da argumentação em Matemática entre esses professores, o que reforça a necessidade desse profissional manter-se em formação continuada,envolvendo conteúdos matemáticos e argumentações, seja sobre o conhecimento matemático, seja sobre o conhecimento matemático para o ensino.</p>
      <p>Espera-se, com a realização deste trabalho que descreve o processo de reflexão realizado durante uma atividade e reflete sobre os erros conceituais acerca do conteúdo a ser ensinado, ter contribuído com a formação continuada de professores e fomentado pesquisas nessa direção.</p>
    </sec>
  </body>
  <back>
    <fn-group>
      <fn fn-type="other" id="fn1">
        <label>1</label>
        <p>Hanna é uma pesquisadora da Universidade de Toronto que defende o retorno das demonstrações à sala de aula, escolhendo-se aquelas que auxiliem a promover a compreensão: "O mais importante desafio aos educadores matemáticos, no que diz respeito a demonstrações, é abrilhantar o seu papel em sala de aula, encontrando caminhos efetivos de utilizá-la como veículo para promover o aprendizado e a compreensão da matemática" (<xref ref-type="bibr" rid="B10">HANNA, 1995</xref>).</p>
      </fn>
      <fn fn-type="other" id="fn2">
        <label>2</label>
        <p>Convencionou-se que o termo englobaria: conceituar, definir, testar para intuir, intuir, conjecturar, generalizar, particularizar e, principalmente, demonstrar.</p>
      </fn>
      <fn fn-type="other" id="fn3">
        <label>3</label>
        <p>Cabe ressaltar que, no Ensino Fundamental, a unicidade da fatoração em primos de um número natural diferente de 0 e de 1 é, geralmente, considerada intuitiva.</p>
      </fn>
    </fn-group>
    <ref-list>
      <title>Referências</title>
      <ref id="B1">
        <element-citation publication-type="journal">
          <person-group person-group-type="author">
            <name>
              <surname>ALMEIDA</surname>
              <given-names>L. M. W.</given-names>
            </name>
          </person-group>
          <article-title>Modelagem Matemática: um Caminho para o Pensamento Reflexivo dos Futuros Professores de Matemática</article-title>
          <source>Revista Contexto &amp; Educação</source>
          <comment>Ijuí</comment>
          <volume>21</volume>
          <issue>76</issue>
          <fpage>115</fpage>
          <lpage>126</lpage>
          <year>2006</year>
        </element-citation>
        <mixed-citation>ALMEIDA, L. M. W. Modelagem Matemática: um Caminho para o Pensamento Reflexivo dos Futuros Professores de Matemática. <bold>Revista Contexto &amp; Educação</bold>, Ijuí, v. 21, n.76, p. 115-126, 2006.</mixed-citation>
      </ref>
      <ref id="B2">
        <element-citation publication-type="book">
          <person-group person-group-type="author">
            <name>
              <surname>BARDIN</surname>
              <given-names>L.</given-names>
            </name>
          </person-group>
          <source>Análise de conteúdo</source>
          <publisher-loc>Lisboa</publisher-loc>
          <publisher-name>Edições 70</publisher-name>
          <year>1979</year>
        </element-citation>
        <mixed-citation>BARDIN, L. <bold>Análise de conteúdo</bold>. Lisboa: Edições 70, 1979.</mixed-citation>
      </ref>
      <ref id="B3">
        <element-citation publication-type="journal">
          <person-group person-group-type="author">
            <name>
              <surname>BORASI</surname>
              <given-names>R.</given-names>
            </name>
          </person-group>
          <article-title>Exploring mathematics through the analysis of Errors</article-title>
          <source>For the Learning of Mathematics</source>
          <comment>Montreal</comment>
          <volume>7</volume>
          <issue>3</issue>
          <fpage>2</fpage>
          <lpage>8</lpage>
          <month>11</month>
          <year>1987</year>
        </element-citation>
        <mixed-citation>BORASI, R. Exploring mathematics through the analysis of Errors. <bold>For the Learning of Mathematics</bold>, Montreal. v.7, n.3, p. 2-8, nov. 1987.</mixed-citation>
      </ref>
      <ref id="B4">
        <element-citation publication-type="journal">
          <person-group person-group-type="author">
            <name>
              <surname>CARRARO</surname>
              <given-names>P. R.</given-names>
            </name>
            <name>
              <surname>ANDRADE</surname>
              <given-names>A. S.</given-names>
            </name>
          </person-group>
          <article-title>O professor do ensino fundamental em grupos de reflexão</article-title>
          <source>Rev. Mal-Estar Subj</source>
          <comment>Fortaleza</comment>
          <volume>11</volume>
          <issue>4</issue>
          <fpage>1339</fpage>
          <lpage>1378</lpage>
          <month>12</month>
          <year>2011</year>
        </element-citation>
        <mixed-citation>CARRARO, P. R.; ANDRADE, A. S. O professor do ensino fundamental em grupos de reflexão. <bold>Rev. Mal-Estar Subj.</bold>, Fortaleza, v. 11, n. 4, p. 1339-1378, dez. 2011.</mixed-citation>
      </ref>
      <ref id="B5">
        <element-citation publication-type="journal">
          <person-group person-group-type="author">
            <name>
              <surname>CAVASOTTO</surname>
              <given-names>Marcelo</given-names>
            </name>
            <name>
              <surname>VIALI</surname>
              <given-names>Lorí</given-names>
            </name>
          </person-group>
          <article-title>Dificuldades na aprendizagem de cálculo: o que os erros podem informar</article-title>
          <source>Boletim GEPEM</source>
          <issue>59</issue>
          <fpage>15</fpage>
          <lpage>33</lpage>
          <season>jul-dez</season>
          <year>2011</year>
        </element-citation>
        <mixed-citation>CAVASOTTO, Marcelo; VIALI, Lorí. Dificuldades na aprendizagem de cálculo: o que os erros podem informar. <bold>Boletim GEPEM</bold>, n° 59, p. 15-33, jul-dez. 2011.</mixed-citation>
      </ref>
      <ref id="B6">
        <element-citation publication-type="other">
          <person-group person-group-type="author">
            <name>
              <surname>CURY</surname>
              <given-names>H. N.</given-names>
            </name>
          </person-group>
          <source><bold>Análise de erros em demonstrações de Geometria Plana</bold>: Um estudo com alunos do terceiro grau</source>
          <comment>1988. 186f. Dissertação (Mestrado em Educação)</comment>
          <publisher-name>Faculdade de Educação, Universidade Federal do Rio Grande do Sul</publisher-name>
          <publisher-loc>Porto Alegre</publisher-loc>
        </element-citation>
        <mixed-citation>CURY, H. N. <bold>Análise de erros em demonstrações de Geometria Plana</bold>: Um estudo com alunos do terceiro grau. 1988. 186f. Dissertação (Mestrado em Educação) - Faculdade de Educação, Universidade Federal do Rio Grande do Sul, Porto Alegre, 1988.</mixed-citation>
      </ref>
      <ref id="B7">
        <element-citation publication-type="book">
          <person-group person-group-type="author">
            <name>
              <surname>CURY</surname>
              <given-names>H. N.</given-names>
            </name>
          </person-group>
          <chapter-title>Análise de Erros</chapter-title>
          <source>ENCONTRO NACIONAL DE EDUCAÇÃO MATEMÁTICA</source>
          <comment>10., 2010, Salvador. <bold>Anais…</bold></comment>
          <publisher-loc>Salvador</publisher-loc>
          <publisher-name>SBEM</publisher-name>
          <year>2010</year>
          <fpage>1</fpage>
          <lpage>11</lpage>
        </element-citation>
        <mixed-citation>CURY, H. N. Análise de Erros. In: ENCONTRO NACIONAL DE EDUCAÇÃO MATEMÁTICA, 10., 2010, Salvador. <bold>Anais…</bold> Salvador: SBEM, 2010. p. 1-11.</mixed-citation>
      </ref>
      <ref id="B8">
        <element-citation publication-type="book">
          <person-group person-group-type="author">
            <name>
              <surname>CURY</surname>
              <given-names>H. N.</given-names>
            </name>
          </person-group>
          <source><bold>Análise de erros</bold>: o que podemos aprender com as respostas dos alunos</source>
          <publisher-loc>Belo Horizonte</publisher-loc>
          <publisher-name>Autêntica</publisher-name>
          <year>2013</year>
        </element-citation>
        <mixed-citation>CURY, H. N. <bold>Análise de erros</bold>: o que podemos aprender com as respostas dos alunos. Belo Horizonte: Autêntica, 2013.</mixed-citation>
      </ref>
      <ref id="B9">
        <element-citation publication-type="book">
          <person-group person-group-type="author">
            <name>
              <surname>DEWEY</surname>
              <given-names>J.</given-names>
            </name>
          </person-group>
          <source>Como pensamos</source>
          <edition>3. ed</edition>
          <publisher-loc>São Paulo</publisher-loc>
          <publisher-name>Editora Nacional</publisher-name>
          <year>1959</year>
        </element-citation>
        <mixed-citation>DEWEY, J. <bold>Como pensamos</bold>. 3. ed. São Paulo: Editora Nacional, 1959.</mixed-citation>
      </ref>
      <ref id="B10">
        <element-citation publication-type="journal">
          <person-group person-group-type="author">
            <name>
              <surname>HANNA</surname>
              <given-names>G.</given-names>
            </name>
          </person-group>
          <article-title>Challenges to the Importance of Proof</article-title>
          <source>For the Learning of Mathematics</source>
          <comment>Montreal</comment>
          <volume>15</volume>
          <issue>3</issue>
          <fpage>42</fpage>
          <lpage>49</lpage>
          <month>11</month>
          <year>1995</year>
        </element-citation>
        <mixed-citation>HANNA, G. Challenges to the Importance of Proof. <bold>For the Learning of Mathematics</bold>, Montreal, v. 15, n. 3, p. 42-49, nov. 1995.</mixed-citation>
      </ref>
      <ref id="B11">
        <element-citation publication-type="book">
          <person-group person-group-type="author">
            <name>
              <surname>LIMA</surname>
              <given-names>E. L.</given-names>
            </name>
          </person-group>
          <source>Números e funções reais</source>
          <publisher-loc>Rio de Janeiro</publisher-loc>
          <publisher-name>Sociedade Brasileira de Matemática</publisher-name>
          <year>2013</year>
        </element-citation>
        <mixed-citation>LIMA, E. L. <bold>Números e funções reais</bold>. Rio de Janeiro: Sociedade Brasileira de Matemática, 2013.</mixed-citation>
      </ref>
      <ref id="B12">
        <element-citation publication-type="journal">
          <person-group person-group-type="author">
            <name>
              <surname>LOPES</surname>
              <given-names>J. I.</given-names>
            </name>
            <name>
              <surname>SILVA</surname>
              <given-names>J.H. M.</given-names>
            </name>
          </person-group>
          <article-title>O Pensar Reflexivo Como Objetivo</article-title>
          <source>Revista Opinião Filosófica</source>
          <comment>Porto Alegre</comment>
          <volume>7</volume>
          <issue>1</issue>
          <fpage>286</fpage>
          <lpage>302</lpage>
          <year>2016</year>
        </element-citation>
        <mixed-citation>LOPES, J. I.; SILVA, J.H. M. O Pensar Reflexivo Como Objetivo. <bold>Revista Opinião Filosófica</bold>, Porto Alegre, v. 7, n. 1, p. 286-302, 2016.</mixed-citation>
      </ref>
      <ref id="B13">
        <element-citation publication-type="journal">
          <person-group person-group-type="author">
            <name>
              <surname>PIVETTA</surname>
              <given-names>H. M. F.</given-names>
            </name>
            <name>
              <surname>ISAIA</surname>
              <given-names>S. M. A.</given-names>
            </name>
          </person-group>
          <article-title>Grupo reflexivo de professores da educação superior: Estudo sobre seus movimentos construtivos</article-title>
          <source>Rev. Port. de Educação</source>
          <comment>Braga</comment>
          <volume>27</volume>
          <issue>1</issue>
          <fpage>111</fpage>
          <lpage>132</lpage>
          <month>06</month>
          <year>2014</year>
        </element-citation>
        <mixed-citation>PIVETTA, H. M. F.; ISAIA, S. M. A. Grupo reflexivo de professores da educação superior: Estudo sobre seus movimentos construtivos. <bold>Rev. Port. de Educação</bold>, Braga, v.27, n.1, p.111-132, jun. 2014.</mixed-citation>
      </ref>
      <ref id="B14">
        <element-citation publication-type="journal">
          <person-group person-group-type="author">
            <name>
              <surname>POSTHUMA</surname>
              <given-names>B.</given-names>
            </name>
          </person-group>
          <article-title>Mathematics teachers' reflective practice within the context of adapted lesson study</article-title>
          <source>Pythagoras</source>
          <volume>33</volume>
          <issue>3</issue>
          <month>11</month>
          <year>2012</year>
          <comment>Disponível em : <ext-link ext-link-type="uri" xlink:href="https://pythagoras.org.za/index.php/pythagoras/article/view/140/219">https://pythagoras.org.za/index.php/pythagoras/article/view/140/219</ext-link> </comment>
          <date-in-citation content-type="access-date">Acesso em: 22 abr. 2018</date-in-citation>
        </element-citation>
        <mixed-citation>POSTHUMA, B. Mathematics teachers' reflective practice within the context of adapted lesson study. <bold>Pythagoras</bold>, [s.l.], v. 33, n. 3, nov. 2012. Disponível em : <ext-link ext-link-type="uri" xlink:href="https://pythagoras.org.za/index.php/pythagoras/article/view/140/219">https://pythagoras.org.za/index.php/pythagoras/article/view/140/219</ext-link>. Acesso em: 22 abr. 2018.</mixed-citation>
      </ref>
      <ref id="B15">
        <element-citation publication-type="journal">
          <person-group person-group-type="author">
            <name>
              <surname>RAELIN</surname>
              <given-names>J. A.</given-names>
            </name>
          </person-group>
          <article-title>Public reflection as the basis of learning</article-title>
          <source>Management Learning</source>
          <comment>Thousand Oaks</comment>
          <volume>32</volume>
          <issue>1</issue>
          <fpage>12</fpage>
          <lpage>30</lpage>
          <year>2001</year>
        </element-citation>
        <mixed-citation>RAELIN, J. A. Public reflection as the basis of learning. <bold>Management Learning</bold>, Thousand Oaks, v. 32, n. 1, p. 12-30, 2001.</mixed-citation>
      </ref>
      <ref id="B16">
        <element-citation publication-type="book">
          <person-group person-group-type="author">
            <name>
              <surname>RIPOLL</surname>
              <given-names>J. B.</given-names>
            </name>
            <name>
              <surname>RIPOLL</surname>
              <given-names>C. C.</given-names>
            </name>
            <name>
              <surname>SILVEIRA</surname>
              <given-names>J. F. P.</given-names>
            </name>
          </person-group>
          <source>Números Racionais, Reais e Complexos</source>
          <edition>2. ed</edition>
          <publisher-loc>Porto Alegre</publisher-loc>
          <publisher-name>Editora da UFRGS</publisher-name>
          <year>2011</year>
        </element-citation>
        <mixed-citation>RIPOLL, J. B.; RIPOLL, C. C.; SILVEIRA, J. F. P. <bold>Números Racionais, Reais e Complexos</bold>. 2. ed. Porto Alegre: Editora da UFRGS, 2011.</mixed-citation>
      </ref>
      <ref id="B17">
        <element-citation publication-type="journal">
          <person-group person-group-type="author">
            <name>
              <surname>ROSA</surname>
              <given-names>C. C.</given-names>
            </name>
            <name>
              <surname>KATO</surname>
              <given-names>L. A.</given-names>
            </name>
          </person-group>
          <article-title>A Modelagem Matemática e o Exercício do Professor Reflexivo: a experiência de Elias</article-title>
          <source>Perspectivas da Educação Matemática</source>
          <comment>Campo Grande</comment>
          <volume>7</volume>
          <issue>14</issue>
          <fpage>220</fpage>
          <lpage>235</lpage>
          <year>2014</year>
        </element-citation>
        <mixed-citation>ROSA, C. C.; KATO, L. A. A Modelagem Matemática e o Exercício do Professor Reflexivo: a experiência de Elias. <bold>Perspectivas da Educação Matemática</bold>, Campo Grande, v. 7, n.14, p. 220-235, 2014.</mixed-citation>
      </ref>
      <ref id="B18">
        <element-citation publication-type="journal">
          <person-group person-group-type="author">
            <name>
              <surname>SILVA</surname>
              <given-names>A. B.</given-names>
            </name>
            <name>
              <surname>ARAÚJO</surname>
              <given-names>G.D. E.</given-names>
            </name>
            <name>
              <surname>CARRAZZONI</surname>
              <given-names>M. D.</given-names>
            </name>
          </person-group>
          <article-title>O processo de reflexão no contexto da ação: a percepção de executivos e empreendedores</article-title>
          <source>Revista Eletrônica de Estratégia &amp; Negócios</source>
          <comment>Florianópolis</comment>
          <volume>9</volume>
          <issue>3</issue>
          <fpage>155</fpage>
          <lpage>181</lpage>
          <season>set./dez.</season>
          <year>2016</year>
        </element-citation>
        <mixed-citation>SILVA, A. B.; ARAÚJO, G.D. E.; CARRAZZONI, M. D. O processo de reflexão no contexto da ação: a percepção de executivos e empreendedores. <bold>Revista Eletrônica de Estratégia &amp; Negócios</bold>, Florianópolis, v. 9, n. 3, p. 155-181, set./dez. 2016.</mixed-citation>
      </ref>
      <ref id="B19">
        <element-citation publication-type="journal">
          <person-group person-group-type="author">
            <name>
              <surname>SIMÃO</surname>
              <given-names>A. M. V.</given-names>
            </name>
            <etal/>
          </person-group>
          <article-title>Formação de professores em contextos colaborativos; Um projecto de investigação em curso</article-title>
          <source>Sísifo - Revista de Ciências da Educação</source>
          <comment>Americana</comment>
          <volume>8</volume>
          <fpage>61</fpage>
          <lpage>74</lpage>
          <year>2009</year>
        </element-citation>
        <mixed-citation>SIMÃO, A. M. V. et al. Formação de professores em contextos colaborativos; Um projecto de investigação em curso. <bold>Sísifo - Revista de Ciências da Educação</bold>, Americana, v. 8, p. 61-74, 2009.</mixed-citation>
      </ref>
      <ref id="B20">
        <element-citation publication-type="journal">
          <person-group person-group-type="author">
            <name>
              <surname>SHULMAN</surname>
              <given-names>L.</given-names>
            </name>
          </person-group>
          <article-title>Those who understand: the knowledge growth in teaching</article-title>
          <source>Educational Researcher</source>
          <comment>Washington</comment>
          <volume>15</volume>
          <issue>2</issue>
          <fpage>4</fpage>
          <lpage>14</lpage>
          <month>02</month>
          <year>1986</year>
        </element-citation>
        <mixed-citation>SHULMAN, L. Those who understand: the knowledge growth in teaching. <bold>Educational Researcher</bold>, Washington, v. 15, n. 2, p. 4-14, feb. 1986.</mixed-citation>
      </ref>
      <ref id="B21">
        <element-citation publication-type="journal">
          <person-group person-group-type="author">
            <name>
              <surname>STYLIANIDES</surname>
              <given-names>A. J.</given-names>
            </name>
          </person-group>
          <article-title>Proof and Proving in School Mathematics</article-title>
          <source>Journal for Research in Mathematics Education</source>
          <comment>Reston</comment>
          <volume>38</volume>
          <issue>3</issue>
          <fpage>289</fpage>
          <lpage>321</lpage>
          <year>2007</year>
        </element-citation>
        <mixed-citation>STYLIANIDES, A. J. Proof and Proving in School Mathematics. <bold>Journal for Research in Mathematics Education</bold>, Reston, v. 38, n. 3, p. 289-321, 2007.</mixed-citation>
      </ref>
      <ref id="B22">
        <element-citation publication-type="book">
          <person-group person-group-type="author">
            <name>
              <surname>TORRE</surname>
              <given-names>S. de La.</given-names>
            </name>
          </person-group>
          <source><bold>Aprender com os erros</bold>: o erro como estratégia de mudança</source>
          <publisher-loc>Porto Alegre</publisher-loc>
          <publisher-name>Artmed</publisher-name>
          <year>2007</year>
        </element-citation>
        <mixed-citation>TORRE, S. de La. <bold>Aprender com os erros</bold>: o erro como estratégia de mudança. Porto Alegre: Artmed, 2007.</mixed-citation>
      </ref>
      <ref id="B23">
        <element-citation publication-type="journal">
          <person-group person-group-type="author">
            <name>
              <surname>ZAKARIA</surname>
              <given-names>E.</given-names>
            </name>
            <name>
              <surname>MAAT</surname>
              <given-names>S. M. B.</given-names>
            </name>
          </person-group>
          <article-title>An exploration of mathematics teachers' reflection on their teaching practices</article-title>
          <source>Asian Social Science</source>
          <comment>Ontario</comment>
          <volume>6</volume>
          <issue>5</issue>
          <fpage>147</fpage>
          <lpage>152</lpage>
          <year>2010</year>
        </element-citation>
        <mixed-citation>ZAKARIA, E.; MAAT, S. M. B. An exploration of mathematics teachers' reflection on their teaching practices. <bold>Asian Social Science</bold>, Ontario, v. 6, n. 5, p. 147-152, 2010.</mixed-citation>
      </ref>
    </ref-list>
  </back>
</article>
```

### Recurso não encontrado

`Status: 404 Not Found`