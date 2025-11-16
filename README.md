<a href="https://trendshift.io/repositories/151" target="_blank"><img src="https://trendshift.io/api/badge/repositories/151" alt="jaygajera17%2FE-commerce-project-springBoot | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>

## Nova Versão (novidades)
- Adicionada configuração do Hibernate (banco de dados e tabelas criados automaticamente ao executar o projeto)
- Classes de serviço fornecem serviços reutilizáveis ​​em todo o projeto
- Classes DAO interagem com o banco de dados
- Correção de bugs (imagem do produto, segurança, etc.)
- Suporte para Eclipse e IntelliJ IDEA
- Redesign geral de todo o código para facilitar a reutilização.

- Aviso: estamos trabalhando nesta branch, portanto, pode haver alguns bugs relacionados ao endpoint e à lógica do carrinho.

## Início Rápido

1. Clone o repositório
2. Abra o projeto em sua IDE: IntelliJ IDEA (recomendado) ou Eclipse
* Se estiver usando o IntelliJ IDEA, certifique-se de que a IDE abra o projeto como **Maven** e o reconheça como um projeto Spring Boot. Além disso, você deve alterar o diretório de trabalho do projeto para que as views (as páginas da web que serão exibidas) sejam encontradas pelo Spring Boot (consulte [Diretórios Web](#web-directories) no IntelliJ IDEA).
3. Certifique-se de estar no diretório `JtProject`.
4. Configure a conexão com o banco de dados no arquivo `application.properties` (consulte a seção [Banco de Dados](#database) abaixo para obter mais informações).
5. Execute o projeto (executando o método `main` em `JtSpringProjectApplication.java`).
6. Abra http://localhost:8080/ no seu navegador!

* Se você executou o script [`basedata.sql`](https://github.com/jaygajera17/E-commerce-project-springBoot/blob/master2/JtProject/basedata.sql) no banco de dados, você pode fazer login com as seguintes credenciais como administrador; caso contrário, você terá que criar manualmente um usuário administrador no banco de dados:

* Nome de usuário: `admin`

* Senha: `123`

* Entrar como um usuário normal:

* Nome de usuário: `lisa`

* Senha: `765`

### Banco de Dados

MySQL ou MariaDB podem ser usados ​​como banco de dados para este projeto. A conexão com o banco de dados pode ser configurada no arquivo `src/main/resources/application.properties`, com os valores apropriados para as seguintes propriedades:

**(É recomendável usar um nome de usuário diferente de root e garantir que o usuário tenha as permissões correspondentes para o banco de dados.)**

```properties

db.url=jdbc:mysql://[endereço IP do banco de dados]:[porta do banco de dados]/ecommjava?createDatabaseIfNotExist=true

db.username=[nome de usuário]

db.password=[senha, se houver]

```

se você encontrar o erro `java.lang.IllegalArgumentException: Could not resolve placeholder 'db.driver' in value Se você estiver usando o `${db.driver}`, talvez precise alterar a versão do `mysql-connector-java` no arquivo `pom.xml` de acordo com a sua versão do MySQL. Não se esqueça de recarregar o seu projeto Maven.

Feito isso, você precisa criar alguns dados básicos no banco de dados. Você pode fazer isso executando o script `basedata.sql` no banco de dados. Consulte o Google para saber como fazer isso, pois depende da ferramenta que você está usando para acessar o banco de dados.

### Diretórios Web

As views estão localizadas em `src/main/webapp/views`, mas, por algum motivo, o Spring Boot não reconhece esse diretório. Para corrigir isso, você precisa alterar o diretório de trabalho do projeto na sua IDE. Se você estiver usando o IntelliJ IDEA, siga estes passos:

1. Clique no botão "Editar Configurações..." no canto superior direito da IDE.
2. Clique na configuração `JtSpringProjectApplication`.
3. Altere a opção "Diretório de trabalho" (se não estiver presente, clique em). Adicione "Modificar opções" e selecione na lista) à macro `$MODULE_WORKING_DIR$`
4. Clique em "Aplicar" e "OK"

Ao executar o projeto, as views devem ser encontradas pelo Spring Boot e você deverá ver uma página de login em http://localhost:8080/ (caso não esteja logado anteriormente)!

![configurations](image.png)

# Fluxo de trabalho
- ![image](https://github.com/jaygajera17/E-commerce-project-springBoot/assets/81226571/69951cb7-65e2-4225-8681-2542859aaec6)
### Controlador
- controla o endpoint e também envia dados para a view (usamos o método ModelAndView)
- ``` @GetMapping("login")

public String adminlogin() {

return "adminlogin";
}```
- Sempre que a URL /login for acessada, o arquivo src->main->webapp->adminlogin.jsp será executado.
### Modelos
- Representam os dados como entidades e seus relacionamentos.

### Visualização
- Recebem os dados do controlador e os exibem no frontend.

## Endpoints
- http://localhost:8080/
- http://localhost:8080/register
- http://localhost:8080/admin/products
- http://localhost:8080/admin/customers
- http://localhost:8080/admin/categories
- http://localhost:8080/admin/Dashboard
