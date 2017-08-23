# Aula 3: 23/08/2017


#### a. Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.
<pre>cat "nome do arquino" -n</pre>

#### b. Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.
<pre>wc -l *.java | sort -r -g</pre>

#### c. Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.
<pre> ls "diretório"/ | grep "Test.java" | wc -l</pre>

#### d. Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres <emp>main</emp>.
<pre>grep "main" *.java</pre>