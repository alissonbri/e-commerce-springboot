
* Nome de usuário: `admin`

* Senha: `123`

* Entrar como um usuário normal:

* Nome de usuário: `lisa`

* Senha: `765`

### Banco de Dados

MySQL ou MariaDB podem ser usados ​​como banco de dados para este projeto. A conexão com o banco de dados pode ser configurada no arquivo `src/main/resources/application.properties`, com os valores apropriados para as seguintes propriedades:


```properties

db.url=jdbc:mysql://[endereço IP do banco de dados]:[porta do banco de dados]/ecommjava?createDatabaseIfNotExist=true

db.username=[nome de usuário]

db.password=[senha, se houver]

```

