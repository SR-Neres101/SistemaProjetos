# SistemaProjetos

Sistema de gerenciamento de projetos desenvolvido em Java, com operações de cadastro, consulta, edição e exclusão de registros (CRUD). O sistema utiliza uma API HTTP para conectar o backend às interfaces e armazena os dados em um arquivo CSV.

## Funcionalidades

- Cadastro, consulta, edição e exclusão de projetos.
- Busca de projetos por ID, categoria e status.
- Interface Web com dashboard, indicadores e gráficos.
- Interface desktop desenvolvida com Java Swing.
- API HTTP para comunicação entre as interfaces e o backend.
- Persistência dos dados em arquivo CSV.

## Tecnologias utilizadas

- **Java:** lógica de negócio e backend.
- **Java HttpServer:** criação da API HTTP.
- **Jackson:** processamento de JSON.
- **HTML, CSS e JavaScript:** interface Web.
- **Java Swing:** interface desktop.
- **CSV:** armazenamento dos dados.
- **Git e GitHub:** versionamento do código.

## Estrutura do projeto

```text
SistemaProjetos/
├── dados/
│   └── projetos.csv
├── frontend/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   ├── dashboard.js
│   │   └── projetos.js
│   ├── index.html
│   └── projetos.html
├── lib/
│   ├── jackson-annotations-2.20.jar
│   ├── jackson-core-2.20.1.jar
│   └── jackson-databind-2.20.1.jar
├── src/
│   ├── api/
│   │   └── ProjetoServer.java
│   ├── client/
│   │   ├── ApiClient.java
│   │   └── TesteApiClient.java
│   ├── dao/
│   │   └── ProjetoCSV.java
│   ├── model/
│   │   └── Projeto.java
│   ├── service/
│   │   └── ProjetoService.java
│   ├── view/
│   │   └── TelaProjetos.java
│   └── Main.java
└── README.md
```

### Organização das pastas

- **`src/model`:** contém a classe que representa um projeto.
- **`src/service`:** reúne as operações e regras de negócio.
- **`src/dao`:** realiza a leitura e a gravação dos dados no CSV.
- **`src/api`:** disponibiliza os endpoints HTTP para as operações com projetos.
- **`src/client`:** contém o cliente Java que se comunica com a API.
- **`src/view`:** contém a interface desktop.
- **`frontend`:** reúne as páginas, os estilos e os scripts da interface Web.
- **`dados`:** armazena os registros dos projetos.
- **`lib`:** contém as bibliotecas Jackson utilizadas pelo backend.

## Como executar o projeto

### 1. Pré-requisitos

- JDK 11 ou superior instalado.
- Visual Studio Code ou outro editor de código.
- Navegador Web.
- Extensão **Live Server** no VS Code para abrir a interface Web localmente.

O projeto não utiliza Maven. As bibliotecas Jackson já estão incluídas na pasta `lib`.

### 2. Baixar o repositório

Clone o projeto e entre na pasta:

```bash
git clone https://github.com/SR-Neres101/SistemaProjetos.git
cd SistemaProjetos
```

### 3. Compilar o backend

No terminal PowerShell, execute na raiz do projeto:

```powershell
New-Item -ItemType Directory -Force out
javac -cp "lib/*" -d out (Get-ChildItem -Path src -Recurse -Filter *.java | ForEach-Object { $_.FullName })
```

O comando compila os arquivos Java e coloca as classes geradas na pasta `out`.

### 4. Iniciar a API

Ainda na raiz do projeto, execute:

```powershell
java -cp "out;lib/*" api.ProjetoServer
```

Se tudo estiver correto, o terminal exibirá uma mensagem informando que o servidor está rodando em:

`http://localhost:8081/projetos`

Mantenha esse terminal aberto enquanto utilizar a aplicação.

### 5. Abrir a interface Web

1. Abra a pasta do projeto no Visual Studio Code.
2. Entre na pasta `frontend`.
3. Clique com o botão direito no arquivo `index.html`.
4. Selecione **Open with Live Server**.
5. No navegador, utilize o menu lateral para acessar o dashboard e a página de projetos.

A API deve estar em execução para que os dados sejam carregados e as operações de cadastro, edição e exclusão funcionem.

### 6. Consultar a API

Com o servidor ligado, acesse o endereço abaixo no navegador:

`http://localhost:8081/projetos`

A rota retorna a lista de projetos cadastrados em formato JSON.

## Armazenamento dos dados

Os registros são armazenados em `dados/projetos.csv`. As alterações persistidas no arquivo permanecem disponíveis após reiniciar o servidor.

**Importante:** execute os comandos a partir da raiz do projeto para que o sistema encontre corretamente o arquivo CSV.

## Autor

Desenvolvido como projeto acadêmico para praticar Java, orientação a objetos, persistência de dados, APIs HTTP e desenvolvimento Web.
