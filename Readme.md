# Api com ML Microsoft

## Sobre

Este repositório foi criado para o **Hackathon DevsToBlu** como demostração inicial.
O projeto consiste em uma **API em .NET 8** que utiliza **ML.NET** para realizar previsões a partir de dados de leads.

## Tecnologias Utilizadas

- [.NET 8](https://dotnet.microsoft.com/)
- [ASP.NET Web API](https://learn.microsoft.com/aspnet/core/)
- [ML.NET](https://dotnet.microsoft.com/apps/machinelearning-ai/ml-dotnet) — biblioteca de Machine Learning da Microsoft
- [Swashbuckle.AspNetCore](https://github.com/domaindrivendev/Swashbuckle.AspNetCore) — integração com Swagger/OpenAPI
- **JSON** como fonte de dados (`Data/leads.json`)

## Estrutura do Projeto

├── Controllers/ # Controladores da API

├── Data/ # Arquivos de dados (ex: leads.json)

├── Models/ # Modelos de entidades

├── Services/ # Serviços e lógica de negócio

├── Properties/ # Configurações do projeto

├── Program.cs # Ponto de entrada da aplicação

├── appsettings.json # Configurações gerais

## Variáveis Utilizadas no Treino

O modelo de Machine Learning é treinado com as seguintes variáveis:

| Variável             | Tipo                 | Descrição                                                    |
| -------------------- | -------------------- | ------------------------------------------------------------ |
| **RespostaEmail**    | Binária (0/1)        | Indica se o lead respondeu ao e-mail inicial.                |
| **ReuniaoMarcada**   | Binária (0/1)        | Indica se foi marcada uma reunião com o lead.                |
| **CrmAtualizado**    | Binária (0/1)        | Indica se o CRM foi atualizado com informações do lead.      |
| **HistoricoCompras** | Binária (0/1)        | Indica se o lead possui histórico de compras anteriores.     |
| **FechouContrato**   | Binária (true/false) | **Variável alvo (label)**: indica se o lead fechou contrato. |

## Exemplos de Dados

```json
[
  {
    "Id": 1,
    "Nome": "Empresa Alpha",
    "Email": "contato@alpha.com",
    "RespostaEmail": true,
    "ReuniaoMarcada": true,
    "CrmAtualizado": true,
    "HistoricoCompras": true
  },
  {
    "Id": 2,
    "Nome": "Empresa Beta",
    "Email": "beta@empresa.com",
    "RespostaEmail": false,
    "ReuniaoMarcada": false,
    "CrmAtualizado": true,
    "HistoricoCompras": false
  }
]
```

## Como Executar

1. Clone este repositório

```Bash
git clone https://github.com/Cecilia0292/Api--Ml-Microsoft.git

```

2. Restaure as dependências

```Bash
 dotnet restore

```

3. Execute a aplicação

```Bash
 dotnet run

```

4. Acesse a documentação Swagger em

```Bash
  http://localhost:5000/swagger

```
