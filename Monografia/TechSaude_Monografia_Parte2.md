CENTRO PAULA SOUZA
FACULDADE DE TECNOLOGIA DE BARUERI
CURSO SUPERIOR DE TECNOLOGIA EM GESTÃO DA TECNOLOGIA DA INFORMAÇÃO

JOSE EDUARDO DE ARAUJO TORRES  
KAIO VIANA DE ARAUJO CAMPOS  
MURILO BRUNELO NERI  
STEPHANIE FERREIRA DOS SANTOS  
THIAGO DA SILVA RODRIGUES

# TECHSAÚDE: APLICAÇÃO DE INCLUSÃO E SUPORTE A PESSOAS DA TERCEIRA IDADE

Monografia – Parte 2

BARUERI
2026

---

JOSE EDUARDO DE ARAUJO TORRES  
KAIO VIANA DE ARAUJO CAMPOS  
MURILO BRUNELO NERI  
STEPHANIE FERREIRA DOS SANTOS  
THIAGO DA SILVA RODRIGUES

# TECHSAÚDE: APLICAÇÃO DE INCLUSÃO E SUPORTE A PESSOAS DA TERCEIRA IDADE

*Monografia apresentada à Faculdade de Tecnologia de Barueri, do Centro Paula Souza, como parte das Atividades de Aprendizagem por Projeto (AAP4) do Curso Superior de Tecnologia em Gestão da Tecnologia da Informação, referente ao desenvolvimento da parte final do projeto da equipe Gestão de Elite, com o software em funcionamento e a documentação colocada em prática.*

Orientador: Prof. Vander Elme

BARUERI
2026

---

## RESUMO

Este trabalho acadêmico analisa a dificuldade das pessoas da terceira idade no âmbito digital, partindo do pressuposto de que esse grupo é cada vez maior e de que frequentemente necessita de algum tipo de suporte familiar para realizar suas tarefas, desde adicionar um alarme até efetuar um pagamento pelo celular. O objetivo geral deste estudo é facilitar, ensinar e dar suporte aos idosos, para que tenham cada vez mais autonomia para realizar suas tarefas sem a necessidade de um terceiro para auxiliá-los, buscando identificar suas necessidades e fragilidades. A metodologia adotada consistiu em reuniões e validação com profissionais da área da saúde e de cuidados com idosos, bem como em pesquisas realizadas com integrantes desse grupo, com o uso de livros, artigos e pesquisas realizadas em sites e casas de repouso no período de 20/01/2026 a 25/11/2026. Os resultados obtidos demonstram que o grupo selecionado é, de certa forma, carente desse tipo de cuidado e mais propenso a realizar tarefas de forma errada, cair em golpes ou até mesmo deixar de realizá-las, revelando uma correlação direta entre seus afazeres diários e o uso constante da tecnologia. Na segunda parte, apresenta-se o software implementado por meio de seu Manual de Uso. Conclui-se que esse é um mercado amplo e em expansão e que, embora já existam ferramentas similares, nenhuma integra as necessidades dos idosos, o que reforça a necessidade de incluí-los nos meios digitais e de promover sua independência. O estudo contribui para as áreas de tecnologia da informação e saúde, com ênfase em gerontologia, ao oferecer uma nova perspectiva sobre a inclusão dos idosos nos meios digitais.

**Palavras-chave:** Inclusão digital. Terceira idade. Acessibilidade. Saúde. Aplicativo.

---

## ABSTRACT

This academic work analyzes the difficulties faced by elderly people in the digital realm, based on the premise that this group is increasingly larger and often needs some type of family support to perform their tasks, from setting an alarm to making a payment via mobile phone. The overall objective of this study is to facilitate, teach, and support the elderly so that they increasingly have the autonomy to perform their tasks without needing assistance from a third party, seeking to identify their needs and weaknesses. The methodology adopted consisted of meetings and validation by professionals in the field of health and elderly care, as well as research conducted with members of this group, using books, articles, and research carried out on websites and in nursing homes between January 20, 2026, and November 25, 2026. The results obtained demonstrate that the selected group, in a way, lacks this type of care and is more prone to making mistakes, falling victim to scams, or even failing to do things, revealing a direct correlation between their daily activities and the constant use of technology. In the second part, the implemented software is presented through its User Manual. It is concluded that this is a very large and expanding market and that, although similar tools already exist, none integrates the needs of the elderly, reinforcing the need to include them in digital environments and promote their independence. The study contributes to the fields of information technology and health, with an emphasis on gerontology, by offering a new perspective on the inclusion of the elderly in digital environments.

**Keywords:** Digital inclusion. Elderly. Accessibility. Health. Application.

---

## LISTA DE FIGURAS

| | |
|---|---|
| Figura 1 – Diagrama de casos de uso do TechSaúde | 17 |
| Figura 2 – Diagrama de classes do TechSaúde | 18 |
| Figura 3 – Diagrama de objetos do TechSaúde | 18 |
| Figura 4 – Diagrama de sequência do UC01 – Login no Aplicativo | 19 |
| Figura 5 – Diagrama de máquina de estados do usuário | 20 |
| Figura 6 – Diagrama de atividades do TechSaúde | 21 |
| Figura 7 – Diagrama de componentes do TechSaúde | 22 |
| Figura 8 – Diagrama de implantação do TechSaúde | 23 |
| Figura 9 – DFD de nível 0 do TechSaúde | 26 |
| Figura 10 – DFD de nível 1 do TechSaúde | 27 |
| Figura 11 – Diagrama de entidade-relacionamento (DER) do TechSaúde | 28 |
| Figura 12 – Interface da função de localização de hospitais próximos | 31 |
| Figura 13 – Interface da função de minijogos | 32 |
| Figura 14 – Interface da função Botão de Emergência | 32 |
| Figura 15 – Telas de acesso, tela inicial e calendário do TechSaúde | 34 |
| Figura 16 – Telas de hospitais próximos, emergência e configurações | 36 |

## LISTA DE QUADROS

| | |
|---|---|
| Quadro 1 – Requisitos funcionais do TechSaúde | 13 |
| Quadro 2 – Requisitos não funcionais do TechSaúde | 14 |
| Quadro 3 – Requisitos de negócio do TechSaúde | 15 |
| Quadro 4 – Relação dos casos de uso do TechSaúde | 24 |
| Quadro 5 – Funcionalidades do manual e requisitos atendidos | 37 |

## SUMÁRIO

1 INTRODUÇÃO — 8  
2 DESENVOLVIMENTO — 10  
 2.1 Problema identificado – metodologia de George Polya — 10  
 2.2 Análise do problema – compreender o problema — 10  
 2.3 Planejar uma solução (modelagem e projeto de software) — 11  
 2.4 Solução pensada — 12  
3 REQUISITOS — 13  
 3.1 Requisitos funcionais — 13  
 3.2 Requisitos não funcionais — 14  
 3.3 Requisitos de negócio — 15  
4 DIAGRAMAS EM UML — 16  
 4.1 Diagrama de casos de uso — 16  
 4.2 Diagrama de classes — 17  
 4.3 Diagrama de objetos — 18  
 4.4 Diagrama de sequência — 19  
 4.5 Diagrama de máquina de estados — 19  
 4.6 Diagrama de atividades — 20  
 4.7 Diagrama de componentes — 21  
 4.8 Diagrama de implantação — 22  
5 CASOS DE USO — 24  
6 BANCO DE DADOS — 26  
 6.1 Diagrama de fluxo de dados (DFD) — 26  
 6.2 Diagrama de entidade-relacionamento (DER) — 27  
7 METODOLOGIAS — 29  
8 INTERFACES GRÁFICAS — 31  
9 MANUAL DE USO DO TECHSAÚDE — 33  
 9.1 Acesso e navegação — 33  
 9.2 Cadastro e autenticação — 34  
 9.3 Rotina de saúde — 35  
 9.4 Hospitais próximos e emergência — 35  
 9.5 Comando de voz, dicas, jogos e configurações — 36  
 9.6 Relação entre o manual e os requisitos — 37  
10 CONSIDERAÇÕES FINAIS — 38  
REFERÊNCIAS — 39

---

## 1 INTRODUÇÃO

O avanço constante das tecnologias de informação e comunicação tem transformado a dinâmica da vida cotidiana, exigindo que indivíduos de todas as idades se adaptem a novas ferramentas digitais para realizar uma série de tarefas, desde as mais básicas até algumas que exigem certo grau de complexidade. No entanto, pode-se notar que a inclusão digital ainda é um desafio para a terceira idade, parcela da população que enfrenta barreiras devido à falta de familiaridade, segurança e prática com dispositivos móveis. O projeto TechSaúde surge como uma resposta tecnológica para mitigar essa exclusão, propondo uma interface que acolhe e auxilia o idoso no meio digital.

Muitos idosos possuem dificuldades em extrair os benefícios que a tecnologia pode trazer para o seu dia a dia, dependendo constantemente de terceiros para realizar funções simples, como solicitar transporte por aplicativo ou efetuar transações bancárias. Essa escassez de autonomia tecnológica entre as pessoas da terceira idade evidencia a necessidade de ferramentas projetadas com o intuito de suprir e auxiliar suas limitações e garantir maior segurança no uso, em suas atividades rotineiras.

O desenvolvimento do aplicativo TechSaúde justifica-se pela importância de promover a independência do usuário idoso. Ao oferecer funcionalidades que organizam a rotina de saúde e ensinam o manuseio de ferramentas digitais comuns, o projeto não apenas facilita o cotidiano do usuário, mas também contribui para seu bem-estar particular e social. O uso da tecnologia, nesse contexto, deixa de ser um obstáculo para se tornar um suporte essencial.

O objetivo deste projeto consiste no desenvolvimento de um aplicativo voltado à inclusão digital da terceira idade, que visa promover a autonomia e a organização das rotinas de saúde dos usuários e diminuir sua dependência no uso de novas tecnologias. A solução busca integrar funcionalidades que abrangem desde o gerenciamento automatizado de medicamentos e consultas até a oferta de tutoriais interativos para tarefas cotidianas, suporte por geolocalização para busca de serviços essenciais e recursos de estímulo cognitivo, garantindo sempre a segurança do idoso por meio de um sistema de emergência acessível e intuitivo.

Este trabalho está organizado em duas partes. A primeira apresenta o problema, a análise, os requisitos, a modelagem em UML, o banco de dados, as metodologias e as interfaces gráficas do projeto. A segunda, desenvolvida na AAP4, apresenta o software em funcionamento por meio de seu Manual de Uso.

O objetivo geral do trabalho tem sido colocar em prática todo o conhecimento adquirido durante o curso, com a orientação dos professores, para enriquecer ainda mais as capacidades da equipe e desenvolver competências e habilidades, trabalhando em conjunto no desenvolvimento do projeto.

O projeto visa incluir os idosos e as pessoas da terceira idade no mundo tecnológico, visto que, no dia a dia, eles não são muito adeptos e usam pouco a tecnologia, muitas vezes por não conhecerem os benefícios que a tecnologia da informação pode lhes proporcionar ou por não terem acesso ou treinamento. Com um aplicativo intuitivo e com funções pensadas para ser de grande ajuda no cotidiano desse público, busca-se levar a praticidade e os benefícios da tecnologia e da informação para a vida dessas pessoas, promovendo conhecimento e afinidade com o mundo tecnológico e trazendo-as para mais perto do mundo moderno.

## 2 DESENVOLVIMENTO

Nesta seção, apresenta-se o problema identificado inicialmente no projeto, sua análise e o planejamento da solução, conduzidos segundo as etapas de resolução de problemas propostas por Polya (1995).

### 2.1 Problema identificado – metodologia de George Polya

Quando a atividade foi proposta, a equipe buscou um problema que pudesse ser solucionado por meio da tecnologia. Um dos integrantes possui uma parente que cuida de idosos e relatou que o uso da tecnologia é muito escasso entre as pessoas da terceira idade: muitas não conseguem realizar funções básicas e comuns do dia a dia e não sabem extrair a ajuda que a tecnologia pode trazer para o cotidiano. Por exemplo, a avó de um dos integrantes do grupo constantemente pede para alguém solicitar um carro de aplicativo ou realizar uma transação bancária, justamente por não ter conhecimento, segurança, prática e afinidade com o próprio celular, suas funções e tecnologias, além de ter dificuldades em acessar o calendário, anotar seus compromissos e lembrar de receitas e remédios.

### 2.2 Análise do problema – compreender o problema

A compreensão do problema, correspondente às etapas de comunicação e análise, foi orientada pelas seguintes questões:

a) Quem tem interesse na solução? Quem são os envolvidos? Idosos, familiares, cuidadores e profissionais de saúde;

b) Quais são as incógnitas? Quais dados, funções e recursos são necessários? Como desenvolver uma interface acessível para idosos. Para isso, são necessários dados do perfil do usuário e funcionalidades como histórico de consultas, localização de hospitais, minijogos e tutoriais em vídeo;

c) O problema pode ser compartimentalizado? Sim. O aplicativo foi dividido em módulos: Tela Inicial, Histórico de Consultas, Localizar Hospitais, Minijogos e Tutoriais em Vídeo;

d) O problema pode ser representado graficamente? Sim. Dados do IBGE comprovam o crescimento da população idosa no Brasil e pesquisas indicam baixa inclusão digital nesse grupo, evidenciando numericamente que o problema existe.

### 2.3 Planejar uma solução (modelagem e projeto de software)

Durante a disciplina de Modelagem e Projeto de Software, as questões a seguir ajudaram a compreender melhor a ideia e a planejar a solução:

a) Você já viu problemas semelhantes anteriormente? Existem padrões reconhecíveis em uma possível solução? Existe algum software que implemente os dados, as funções e as características necessárias? Sim. Aplicativos como Meu Doutor, Doctoralia e SUS Digital já implementam funcionalidades semelhantes, como agendamento de consultas e localização de unidades de saúde, servindo de referência para o TechSaúde;

b) Algum problema semelhante já foi resolvido? Em caso positivo, existem elementos da solução que podem ser reutilizados? Sim. Práticas de acessibilidade como fontes grandes, alto contraste e ícones intuitivos já são consolidadas e foram incorporadas ao projeto;

c) É possível definir subproblemas? Em caso positivo, existem soluções aparentes e imediatas para eles? Sim. Cada módulo resolve um subproblema específico — dificuldade de agendar consultas, de localizar hospitais e necessidade de estimulação cognitiva —, cada um com uma solução direta dentro do aplicativo;

d) É possível representar uma solução de maneira que conduza a uma implementação efetiva? É possível criar um modelo de projeto? Sim. É possível representar a solução por meio de fluxogramas, protótipos de tela e diagramas que guiam o desenvolvimento do TechSaúde de forma organizada e efetiva.

### 2.4 Solução pensada

Como solução, a equipe pensou em criar uma forma de acolher os idosos no meio tecnológico, ainda que com funções básicas para o dia a dia, oferecendo ajuda na palma da mão, sem a necessidade de procurar alguém por perto, e tornando o usuário da terceira idade mais independente. Para isso, foi concebido um aplicativo com diversas funções que podem ajudá-lo no dia a dia, como tutoriais, videoaulas e recursos de acessibilidade, auxiliando o idoso em suas atividades cotidianas. Com isso, os idosos ganhariam mais afinidade com a tecnologia, prática e facilidade para seu dia a dia, usufruindo de como a tecnologia pode ser útil.

Ao longo deste trabalho, são apresentadas as partes pensadas, as funções desmembradas, a forma como elas ajudam o idoso, a parte visual imaginada para o desenvolvimento e os diagramas em UML que permitem melhor visualização do projeto, entre outros elementos.

## 3 REQUISITOS

Com o problema identificado, estudado, desmembrado e bem compreendido, e com uma ideia inicial de solução, um dos primeiros passos na fase de comunicação é o levantamento de requisitos funcionais, não funcionais e de negócio, buscando maior compreensão da ideia e do desenvolvimento da solução imaginada.

Um requisito nada mais é do que uma característica do sistema ou a descrição de algo que o sistema é capaz de realizar para atingir os seus objetivos (PFLEEGER, 2004). A compreensão completa dos requisitos de um software é fundamental para um desenvolvimento bem-sucedido. Os requisitos classificam-se em:

a) Requisitos funcionais (RF): descrevem as funções, serviços e recursos que o software deve fornecer, incluindo como ele deve reagir a entradas específicas e como deve se comportar em determinadas situações;

b) Requisitos não funcionais (RNF): descrevem as características do software que não estão diretamente relacionadas às suas funções, como desempenho, segurança, usabilidade, escalabilidade e manutenibilidade;

c) Requisitos de negócio (RN): descrevem as características específicas do domínio do problema (negócio) que o software está resolvendo, incluindo regras de negócio, políticas, regulamentos e limitações técnicas.

### 3.1 Requisitos funcionais

O Quadro 1 apresenta os requisitos funcionais levantados para o TechSaúde.

**Quadro 1 – Requisitos funcionais do TechSaúde**

| Código | Descrição |
|---|---|
| RF001 | O Sistema deve permitir a realização de cadastro para novos usuários. |
| RF002 | O Sistema deve permitir que o usuário efetue login no aplicativo. |
| RF003 | O Sistema deve possibilitar que o usuário consiga redefinir sua senha, através de uma mensagem enviada a seu e-mail. |
| RF004 | O Sistema deve conter um calendário integrado pelo sistema operacional local. |
| RF005 | O Sistema deve conter uma função de lembrete de eventos/consultas/medicamentos podendo ser configurado pelo usuário. |
| RF006 | O Sistema deve conter um espaço para administrar as consultas do usuário. |
| RF007 | O Sistema deve conter uma função de acessibilidade para comando por voz quando o usuário necessitar. |
| RF008 | O Sistema deve exibir tutoriais de atividades cotidianas para o usuário acessar quando necessário. |
| RF009 | O Sistema deve conter Mini Jogo Caça-Palavras para incentivar o raciocínio do usuário. |
| RF010 | O Sistema deve conter Mini Jogo da Memória integrado para auxílio cognitivo e prática de memória. |
| RF011 | O Sistema deve apresentar a localização dos hospitais mais próximos. |
| RF012 | O Sistema deve exibir um botão de emergência em todas as interfaces para acionamento fácil. |
| RF013 | O Sistema deve conter a possibilidade de customizar configurações de usuário e do aplicativo. |
| RF014 | O Sistema deve permitir que o usuário efetue uma ligação para solicitar ajuda/suporte dentro do aplicativo. |
| RF015 | O Sistema deve permitir que o usuário altere a senha quando quiser. |
| RF016 | O Sistema deve obter, para utilizar dentro do aplicativo, a informação de data e hora atual do sistema operacional. |
| RF017 | O Sistema deve apresentar dentro do aplicativo a versão instalada atualmente com suas devidas novidades e atualizações. |
| RF018 | O Sistema deve realizar autenticação facial e do documento do usuário. |
| RF019 | O Sistema deve coletar informações de como o usuário está diariamente no primeiro acesso. |
| RF020 | O Sistema deve gerar relatórios com base nas informações coletadas diariamente. |

*Fonte: Equipe TechSaúde (2026).*

### 3.2 Requisitos não funcionais

O Quadro 2 apresenta os requisitos não funcionais definidos para o sistema.

**Quadro 2 – Requisitos não funcionais do TechSaúde**

| Código | Descrição |
|---|---|
| RNF001.01 | O Sistema deve permitir que um usuário iniciante conclua o cadastro em até 3 minutos, sem necessidade de treinamento, alcançando taxa mínima de 90% de sucesso nos testes de usabilidade. |
| RNF002 | O Sistema deve ser compatível com Android e iOS nas suas últimas 5 versões definitivas. |
| RNF003 | O Sistema deve garantir 0% de vazamento de dados e incidentes críticos de acordo com a LGPD (Lei nº 13.709/2018). |
| RNF004 | O Sistema deve suportar um aumento de 100% no número de usuários ativos sem degradação perceptível de desempenho, mantendo tempo de resposta médio ≤ 3 segundos. |
| RNF005.02 | O Sistema deve validar os dados inseridos para login e retornar confirmação ou dados inválidos em tempo ≤ 4 segundos. |
| RNF006 | O Sistema não pode ficar inativo por mais de 10 minutos durante as 24 horas diárias. |
| RNF007 | O Sistema deve realizar backups diários, semanais e mensais, preservando os dados dos usuários e seus históricos de acordo com as funcionalidades do aplicativo. |
| RNF008 | O Sistema rodando em segundo plano não pode comprometer o desempenho do celular do usuário, consumindo apenas o necessário para gerenciar os alarmes e lembretes, aproximadamente 5% da memória RAM do aparelho. |
| RNF009 | O Sistema deve ser capaz de ter bugs identificados e corrigidos em até 48 horas, e as novas versões corrigidas devem ser disponibilizadas em até 1 hora. |
| RNF010 | O Sistema não deve ultrapassar 1 GB de espaço no armazenamento interno. |
| RNF011 | O Sistema deve habilitar um "olho mágico" para visualização e ocultação de senhas ao digitar. |
| RNF012.18.1 | O Sistema deve garantir a privacidade dos dados do usuário durante a autenticação. |
| RNF013.18.2 | O Sistema deve retornar uma resposta da autenticação positiva ou negativa em menos de 5 minutos. |
| RNF014.20 | O Sistema deve gerar relatórios a cada 30 dias e um dia antes de cada consulta com base nas informações coletadas diariamente. |

*Fonte: Equipe TechSaúde (2026).*

### 3.3 Requisitos de negócio

O Quadro 3 apresenta as regras de negócio que restringem o funcionamento do sistema.

**Quadro 3 – Requisitos de negócio do TechSaúde**

| Código | Descrição |
|---|---|
| RN001 | Alterações de senha só podem ser efetuadas em cadastros com mais de 30 dias de uso. |
| RN002 | Remédios controlados e de tarja preta só podem ser programados nos alarmes com prescrição médica. |
| RN003 | Os hospitais próximos exibidos no aplicativo só podem ser considerados se tiverem mais de 6 meses de atuação. |
| RN004 | Os médicos responsáveis registrados nas consultas precisam ter CRM ativo. |
| RN005 | Os cadastros só podem ser concluídos se o CPF for válido. |
| RN006.18 | O Sistema deve exigir autenticação de idade do usuário, em conformidade com a Lei nº 15.211/2025 (Estatuto Digital da Criança e do Adolescente, conhecida como Lei Felca). |

*Fonte: Equipe TechSaúde (2026).*

## 4 DIAGRAMAS EM UML

Durante o desenvolvimento de um projeto de software, a modelagem é extremamente importante, pois é responsável por representar o sistema, ou parte dele, por meio de abstrações: diagramas, textos estruturados, protótipos, linguagens específicas de domínio e contratos. Trata-se do processo de representar, por meio de abstrações precisas, a estrutura, o comportamento e as restrições de um sistema antes e durante sua implementação. É nesse momento que as ideias começam a tomar forma e a ser visualizadas e, no desenvolvimento de software, utiliza-se a UML – Unified Modeling Language (Linguagem de Modelagem Unificada) para representar visualmente o projeto por meio de diagramas.

A UML é uma linguagem visual utilizada para modelar software baseado no paradigma de orientação a objetos e serve para auxiliar os engenheiros de software a definir as características do sistema, como seus requisitos, seu comportamento, sua estrutura lógica, a dinâmica de seus processos e até mesmo suas necessidades físicas em relação ao equipamento sobre o qual o sistema deverá ser implantado. Entre os principais diagramas utilizados estão os de casos de uso, classes, objetos, sequência, máquina de estados, atividades, componentes e implantação, apresentados a seguir.

### 4.1 Diagrama de casos de uso

O diagrama de casos de uso tem o objetivo de auxiliar a comunicação entre os analistas e o cliente e deve descrever um cenário que mostra as funcionalidades do sistema do ponto de vista do usuário. No TechSaúde, os atores principais são o Idoso, os Cuidadores e os Administradores do Aplicativo, cada um interagindo com os módulos de acordo com seu perfil e nível de acesso, conforme a Figura 1.

> **[Figura 1 – Diagrama de casos de uso do TechSaúde]**
> *Fonte: Equipe TechSaúde (2026).*

### 4.2 Diagrama de classes

Um dos diagramas mais importantes da UML, o diagrama de classes tem como principal enfoque permitir a visualização das classes que comporão o sistema, com seus respectivos atributos e métodos, bem como demonstrar como as classes se relacionam, complementam e transmitem informações entre si. No TechSaúde, as classes principais mapeadas incluem Usuário, ContatoEmergência, SuporteTecnico, AutenticacaoDocumento, RelatorioSaúde, CalendarioConsultas, Comandos, AlarmeMedicamento, LocalizacaoHospitais, Minijogos, BotaoEmergencia, Tutorial, Consulta, Receita, Hospital, Jogo, Notificacoes e TutorialVideo (Figura 2).

> **[Figura 2 – Diagrama de classes do TechSaúde]**
> *Fonte: Equipe TechSaúde (2026).*

### 4.3 Diagrama de objetos

O diagrama de objetos está associado ao diagrama de classes, sendo praticamente um complemento dele e bastante dependente deste. Ele fornece uma visão dos valores armazenados pelos objetos de um diagrama de classes em um determinado momento da execução de um processo de software, como mostra a Figura 3.

> **[Figura 3 – Diagrama de objetos do TechSaúde]**
> *Fonte: Equipe TechSaúde (2026).*

### 4.4 Diagrama de sequência

O diagrama de sequência é um diagrama comportamental que se preocupa com a ordem temporal em que as mensagens são trocadas entre os objetos envolvidos em determinado processo. Em geral, baseia-se em um caso de uso definido pelo diagrama de casos de uso e apoia-se no diagrama de classes para determinar os objetos das classes envolvidas. Esse diagrama costuma identificar o evento gerador do processo modelado, bem como o ator responsável por esse evento, e determinar como o processo deve se desenrolar e ser concluído por meio da chamada de métodos disparados por mensagens enviadas entre os objetos. No TechSaúde, foi elaborado o diagrama de sequência do UC01 – Login no Aplicativo, contemplando os requisitos RF002, RNF005.02 e RNF003 (Figura 4).

> **[Figura 4 – Diagrama de sequência do UC01 – Login no Aplicativo]**
> *Fonte: Equipe TechSaúde (2026).*

### 4.5 Diagrama de máquina de estados

O diagrama de máquina de estados demonstra o comportamento de um elemento por meio de um conjunto finito de transições de estado. Pode ser utilizado para expressar o comportamento de uma parte do sistema, quando é chamado de máquina de estados comportamental, ou o protocolo de uso de parte de um sistema, quando identifica uma máquina de estados de protocolo. No TechSaúde, o diagrama modela o ciclo de vida do usuário: estados Não Cadastrado, Cadastrado, Autenticado, Sessão Ativa, Sessão Expirada, Bloqueado e Desconectado, com suas respectivas transições e guardas (Figura 5).

> **[Figura 5 – Diagrama de máquina de estados do usuário]**
> *Fonte: Equipe TechSaúde (2026).*

### 4.6 Diagrama de atividades

O diagrama de atividades preocupa-se em descrever os passos a serem percorridos para a conclusão de uma atividade específica, que pode ser representada por um método com certo grau de complexidade, um algoritmo ou mesmo um processo completo, concentrando-se na representação do fluxo de controle e de objetos. No TechSaúde, o diagrama descreve o fluxo completo desde a identificação do usuário, passando pela validação de cadastro, autenticação, sessão ativa, ativação e finalização de funcionalidades, até o logout e o encerramento da sessão (Figura 6).

> **[Figura 6 – Diagrama de atividades do TechSaúde]**
> *Fonte: Equipe TechSaúde (2026).*

### 4.7 Diagrama de componentes

O diagrama de componentes identifica os componentes que fazem parte de um sistema, de um subsistema ou mesmo os componentes ou classes internas de um componente individual. Um componente pode representar tanto um componente lógico quanto um componente físico, como arquivos de código-fonte, arquivos de ajuda, bibliotecas e arquivos executáveis. No TechSaúde, o diagrama mapeia as telas, os módulos funcionais, os componentes técnicos e os serviços externos — incluindo o Banco de Dados Local, o Sistema de Notificações e Alarmes, as APIs externas (e-mail, mapas/GPS e serviço de vídeo/CDN) e o Sistema de Emergência — e suas dependências (Figura 7).

> **[Figura 7 – Diagrama de componentes do TechSaúde]**
> *Fonte: Equipe TechSaúde (2026).*

### 4.8 Diagrama de implantação

O diagrama de implantação determina as necessidades de hardware do sistema, como servidores, estações, topologias e protocolos de comunicação, ou seja, todo o aparato físico sobre o qual o sistema deverá ser executado. Esse diagrama permite demonstrar também como se dará a distribuição dos módulos do sistema, quando estes forem executados em mais de um servidor. No TechSaúde, a arquitetura de implantação contempla nós que se comunicam via TCP/IP: o Dispositivo Mobile (interface da aplicação e APIs locais), o Servidor de Firewall (Eduardo – certificado SSL/TLS), o Servidor de Comunicação Interna (Thiago), o Servidor de Aplicação (Stephanie – com todos os módulos funcionais) e o Servidor de Banco de Dados (Kaio – SGBD com armazenamento dos dados de consultas, login/cadastro, ajustes e contatos de emergência), conforme a Figura 8.

> **[Figura 8 – Diagrama de implantação do TechSaúde]**
> *Fonte: Equipe TechSaúde (2026).*

## 5 CASOS DE USO

Os casos de uso constituem um dos principais artefatos da modelagem de requisitos na Engenharia de Software, sendo amplamente utilizados para descrever as interações entre os atores envolvidos e o sistema em desenvolvimento. No projeto TechSaúde, a especificação dos casos de uso foi elaborada com base nos requisitos funcionais e não funcionais levantados junto ao público-alvo, tendo como premissa central a acessibilidade e a inclusão digital de usuários idosos.

Cada funcionalidade do aplicativo — alarme de medicamentos, gerenciamento de consultas, tutoriais, minijogos, suporte técnico e emergência — foi documentada por meio de casos de uso individuais, identificados sequencialmente e organizados de acordo com os módulos do sistema.

As relações de inclusão e extensão entre os casos de uso (Figura 1) refletem a modularidade e a reutilização de comportamentos ao longo das diferentes telas do aplicativo. O Quadro 4 apresenta uma visão consolidada dos casos de uso documentados no projeto, contendo o identificador, o nome, o ator principal e os requisitos funcionais relacionados a cada funcionalidade.

**Quadro 4 – Relação dos casos de uso do TechSaúde**

| ID | Caso de uso | Ator principal | Requisitos |
|---|---|---|---|
| UC01 | Login | Idoso | RF002 |
| UC02 | Cadastro | Idoso | RF001 |
| UC07 | Gerenciar Lembrete de Consultas | Idoso | RF005 |
| UC08 | Definir Alarme de Medicamentos | Usuário (Idoso) | RF005 |
| UC09 | Gerenciar Consultas | Usuário (Idoso) | RF004, RF005, RF006, RF016 |
| UC10 | Visualizar Histórico de Consultas | Usuário (Idoso) | RF006 |
| UC12 | Acionar Botão de Emergência | Idoso | RF012 |
| UC13 | Gerenciar Ajustes | Idoso | RF013 |
| UC14 | Alterar Dados Pessoais | Idoso | RF001 |
| UC15 | Suporte | Idoso | RF014 |
| UC16 | Atender Ligações de Suporte | Suporte | RF014 |
| UC17 | Acessar Tutoriais Intuitivos | Idoso | RF008 |
| UC18 | Acessar Mini Jogos Cognitivos | Idoso | RF009, RF010 |
| UC19 | Formulário Pop-Up | Idoso | RF019 |

*Fonte: Equipe TechSaúde (2026).*

A documentação individual de cada caso de uso foi estruturada conforme o modelo padrão adotado pela equipe de desenvolvimento do TechSaúde, contendo: nome, classificação, controle de versão, atores envolvidos, pré e pós-condições, requisitos relacionados, telas envolvidas, tratativas de erro, cenário principal com as ações dos atores e as respostas do sistema, restrições e validações e cenários alternativos. Os documentos completos de especificação de cada caso de uso foram produzidos pela equipe e não são reproduzidos aqui, em razão do limite de páginas.

## 6 BANCO DE DADOS

Esta seção apresenta os artefatos de dados produzidos ao longo das AAPs, que orientaram a construção do banco de dados do TechSaúde.

### 6.1 Diagrama de fluxo de dados (DFD)

Durante a AAP1, orientada pelo professor Jayr Figueiredo, foi confeccionado o DFD inicial do projeto, para melhor compreensão do fluxo de dados que o sistema conteria e utilizaria. Um Diagrama de Fluxo de Dados ilustra como as informações se movimentam dentro de um sistema ou processo, mapeando as entradas, as saídas, as transformações (processos) e os locais de armazenamento, como arquivos ou bancos de dados. As Figuras 9 e 10 apresentam, respectivamente, os DFDs de nível 0 e de nível 1.

> **[Figura 9 – DFD de nível 0 do TechSaúde]**
> *Fonte: Equipe TechSaúde (2026).*

> **[Figura 10 – DFD de nível 1 do TechSaúde]**
> *Fonte: Equipe TechSaúde (2026).*

### 6.2 Diagrama de entidade-relacionamento (DER)

Durante a AAP3, de Banco de Dados, foram levantados os tipos de dados que se imaginava utilizar no desenvolvimento do projeto em cada função, tomando o cuidado para que a segurança dos dados sensíveis fosse completamente resguardada, tópico primordial para a conformidade com a Lei Geral de Proteção de Dados Pessoais (BRASIL, 2018), estudada durante o projeto para manter a cautela e transmitir segurança ao usuário.

Com os tipos de dados levantados para cada função do aplicativo, foi confeccionado o DER do projeto, para melhor compreensão e ilustração das interações entre os dados. Um Diagrama de Entidade-Relacionamento é um modelo visual que representa a estrutura de um banco de dados, ilustrando como as informações do mundo real (entidades) se organizam e interagem entre si e mapeando seus detalhes, atributos e conexões antes da implementação técnica do sistema.

Com o DFD e o DER elaborados, cada caso e cada função foram detalhados, descrevendo quais informações utilizariam e de que forma, para que, nas etapas seguintes, o desenvolvimento do banco de dados já estivesse claro. As entidades mapeadas incluem: Usuário, Consulta, Hospital, Jogo, Contato de Emergência, Medicamento, Alarme de Medicamento, Tutorial, Autenticação de Identidade, Relatório de Uso e Formulário Diário, conforme a Figura 11.

> **[Figura 11 – Diagrama de entidade-relacionamento (DER) do TechSaúde]**
> *Fonte: Equipe TechSaúde (2026).*

## 7 METODOLOGIAS

Durante a parte inicial do trabalho, desenvolvida na AAP1 e orientada pelo professor Jayr Figueiredo, foi elaborada a parte burocrática da empresa fictícia Gestão de Elite, com Contrato Social, Plano de Negócios, Plano de Custos e Planejamento Financeiro. Nessa etapa, utilizou-se uma visão metodológica mais empresarial, para entender melhor como funcionam os processos de gestão e administração de uma empresa, com pesquisas junto a empresas da área na região de Barueri e o estudo, em aula, de exemplos de contratos sociais e planos de negócios, a fim de elaborar os documentos do projeto de forma mais rica.

Já durante a AAP2 e a AAP3, com foco em Engenharia de Software e Banco de Dados e orientadas pelo professor Vander Elme, a principal metodologia adotada no desenvolvimento foi a metodologia ágil, descrita a seguir.

A metodologia ágil é uma prática ou técnica de gerenciamento de projetos que visa dar mais flexibilidade e rapidez para que as equipes consigam realizar projetos e concluir tarefas com mais eficiência. O fluxo de trabalho ágil baseia-se em dividir um projeto grande e complexo em partes menores, mais simples e fáceis de visualizar e executar. Em vez de realizar o projeto inteiro de uma só vez, a abordagem ágil sugere que as equipes completem pequenas seções que, somadas, se transformam em grandes projetos.

Com essa metodologia, obteve-se uma entrega mais eficiente e assertiva, com feedback e melhorias contínuas, evitando possíveis retrabalhos e insatisfações, além de boa visibilidade do trabalho por meio da plataforma Trello, utilizada como quadro Kanban.

Foram realizadas diversas sprints, com entregas do trabalho em partes, para melhor fluxo e acompanhamento do desenvolvimento, garantindo qualidade, entrega e cumprimento de prazos. O grupo contou com um Scrum Master para dar mais fluidez aos pontos com gargalos e à comunicação com o professor orientador do projeto.

Na AAP3, além da modelagem do banco de dados, foram concluídas a implementação e a fase de testes do software. Os testes concentraram-se em duas frentes: no banco de dados, hospedado no Supabase, foram simuladas situações de uso para identificar possíveis erros de gravação, consulta e integridade dos dados; nas interfaces, todas as telas do aplicativo foram percorridas e testadas para localizar possíveis bugs e falhas de navegação, que foram corrigidos antes da entrega.

Com o software finalizado e testado, a AAP4 correspondeu à sprint mais curta do projeto, dedicada exclusivamente à documentação: a consolidação desta monografia, com sua padronização segundo as normas da ABNT, e a elaboração do Manual de Uso apresentado na seção 9.

Muito presentes nas empresas de tecnologia, os métodos ágeis permitiram à equipe desenvolver competências e experiências importantes para o mercado de trabalho.

## 8 INTERFACES GRÁFICAS

No desenvolvimento do aplicativo, uma das etapas mais importantes foi a criação da interface visual, responsável por garantir uma experiência de uso simples, intuitiva e acessível. Considerando que o público-alvo inclui pessoas idosas, foram adotados princípios de design voltados à usabilidade, como botões de fácil identificação, textos com boa legibilidade, cores adequadas para facilitar a visualização e navegação simplificada.

A interface gráfica foi projetada para permitir que os usuários encontrem rapidamente as funcionalidades desejadas, reduzindo dificuldades durante a utilização do aplicativo. Além disso, buscou-se manter um padrão visual consistente em todas as telas, proporcionando maior familiaridade e conforto durante o uso. A seguir, apresentam-se as interfaces de algumas das funções disponíveis no projeto.

**Função: Localização de hospitais próximos.** Objetivo: listar as unidades de saúde ou correlatas próximas da localização do usuário, disponibilizando informações pertinentes, como rotas, sites das instituições, distância e horário de atendimento (Figura 12).

> **[Figura 12 – Interface da função de localização de hospitais próximos]**
> *Fonte: Equipe TechSaúde (2026).*

**Função: Minijogos.** Objetivo: disponibilizar dois tipos de minijogos, Caça-Palavras e Jogo da Memória. Essa função tem como base ajudar o usuário a se entreter e a receber estímulos cognitivos. Os jogos contam com três níveis de dificuldade, além de cronometrar o tempo para finalizar e armazenar as partidas anteriores (Figura 13).

> **[Figura 13 – Interface da função de minijogos]**
> *Fonte: Equipe TechSaúde (2026).*

**Função: Botão de Emergência.** Objetivo: disponibilizar um ícone sobreposto em todo o aplicativo que, ao ser acionado, dá ao usuário acesso imediato a números de socorro, como Polícia, Bombeiros e SAMU, e a seus contatos de emergência personalizados, permitindo selecionar pessoas específicas que estarão de prontidão caso ocorra alguma emergência. Ao tocar no botão "LIGAR", o usuário é direcionado ao aplicativo de ligação do celular (Figura 14).

> **[Figura 14 – Interface da função Botão de Emergência]**
> *Fonte: Equipe TechSaúde (2026).*

## 9 MANUAL DE USO DO TECHSAÚDE

Esta seção inicia a segunda parte da monografia e registra o resultado da AAP4, na qual a documentação produzida nas etapas anteriores foi colocada em prática e o TechSaúde passou a funcionar como software. Inicialmente, previa-se nesta etapa um relatório técnico sobre a construção do código; optou-se, porém, por documentar o sistema sob a ótica de quem o utiliza, por meio de um Manual de Uso (EQUIPE TECHSAÚDE, 2026b), considerando que o público-alvo é a pessoa idosa e que a clareza das instruções é parte da própria proposta de inclusão digital.

O manual foi escrito em linguagem simples, com frases curtas, passos numerados e capturas das telas reais do aplicativo, seguindo os mesmos princípios de acessibilidade da interface: letras grandes, botões grandes e poucos passos por tarefa. As subseções a seguir apresentam seu conteúdo e a relação de cada função com os requisitos levantados na primeira parte.

### 9.1 Acesso e navegação

O TechSaúde foi implementado como aplicação web, acessada pelo navegador do celular ou do computador, sem necessidade de instalação, no endereço techsaude-steel.vercel.app (EQUIPE TECHSAÚDE, 2026a). Para encontrá-lo mais rápido, o usuário pode usar a opção "Adicionar à tela inicial" do navegador, que posiciona o ícone do TechSaúde junto aos demais aplicativos.

Três botões aparecem no alto de todas as telas: A, A+ e A++, que deixam a letra normal, maior ou bem maior, escolha guardada para todas as telas; Ajuda, que explica em poucos passos como usar a tela atual; e Emergência, em vermelho, que abre na hora a tela de ligações (RF012). As telas internas têm ainda Voltar e Início.

Após entrar, o usuário chega à tela inicial (Figura 15c), em que cada quadrado grande abre uma função: Alarme de Medicamento, Lembrete de Consultas, Calendário de Saúde, Hospitais e Unidades de Saúde, Comando de Voz, Dicas Úteis, Mini Jogos Intuitivos e Configurações. A data e a hora, obtidas do dispositivo (RF016), aparecem sempre no topo, com o botão Emergência à esquerda e Sair à direita.

### 9.2 Cadastro e autenticação

Na primeira tela, o usuário toca em Criar nova conta. O cadastro (RF001) tem três etapas curtas, e uma barra no alto mostra em qual delas ele está:

a) **dados pessoais:** nome, CPF, data de nascimento, telefone, e-mail e senha, com foto e RG opcionais. A senha precisa de pelo menos oito caracteres, com uma letra e um número, e cada regra fica verde quando é cumprida;

b) **endereço:** ao digitar o CEP, rua, bairro e cidade aparecem sozinhos; o endereço serve para achar hospitais perto de casa;

c) **contatos de emergência:** até três pessoas de confiança (nome, parentesco e telefone), seguidas do aceite dos Termos de Uso.

Se algum campo estiver errado, o aviso aparece logo abaixo dele, em palavras simples. Para entrar (RF002, Figura 15a), o usuário digita o CPF ou o e-mail e a senha; o botão com o olho mostra o que foi digitado (RNF011). A conexão dura até 90 dias no mesmo aparelho e, após cinco senhas erradas, o acesso fica bloqueado por 15 minutos, comportamento coerente com os estados Bloqueado e Sessão Expirada da Figura 5.

Em Recuperar a Senha (RF003, Figura 15b), o usuário informa o e-mail do cadastro e recebe um código de seis números, válido por 15 minutos, com o qual cria a nova senha. O aplicativo mostra para qual e-mail enviou o código, permite corrigi-lo e orienta a procurar na caixa de spam caso o código não chegue.

> **[Figura 15 – Telas de acesso, tela inicial e calendário do TechSaúde]**
> a) Entrar b) Código por e-mail c) Tela inicial d) Calendário de Saúde
> *Fonte: Equipe TechSaúde (2026b).*

### 9.3 Rotina de saúde

O Alarme de Medicamento (RF005) avisa com som e mensagem a hora de cada dose. O usuário toca em "+ Adicionar novo alarme", escreve o nome e a dose do remédio — podendo incluir outros no mesmo horário —, escolhe data e horário da primeira dose, o intervalo (de 6 em 6, de 8 em 8 ou de 12 em 12 horas, ou uma vez ao dia) e a duração (por dias, por número de doses ou contínuo) e salva. O aplicativo programa sozinho as próximas doses; no horário, aparece "Hora do remédio!", com as opções "Já tomei, obrigado" e "Adiar 5 minutos", e o próximo remédio fica sempre no alto da tela. Para receber o aviso com o aplicativo fechado, é preciso ativar a notificação no celular e manter o volume ligado.

O Lembrete de Consultas (RF005 e RF006) registra local, especialidade — com a explicação de cada uma, como "Cardiologia (coração)" —, médico, dia e hora, antecedência dos avisos e observações, como "levar exames". Em Minhas Consultas, o usuário vê, altera ou exclui as próximas consultas e consulta as anteriores.

O Calendário de Saúde (RF004, Figura 15d) junta consultas, remédios e outros compromissos, com o dia de hoje e os feriados destacados. Tocar em um dia mostra o que está marcado; "+ Consulta" e "+ Remédio" levam às telas próprias, e "+ Evento" guarda exames, vacinas ou aniversários, com a opção Repetir todo ano.

### 9.4 Hospitais próximos e emergência

A função Hospitais próximos (RF011, Figura 16a) mostra em mapa e em lista hospitais, prontos-socorros e UPAs, postos de saúde e clínicas. O usuário escolhe de onde buscar — Minha casa (endereço do cadastro), Onde estou (localização do celular, mediante permissão) ou Outro CEP —, a distância (2, 5 ou 10 km) e o tipo de unidade. Em cada unidade, Como chegar abre o caminho no Google Maps e Ligar chama a unidade, quando há telefone. Como os dados vêm de uma base pública, o manual orienta a ligar antes de ir.

O botão Emergência (RF012 e RF014, Figura 16b) abre uma tela só com ligações, e cada botão liga com um toque: os números de confiança cadastrados; o SAMU (192), para urgência médica, como mal-estar forte, queda ou falta de ar; a Polícia (190), para roubo, ameaça ou violência; e os Bombeiros (193), para incêndio, resgate ou acidente. No celular, o toque abre o aplicativo de telefone com o número pronto, bastando confirmar a chamada.

### 9.5 Comando de voz, dicas, jogos e configurações

No **Comando de Voz** (RF007), o usuário toca no microfone e fala com calma, e o assistente Téc responde em voz alta. Ele atende a pedidos como "qual é o meu próximo remédio?", "minha próxima consulta", "abrir calendário", "jogar", "que horas são?" e "aumentar letra"; com "adicionar remédio", faz as perguntas e cadastra o alarme; e, ao ouvir "emergência", pede confirmação antes de agir. Dizer "ajuda" lista tudo o que ele sabe fazer, e "cancelar" desiste. O recurso funciona melhor no Chrome, no Edge e no Safari.

**Dicas Úteis** (RF008) tem duas abas: recados curtos de cuidado, como conferir o nome e o valor antes de um PIX e não passar a senha para ninguém, e tutoriais com vídeo e passo a passo. **Mini Jogos** (RF009 e RF010) oferece o Caça-Palavras, com escolha de nível, e o Jogo da Memória, ambos sem tempo limite e sem pontuação, para exercitar a mente sem pressão.

Em **Configurações e Perfil** (RF013 e RF015, Figura 16c), tudo o que se muda é salvo na hora: foto ou avatar (pela câmera, pela galeria ou um avatar pronto), dados pessoais, endereço, até três contatos de emergência e senha. Em Sobre o App ficam o manual, os Termos de Uso, a Privacidade e a versão do aplicativo (RF017).

> **[Figura 16 – Telas de hospitais próximos, emergência e configurações]**
> a) Hospitais próximos b) Emergência c) Configurações e Perfil
> *Fonte: Equipe TechSaúde (2026b).*

O manual termina com dicas de segurança: sair da conta ao usar o aparelho de outra pessoa, não compartilhar a senha, deixar o volume do celular ligado para ouvir os alarmes e lembrar que o aplicativo não substitui o médico — em risco real, deve-se ligar para o SAMU (192). Do ponto de vista técnico, cada conta só enxerga as próprias informações, em consonância com a LGPD (RNF003).

### 9.6 Relação entre o manual e os requisitos

O Quadro 5 relaciona as funcionalidades descritas no manual aos requisitos definidos na primeira parte, evidenciando quais foram contemplados na versão atual do software.

**Quadro 5 – Funcionalidades do manual e requisitos atendidos**

| Funcionalidade descrita no manual | Requisitos atendidos |
|---|---|
| Criar sua conta (cadastro em três etapas) | RF001 |
| Entrar no aplicativo | RF002, RNF011 |
| Esqueci minha senha | RF003 |
| Calendário de Saúde | RF004 |
| Alarme de Medicamento e Lembrete de Consultas | RF005, RF006 |
| Comando de Voz | RF007 |
| Dicas Úteis (tutoriais) | RF008 |
| Mini Jogos (Caça-Palavras e Jogo da Memória) | RF009, RF010 |
| Hospitais próximos | RF011 |
| Botão e tela de Emergência | RF012, RF014 |
| Configurações e Perfil | RF013, RF015 |
| Data e hora no topo das telas | RF016 |
| Sobre o App (versão instalada) | RF017 |

*Fonte: Equipe TechSaúde (2026).*

Os requisitos RF018 (autenticação facial e de documento), RF019 (formulário diário) e RF020 (relatórios de saúde) foram retirados do escopo desta versão do software e, por isso, não são descritos no manual; o mesmo vale para os requisitos deles derivados (RNF012.18.1, RNF013.18.2, RNF014.20 e RN006.18).

## 10 CONSIDERAÇÕES FINAIS

O desenvolvimento do TechSaúde partiu de um problema observado no cotidiano dos integrantes da equipe — a dependência de pessoas idosas em relação a familiares e cuidadores para realizar tarefas simples no celular — e percorreu as etapas de análise, levantamento de requisitos, modelagem em UML, projeto de banco de dados e prototipação, até a entrega de um software em funcionamento na AAP4.

A versão implementada reúne, em uma interface com letras e botões grandes e poucos passos por tarefa, o controle de medicamentos e consultas, o calendário de saúde, a localização de unidades de saúde, o acesso rápido à emergência, o comando de voz, as dicas de segurança digital e os minijogos de estímulo cognitivo. O Manual de Uso, elaborado na mesma linguagem simples, complementa o software e reforça o objetivo de promover a autonomia do usuário idoso.

Como trabalhos futuros, destacam-se a eventual retomada dos requisitos retirados do escopo desta versão, a realização de testes de usabilidade com o público-alvo para validar as metas definidas nos requisitos não funcionais e a avaliação da disponibilização do sistema como aplicativo nativo para Android e iOS, conforme previsto no RNF002.

Por fim, o projeto permitiu à equipe aplicar de forma integrada os conhecimentos adquiridos ao longo do curso, da gestão do negócio à engenharia de software, em um produto que demonstra como a tecnologia pode ser útil e acessível para todas as idades.

## REFERÊNCIAS

BRASIL. Lei nº 13.709, de 14 de agosto de 2018. Lei Geral de Proteção de Dados Pessoais (LGPD). Brasília, DF: Presidência da República, 2018. Disponível em: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm. Acesso em: 24 nov. 2026.

BRASIL. Lei nº 15.211, de 17 de setembro de 2025. Dispõe sobre a proteção de crianças e adolescentes em ambientes digitais (Estatuto Digital da Criança e do Adolescente). Brasília, DF: Presidência da República, 2025.

EQUIPE TECHSAÚDE. TechSaúde: aplicação de inclusão e suporte a pessoas da terceira idade. Barueri, 2026a. Disponível em: https://techsaude-steel.vercel.app. Acesso em: 24 nov. 2026.

EQUIPE TECHSAÚDE. Manual de uso do TechSaúde: guia simples, passo a passo, para usar o aplicativo no dia a dia. Barueri: FATEC Barueri, 2026b.

INSTITUTO BRASILEIRO DE GEOGRAFIA E ESTATÍSTICA (IBGE). Censo Demográfico 2022: população por idade e sexo. Rio de Janeiro: IBGE, 2023. Disponível em: https://www.ibge.gov.br/estatisticas/sociais/populacao/22827-censo-demografico-2022.html. Acesso em: 24 nov. 2026.

PFLEEGER, Shari Lawrence. Engenharia de software: teoria e prática. 2. ed. São Paulo: Prentice Hall, 2004.

POLYA, George. A arte de resolver problemas: um novo aspecto do método matemático. Tradução e adaptação de Heitor Lisboa de Araújo. Rio de Janeiro: Interciência, 1995.
