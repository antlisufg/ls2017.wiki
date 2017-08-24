# Aula 3: 23/08/2017


#### a. Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.
<pre>cat "nome do arquino" -n</pre>

#### b. Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.
<pre>wc -l *.java | sort -r -g</pre>

#### c. Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.
<pre> ls "diretório"/ | grep "Test.java" | wc -l</pre>

#### d. Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres <emp>main</emp>.
<pre>grep "main" *.java</pre>

<br>

   </br>
<br>

   </br>

# Atividade supervisionada 23/08/2017 

#### (i) qual a função do comando history?
<pre>Apresenta o histórico de operações realizadas no terminal</pre>

#### (ii) qual o utilitário empregado para exibir a documentação de determinado comando?
<pre> "comando" --help</pre>

#### (iii) qual a função do utilitário ou comando rsync?
<pre>Utiliza-se para transferência de arquivos e diretórios.</pre>

#### (iv) qual o comando para acompanhar as mudanças em um arquivo de texto, por exemplo, um arquivo de log?
<pre>tail -f "nome do arquivo"</pre>