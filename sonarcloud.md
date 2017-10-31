# Aula 13: 25/10/2017 e Atividade supervisionada 25/10/2017

[Link para o projeto sonarcloud.](https://next.sonarqube.com/sonarqube/dashboard?id=org.sonarsource.java%3Ajava)

**Esse projeto cujo link foi fornecido possui quantas linhas de código?** 
> 65.729

**Quantos “bugs” conhecidos?**
> 0

**Há “code smells”?**
> 184

**Quantos testes fazem parte do projeto?**
> 2.322

**Há muito código duplicado?** 
> Depende do referencial adotado para a análise, seguindo uma escala racional de medição a mesma pode ser considerada um valor pequeno. NOTA-SE: que para uma informação mais exatas seria necessário ter maiores informações onde seria realizado uma função para calcular duplicidade de código, métodos e classes com responsabilidades relevantes, complexidade ciclomática elevada, ausência de testes de unidade e outros pontos importantes para o projeto para poder informa com exatidão se o mesmo pode ser considerado como pouco para esse projeto.

**Localize alguma duplicidade e verifique o que poderia ser feito para eliminar essa duplicidade.**
> public class ArtifactIdNamingConventionCheck extends AbstractNamingConvention  e a classe  public class GroupIdNamingConventionCheck extends AbstractNamingConvention
> Possui duplicidade em bloco que são herdados e sobre-escritos, para este caso pode-se usar a interfaces do java realizando as "assintauras dos metódos" para realizar a implantação que o usa.

**Qual a classe testada que possui o maior percentual de cobertura mas que é menor que 100%?**
> BaseTreeVisitor.java -> localizada em: src/main/java/org/sonar/plugins/java/api/tree/BaseTreeVisitor.java -> 99.5% de cobertura