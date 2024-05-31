# Iniciando um projeto com Prisma

O objetivo do [Prisma](https://www.prisma.io/) é simplificar a criação do banco de dados, além de prover um client que facilita a troca de queries com o banco de dados, através de estruturas semelhantes a um JSON.

## Iniciando um projeto com o TypeScript

Crie um pasta com o nome **geldli-back-end** e entre nela:

`mkdir geldli-back-end`
`cd geldli-back-end`

Inicie um projeto com o **npm** e também instale as dependências para usar o TypeScript como linguagem de programação:

`npm init -y`
`npm install typescript ts-node @types/node --save-dev`

Inicialize o TypeScript:

`vim tsconfig.json`

E insira os seguintes códigos:

```
{
  "compilerOptions": {
    "sourceMap": true,
    "outDir": "dist",
    "strict": true,
    "lib": ["esnext"],
    "esModuleInterop": true
  }
}
```

## Instalando o Prisma

Instale o Prisma CLI:

`npm install @prisma/cli --save-dev`

Inicie o Prisma:

`npx prisma init`

Agora, edite o arquivo **.env** criado dentro da sua pasta root:

`vim .env`

E insira a seguinte linha de código: 

DATABASE_URL="postgresql://username:your_password@localhost:5432/dbname?schema=public"

Note que há algumas coisas a se prestar atenção:
* **username**: usuário que criou e mantém o banco de dados;
* **your_password**: senha do banco de dados;
* **localhost:5432**: esse é o endereço para acessar o banco de dados. Se fosse remoto, seria algo como 192.168.1.1:3000;
* **dbname**: nome do banco de dados que iremos usar;
* **schema=public**: pode ser que você tenha algum schema dentro do banco que queira usar. Caso não tenha nenhum, deixe do jeito que está.

O grosso do Prisma já está configurado, agora vamos mexer no Schema que ele nos prove.

## Alterando o Schema do Prisma

O Schema do Prisma é onde vamos criar o banco de dados. Não vou me aprofundar nisso (você pode entrar na pasta **./prisma/schema.prisma** e observar o código que foi digitado dentro da branch **main** deste repositório), mas deixarei algumas explicações sobre o que significa algumas notações:

* `nome String` (cria um campo String obrigatório no banco);
* `emal String` @unique  (cria um campo email no banco do tipo String obrigatório e único);
* `foto Bytes?` (cria um campo foto do tipo byte, mas o "?" indica que não é obrigatório);
* `despesas Despesa[]` (indica que a tabela Usuario tem muitas despesas);
* `usuario Usuario @relation(fields: [idUsuario], references: [id]) \n idUsuario Int` (Indica que a tabela Despesa tem como chave estrangeira o id da tabela Usuario.)




E agora que o seu Schema foi criado, vamos colocar ele no banco de dados:

`npx prisma migrate dev --name init`

Esse comando faz com que o Prisma "migre" as informações que você criou como um banco de dados SQL.



