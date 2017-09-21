# Aula 8: 20/09/2017 e Atividade supervisionada 20/09/2017

**Tecnologias que restaram na lista de tecnologias ainda desconhecidas (ou “obscuras”) e um parágrafo, pelo menos, para cada uma delas.**

>**[Registros de decisão de arquitetura leve](http://thinkrelevance.com/blog/2011/11/15/documenting-architecture-decisions)**  
>_É uma técnica de registro onde apenas as informações relevantes de arquitetura são documentadas, isso facilita para o consumo do mesmo visto que documentos mais enxutos são mais fáceis de serem consumidas pelo usuário, assim como para mante-lo, ou seja ,atualização constante. Com a adoção dessa técnica a organização além de documentar apenas o que é importante, ou seja, não gerar um monte de documentos aleatórios e desatualizados com infinitas páginas  que provavelmente nunca será consumido, também terá uma base de conhecimento enxuta que a guiará no processo de tomada de decisões futuras._

---

>**[Aplicações Web progressivas](https://brasil.uxdesign.cc/o-que-s%C3%A3o-progressive-web-apps-86e1b5306051)**  
>_Tem o conceito de aplicativo progressivo ele consegue utilizar todos os recursos disponibilizados pelos navegadores que estão cada vez mais modernos, para com isso promover a experiências de um aplicativo nativo, com as mesmas funções, ou seja ,aqueles aplicativos que são instalados no aparelho, em uma plataforma web. Um dos benefícios que é bastante interessante o a otimização de consumo de memoria, visto que o mesmo não será instalado no aparelho, além de oferecer diversos recursos, tais como:_
>- Responsivo: se encaixa mais facilmente em qualquer resolução de tela.  
>- Independente de conexão: com a tecnologia de Service Workers, o aplicativo pode funcionar até quando o usuário está offline.  
>- Interações tão avançadas quanto de apps.  
>- Sempre atualizado: o usuário não precisa “baixar uma atualização do app” de tempos em tempos. Como está tudo na web, na próxima vez que ele abrir o app a nova versão já estará lá.  
>- Seguro: o conteúdo do app é servido com TLS para prevenir intrusos.  
>- SEO-friendly: os mecanismos de busca conseguem encontrar o conteúdo dos aplicativos (o que consequentemente beneficia tanto os usuários quando as empresas).  
>- Re-engajável (ops, tradução bizarra): os aplicativos web progressivos permitem enviar notificações aos usuários para trazê-los de volta à experiência com o passar do tempo.  
>- Instalável: podem ser adicionados à home screen do celular, permitindo que os usuários “salvem” os aplicativos que eles considerarem mais úteis ou importantes.  
>- Linkável: mais fáceis de compartilhar conteúdo ao enviar o link para alguém.    

---

>**[Arquitetura sem servidor](https://lp.google-mkto.com/rs/248-TPC-286/images/GC-Article-What-Is-Serverless-PTBR.pdf?utm_campaign=2016-gc-cnc-nurture-email-other-a3-vpinfra-infra&utm_source=nurture&utm_medium=emailinfra3-3b&gcpngmt=infra&cntctg=awrns&mkt_tok=eyJpIjoiWVRsbE1USTRNRFpqTXpjeiIsInQiOiI1dFJlTTV0SzZyeldKc0NqT01jUzhJVlJEZmpwMWZGaDY4am5tT1BINnNrOHR4ODU4VTFjcnFhN1ZvakZ6bXJHSkU5cDJ6eG96Y1JlV0NpbTRnbGpnRnBlcWNFM2tcL2pLT1pFVm1MSm5OTDFJeVRQaU1Lb2thcnpuS3Jqa28wZjIifQ%3D%3D)**  
>_Definição para solução em nuvem, ou seja ,contrata um provedor de nuvem e ele assume o trabalho tedioso de gerenciar a infraestrutura, de provisionar servidores e de configurar redes. Isso reduz significativamente a carga de trabalho dos desenvolvedores de aplicativos e das equipes de operações de TI. “Graças ao fato de não precisarmos gerenciar infraestruturas, nossas equipes podem se concentrar naquilo em que realmente são boas, que é transmitir música e apresentar excelentes recomendações para os clientes.” (Spotify)._

---

>**[Privacidade diferencial](https://motherboard.vice.com/pt_br/article/nz3avw/o-que-e-privacidade-diferencial)**   
>_Trata-se da inclusão de ruídos em um conjunto de dados relacionados a ponto de mascara a identificação pessoal dos indivíduos atrelado a um banco de dados, ou seja ,ao consultar as informações de um indivíduo especifico com a aplicação de um mecanismo gerador de ruídos iria retorna um resultado com perturbações suficientes para esconder este indivíduo. Resumindo o conceito de “privacidade diferencial”, uma série de regras às quais os seus sistemas de coleta de dados seguiriam para respeitar a privacidade dos usuários._   

---

>**[Micro front ends](https://blog.wgbn.com.br/micro-frontends-20db1ba5fa1e)**   
>_É a divisão de frontend em módulos menores que podem agir de forma independente, com essa divisão é possível a existência módulos mais antigos construídos por exemplo em JQuery, combinado com módulos mais recentes construídos em Vue, essa técnica também permite a construção de um aplicativo e/ou sites de grande escala modernos com várias equipes independentes._

---  

>**[Uma única instância (Integração Continua) IC para todas as equipes](http://www.devmedia.com.br/integracao-continua-uma-introducao-ao-assunto/28002)**  
>_A IC como ferramenta automatizada traz diversos benefícios como reduzir riscos, pois como o sistema é integrado continuamente e rapidamente, os erros também são detectados na mesma velocidade ,ou seja, o objetivo principal de utilizar a integração contínua é verificar se as alterações ou novas funcionalidades não criaram novos defeitos no projeto já existente._  

---

>**[Módulos de segurança do Linux](https://www.ibm.com/developerworks/br/library/l-selinux/index.html)**  
>**[Link 2](https://www.kernel.org/doc/Documentation/security/LSM.txt)**  
>_A estrutura do Módulo de Segurança do Linux (LSM) fornece um mecanismo para várias verificações de segurança para serem enganchadas por novas extensões de kernel.O GNU/Linux é bastante seguro, mas também bastante dinâmico: podem aparecer alterações que furem o sistema operacional, e estes podem ser explorados. Sistemas baseados em UNIX® utilizam uma forma de Discretionary Access Control (DAC). Esse método restringe o acesso a objetos baseados normalmente nos grupos aos quais pertencem. O LSM utiliza o princípio do privilégio mínimo: programas podem fazer o que precisam para executar suas tarefas, e nada além disso. O LSM fornece uma estrutura polivalente em termos de segurança, que permite aos modelos de segurança serem implementados como módulos de kernel carregáveis._  

---

>**[Apache Mesos](http://mesos.apache.org/)**   
>**[Link 2](https://opensource.com/business/14/9/open-source-datacenter-computing-apache-mesos)**  
>_Apache mesos é construído usando os mesmos princípios que o kernel Linux, desenvolvido para gerenciar clusters de computadores. O Mesos usa Cgroups Linux para fornecer isolamento para CPU , memória , E / S e sistema de arquivos ,ou seja ,oferece isolamento e compartilhamento de recursos eficientes em aplicativos ou frameworks distribuídos. A Mesos apresenta um mecanismo de programação de dois níveis distribuído chamado ofertas de recursos. Mesos decide quantos recursos oferecer para cada quadro, enquanto os quadros decidem quais os recursos a serem aceitos e quais os cálculos para executá-los. A entrega de aplicativos com o Docker no Mesos promete uma plataforma verdadeiramente elástica, eficiente e consistente para oferecer uma variedade de aplicativos nas instalações ou na nuvem._   

---

>**[AWS Device Farm](http://docs.aws.amazon.com/devicefarm/latest/developerguide/welcome.html)**   
>_Serviço de testes de aplicativos que permite testar e interagir com aplicativos Android e iOS e aplicações web em vários dispositivos ao mesmo tempo, ou reproduzindo problemas em um dispositivo em tempo real. O Device Farm permite que você carregue seus próprios testes ou use testes de compatibilidade internos e sem script. Como o teste é executado automaticamente em paralelo, os testes em vários dispositivos começam em minutos. Um relatório de teste contendo resultados de alto nível, logs de baixo nível, screenshots de pixel a pixel e dados de desempenho são atualizados à medida que os testes são concluídos._   

---

>**30. OpenTracing** 

>**33. Gateway API Amazon** 

>**38. Electron** 

>**42. Kafka Streams** 

>**43. Keycloak** 

>**45. Mosquitto** 

>**47. OpenVR** 

>**62. Scikit-learn** 

>**64. Talisman** 

>**67. Android-x86** 

>**70. Clojure.spec** 

>**73. Spacemacs** 

>**93. ECMAScript 2017**