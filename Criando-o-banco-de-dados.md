# Criando o banco de dados com PostgreSQL

Neste projeto foi usado o banco de dados [PostgreSQL](https://www.postgresql.org/). Para darmos início a criação do banco, devemos previamente instalar os componentes necessários para a criação do mesmo. Assim, daremos início a instalação do Postgre. Para cada sistema, procure no site oficial:

* [Ubunto](https://www.postgresql.org/download/linux/ubuntu/)
* [Windows](https://www.postgresql.org/download/windows/)
* [Arch Linux](https://wiki.archlinux.org/title/PostgreSQL)

Após a instalação do Postgre, é necessário instalar a interface gráfica para melhor gerencia do banco de dados. Vamos usar o [PgAdmin](https://www.pgadmin.org/). Procure a sua distribuição e faça a instalação conforme instruções no site.

Se tudo deu certo, agora podemos testar algumas coisas.

## Acessando o banco pela primeira vez.
(OBS: Pode ser que ao acessar o banco pela primeira vez, você se depare com um problema de senhas. Portanto execute os comandos abaixo e coloque uma senha que você se lembre depois)

```
sudo -u postgres psql postgres # connect to Postgres
\password postgres # change password postgres user
\q # quite from Postgres shell

```

Acesse a interface que você acabou de instalar. Pode ser que você instalou o PgAdmin da web, então acesse http://127.0.0.1/pgadmin4. Insira suas informações de login (note que a senha que você vai por, será aquela que você inseriu na instalação, e não a setada no passo anterior). Você vai perceber que não há nenhum banco de dados dentro do ser servidor (que é o localhost). Então clique em "Add new Server" e siga os passos a seguir: 

* Na aba **General**, coloque como nome do banco "localhost";
* Na aba **Connection** insira nos seguintes campos as seguintes informações: "Host name/addres": "127.0.0.1" (esse é o enderço localhost da sua máquina); "Username": "postgres" (esse é o username padrão para a criação do banco de dados); "Password": aqui entra a senha que você definiu no primeiro passo dessa seção. Clique em **Save**.

Pronto, se tudo ocorreu bem, o seu banco foi criado com sucesso.
