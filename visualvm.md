# Aula 12: 18/10/2017 e Atividade supervisionada 18/10/2017

## VisualVM

>VisualVM é uma ferramenta que integra várias outras ferramentas de linha de comando da JDK(jconsole, jinfo, jstack…) já existentes. Com ele é possível monitorar e analisar suas aplicações Java através de relatórios e gráficos em tempo real.

* Código usado para experimento [aqui](https://www.javatpoint.com/folder-explorer-in-java).

Entre as funionalidades estão: 

* Exibir aplicativos Java locais e remotos.
* Exibir configuração da aplicação e ambiente de tempo de execução.
* Monitorar o consumo de memória do aplicativo e o comportamento do tempo de execução.
* Monitorar tópicos de aplicativos.
* Avalie o desempenho do aplicativo ou analise a alocação de memória .
* Pegue e exiba despejos de rosca.
* Pegue e explore despejos de pilha.
* Analise despejos e aplicativos do núcleo off-line. 


* O VisualVM é iniciado, ele encontra as JVM’s iniciadas na máquina local e as mostra no dock “Applications”.  

![Imagens](https://github.com/antlisufg/ls2017/blob/master/visualvm/visualvm-01.JPG)

* Em “Monitor” temos os gráficos que são atualizados a cada segundo(o tempo pode ser configurado). Pode-se invocar um “Full Garbage Collection” através do botão “Perform GC” e também podemos fazer um “Heap Dump”, que gravará um snapshot em arquivo “.hprof” contendo várias informações do que havia na heap naquele momento.

![Imagens](https://github.com/antlisufg/ls2017/blob/master/visualvm/visualvm-02.JPG)

![Imagens](https://github.com/antlisufg/ls2017/blob/master/visualvm/visualvm-03.JPG)

* Todas as threads podem ser visualizadas na aba “Threads”. Aqui você pode ver os estados das threads, e em “Details” ainda pode conferir o tempo em que determinada thread está executando.

![Imagens](https://github.com/antlisufg/ls2017/blob/master/visualvm/visualvm-04.JPG)

![Imagens](https://github.com/antlisufg/ls2017/blob/master/visualvm/visualvm-05.JPG)

* Em “Profiler”, temos uma poderosa ferramenta onde podemos analisar o desempenho da aplicação em relação à CPU e memória(botões “CPU” e “Memory” respectivamente).

![Imagens](https://github.com/antlisufg/ls2017/blob/master/visualvm/visualvm-06.JPG)

![Imagens](https://github.com/antlisufg/ls2017/blob/master/visualvm/visualvm-07.JPG)

![Imagens](https://github.com/antlisufg/ls2017/blob/master/visualvm/visualvm-08.JPG)

![Imagens](https://github.com/antlisufg/ls2017/blob/master/visualvm/visualvm-09.JPG)

![Imagens](https://github.com/antlisufg/ls2017/blob/master/visualvm/visualvm-10.JPG)