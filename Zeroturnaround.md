# Aula 6: 06/09/2017 e Atividade supervisionada 06/09/2017

**(a) quantas tecnologias são referenciadas nos dois documentos;**  
<pre>84</pre>

**(b) ambiente-se com as tecnologias citadas (o que fazem? qual a finalidade? quando é sugerido o uso delas? escreva um parágrafo para responder essas questões para pelo menos 20 tecnologias);**  

<pre>Docker - ferramenta que permite desenvolver, implementar e rodar aplicações 
por meio de containers. O container permite ao desenvolvedor juntar todas as 
partes necessárias, como bibliotecas e dependências, e enviá-los como apenas 
um pacote. Assim o desenvolvedor pode ter certeza que a aplicação oferecida 
pelo container vai funcionar independente das alterações que o sistema possa 
ter sofrido. Docker é como uma Virtual Machine,mas como só "virtualiza" o 
kernel do sistema (e não o hardware, como ocorre na VM), o Docker permite uma 
inicialização mais rápida e um menor consumo de recursos, além de permitir 
que as aplicações desenvolvidas possam ser executadas em diversos ambientes, 
como em desktop (Linux, Windows, MacOS) e em Cloud.

Apache Spark - é um mecanismo rápido e geral para o processamento de dados em
grande escala. Possui uma variedades de bibliotecas entre elas  SQL e 
DataFrames, MLlib para aprendizagem de máquinas, GraphX e Spark Streaming. As
bibliotecas podem se combinadas de forma transparente no mesmo aplicativo. 
Suporta as linguagens Java, Scala, Python, R. É indicado para o processamento
de um conjunto grande de dados.

Jenkins - servidor que automatizar a parte não humana de um processo de 
desenvolvimento de software, com a integração continua e facilitando aspectos
técnicos de entrega continua. Dá suporte a ferramentas de controle de versão,
possui mecanismo de controle de acesso e proteção contra ameaças externas.
É indicado principalmente para organização que deseja automatizar alguns
processo e implementar a integração continua, o Jenkins possui diversos Plugins
com o qual permite personalizar de acordo com o processo da organização.

JHipster - plataforma de desenvolvimento e implantação de aplicações web.
--> Uma pilha de Java de alto desempenho e robusta no lado do servidor com 
Spring Boot.
--> Um front-end elegante, moderno, móvel primeiro com Angular e Bootstrap.
--> Uma robusta arquitetura de microserviço com JHipster Registry, Netflix 
OSS, ELK stack e Docker.
--> Um fluxo de trabalho poderoso para construir sua aplicação com Yeoman, 
Webpack / Gulp e Maven / Gradle.
É indicado para aplicativo da Web "completo e moderno" ou arquitetura de 
microserviços.

ElectricFlow - plataforma de automatização de lançamento DevOps usa uma
abordagem orientada por modelo para gerenciar ambientes e aplicativos 
permitindo às equipes coordenar vários pipelines e lançamentos em 
infraestrutura híbrida de forma eficiente, previsível e auditable.
Indicado para o gerenciamento de equipes em desenvolvimento.

OverOps - um software como serviço (SaaS), onde a maioria da 
análise é realizada na " nuvem ", o mesmo  executar análise de código 
e rastrear alterações de código em tempo real. Quando uma exceção de 
tempo de execução, erro de registro ou um problema de desempenho são 
relatados, os mapas de código são usados ​​para registrar dados de valores
de variáveis, métodos, threads e JVMs que levaram a erros. É indicado 
para desenvolvimento por uma equipe razoavelmente grande e/ou trabalha
com homeOffice, entre outros.

TravisCI - é um serviço de integração contínua distribuído hospedado 
para construir e testar projetos de software hospedados no GitHub. 
Ele pode ser configurado para executar os testes em uma variedade de 
máquinas diferentes, com diferentes softwares instalados.

Weka - agregar algoritmos provenientes de diferentes abordagens/
paradigmas na sub-área da inteligência artificial dedicada ao 
estudo de aprendizagem de máquina. É muito utilizada para aprender 
os conceitos básicos de mineração de dados. É um software com 
interface gráfica que permite conduzir processos de mineração de 
dados de forma simples, realizando a avaliação dos resultados 
obtidos e a comparação de algoritmos.

Groovy - uma linguagem de programação orientada a objetos desenvolvida 
para a plataforma Java e possui características de Python, Ruby e 
Smalltalk. Também fornece várias simplificações comparadas ao padrão 
da linguagem Java, além de recursos avançados como closures, properties, 
regex e suporte nativo a listas e mapas.

Go -  linguagem de programação criada pela Google e lançada em código 
livre, possui sintaxe semelhante a C; uma variação é a declaração de 
tipos, a ausência de parênteses em volta das estruturas for e if. 
Possui coletor de lixo. Seu modelo de concorrência é baseado no CSP 
de Tony Hoare, além de possuir características do cálculo pi, como 
passagem por canal.

Microserviços -  O estilo de arquitetura que aborda o desenvolvimento 
de um aplicativo único como uma suite de pequenos serviços, cada um 
executando seu próprio processo e se comunicando através de mecanismos 
leves, muitas vezes em uma API com recursos HTTP. Esses serviços são 
construídos em torno de capacidades de negócios e funcionam através de 
mecanismos de deploy independentes totalmente automatizados. Há o 
mínimo possível de gerenciamento centralizado desses serviços, que podem 
ser escritos em diferentes linguagens de programação e utilizam 
diferentes tecnologias de armazenamento de dados. O mesmo tem como 
característica maior manutenibilidade e mais otimização na utilização 
dos recursos computacionais. 

InteleJ IDEA - ambiente de desenvolvimento integrado Java (IDE) para o 
desenvolvimento de software de computador. O IDE fornece integração com 
ferramentas de compilação / embalagem como grunt , bower, gradle e SBT. 
Ele suporta sistemas de controle de versão como GIT , Mercurial , Perforce e 
SVN . Bancos de dados como o Microsoft SQL Server , ORACLE , PostgreSQL e MySQL.

Terraform - infra - estrutura como software de código pela HashiCorp . 
Permite aos usuários definir uma infra-estrutura de datacenter em um idioma de 
configuração de alto nível, a partir do qual ele pode criar um plano de execução 
para construir a infra-estrutura em um provedor de serviços como o AWS .

Subversion - sistema de controle de versão desenhado especificamente para ser um 
substituto moderno do CVS, que se considera ter algumas limitações. Subversion 
gerencia arquivos e diretórios, e as mudanças feitas para eles, ao longo do tempo. 
Isso permite que você recupere versões mais antigas de seus dados ou examine o 
histórico de como seus dados mudaram. A este respeito, muitas pessoas pensam em um 
sistema de controle de versão como uma espécie de "máquina do tempo

Vaadin -  framework de código aberto para desenvolvimento de aplicações Web (RIA). 
Diferentemente de bibliotecas JavaScript e plugins para navegadores, Vaadin atua 
como uma arquitetura do lado do servidor, isto é, a maioria de sua lógica é executada 
no servidor. A tecnologia AJAX é utilizada no lado do cliente para assegurar uma 
experiência rica e interativa. No lado do cliente, Vaadin foi feito sobre e pode ser 
estendido com o GWT (Google Web Toolkit). Possibilidade de usar Java 
(utilizando a Java EE) como a única linguagem de programação para criar conteúdo web.
O framework incorpora programação orientada a eventos e widgets, o que possibilita 
um modelo de programação similar à programação para GUI desktop, em contraste com 
o desenvolvimento web normalmente realizado com HTML e Javascript.

Maven -  ferramenta de automação de compilação utilizada primariamente em projetos 
Java. Ela é similar à ferramenta Ant, mas é baseada em conceitos e trabalhos 
diferentes em um modo diferente. Também é utilizada para construir e gerenciar 
projetos escritos em C#, Ruby, Scala e outras linguagens. Utiliza um arquivo XML 
(POM) para descrever o projeto de software sendo construído, suas dependências sobre 
módulos e componentes externos, a ordem de compilação, diretórios e plug-ins 
necessários. Ele vem com objetivos pré-definidos para realizar certas tarefas bem 
definidas como compilação de código e seu empacotamento.

Git - sistema de controle de versão projetado para lidar com tudo, desde projetos 
pequenos a muito grandes com velocidade e eficiência. Cada diretório de trabalho do
git é um repositório com um histórico completo e habilidade total de acompanhamento
das revisões, não dependente de acesso a uma rede ou a um servidor central. 
Através de seus ramos o git permite linhas de desenvolvimento independentes que 
podem ser fundidas quando necessário.

Kotlin -  Linguagem de programação que compila para a Máquina virtual Java e que 
também pode ser traduzida para JavaScript e compilada para código nativo possui 
sintaxe diferida da de Java, Kotlin é projetada para ter uma interoperabilidade 
total com codigo Java.

Tomcat -  servidor web Java Tomcat implementa, dentre outras de menor relevância, 
as tecnologias Java Servlet e JavaServer Pages (JSP) e não é um container Enterprise 
JavaBeans, cobre parte da especificação Java EE com tecnologias como servlet e JSP, 
e tecnologias de apoio relacionadas como Realms e segurança, JNDI Resources e JDBC 
DataSources. Ele tem a capacidade de atuar também como servidor web, ou pode funcionar 
integrado a um servidor web dedicado como o Apache ou o IIS. Como servidor web, 
ele provê um servidor web HTTP puramente em Java.

Spring MVC -  framework, para Java, que implementa um grande número de funções, como 
injeção de dependência, persistência de dados e ajuda no desenvolvimento de aplicações 
web. Com ele nós conseguimos construir aplicações web robustas e flexíveis. Ele já tem 
todas as funcionalidades que precisamos para atender as requisições HTTP, delegar 
responsabilidades de processamento de dados para outros componentes e preparar a 
resposta que precisa ser dada. É uma excelente implementação do padrão MVC .

</pre>

**(c) agora que já conhece provavelmente tecnologias antes “inexistentes”, escreva um parágrafo para responder a seguinte pergunta: Por que você usaria algumas das “novas” tecnologias?**
<pre>Entendo o contexto atual onde o consumo de serviços/software tem aumentado de forma
inesperado é muito importante conhecer e trabalhar com novas tecnologias para atender a 
demanda, os aplicativos tem ser tornado mutantes onde aplicações que antes era nativa da 
web passa a ser consumida por outros meios como o mobile, visto essa necessidade pode-se
verificar que algumas das tecnologias descritas acimas podem facilmente atender esses 
requisitos, outro fator é a questão de royalties, onde é claramente visível a tendencia
em migrar para ferramentas open-source visto que as mesmas atendem por completo a maioria
das demandas de desenvolvimento de uma solução. Acredito que o fator de equipes que 
geralmente não trabalham em um mesmo local e/ou ambientes diferentes aumentar muito mais 
a necessidade de ferramentas para automação, integração continua, controle de versão, 
entre outras. 
</pre>
