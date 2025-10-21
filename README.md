# 🚗 Tabela FIPE - Consulta de Preços de Veículos

Aplicação Java para consulta de preços médios de veículos baseados na Tabela FIPE (Fundação Instituto de Pesquisas Econômicas).

## 📋 Descrição

Este projeto permite consultar os valores médios de veículos (carros, motos e caminhões) de acordo com a Tabela FIPE, utilizando a API pública disponível em [parallelum.com.br](https://parallelum.com.br/fipe/api/v1/).

## ✨ Funcionalidades

- Consulta de marcas de veículos (carros, motos e caminhões)
- Listagem de modelos por marca
- Busca de modelos por nome
- Consulta de preços médios por ano e modelo
- Exibição detalhada das informações do veículo

## 🛠️ Tecnologias Utilizadas

- Java 17+
- Spring Boot 3.x
- Maven (Gerenciador de dependências)
- Jackson (Processamento de JSON)
- API FIPE (https://parallelum.com.br/fipe/api/v1/)

## 🚀 Como Executar

### Pré-requisitos

- JDK 17 ou superior instalado
- Maven instalado (opcional, pois o projeto inclui o wrapper do Maven)
- Conexão com a internet para acessar a API da FIPE

### Executando a aplicação

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/tabela-fipe.git
   cd tabela-fipe
   ```

2. Execute a aplicação com Maven:
   ```bash
   ./mvnw spring-boot:run
   ```
   
   Ou, se preferir usando o Maven instalado:
   ```bash
   mvn spring-boot:run
   ```

3. Acesse o terminal interativo que será aberto e siga as instruções para realizar as consultas.

## 🖥️ Como Usar

1. Ao iniciar a aplicação, escolha o tipo de veículo desejado (Carro, Moto ou Caminhão)
2. Selecione a marca desejada na lista exibida
3. Escolha o modelo do veículo
4. Digite um trecho do nome do veículo para filtrar (opcional)
5. Selecione o código do modelo para ver os preços por ano
6. A aplicação exibirá os valores médios para cada ano disponível

## 📝 Estrutura do Projeto

```
src/main/java/br/com/projeto/TabelaFipe/
├── model/           # Classes de modelo
│   ├── Dados.java   # Classe para representar dados básicos
│   ├── Modelos.java # Classe para a lista de modelos
│   └── Veiculo.java # Classe com os detalhes do veículo
├── principal/       # Lógica principal da aplicação
│   └── Principal.java # Classe principal com o menu interativo
├── service/         # Serviços da aplicação
│   ├── ConverteDados.java # Conversor de JSON para objetos Java
│   └── ConsumoApi.java    # Cliente HTTP para consumir a API FIPE
└── TabelaFipeApplication.java # Classe de inicialização do Spring Boot
```

## 🙏 Agradecimentos

- À equipe da [Parallelum](https://parallelum.com.br/) por disponibilizar a API FIPE de forma gratuita
- À comunidade de código aberto por todas as bibliotecas utilizadas
