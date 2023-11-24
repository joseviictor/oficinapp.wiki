# Programa de Faturação para Oficina Mecânica em Python

## Descrição
Este programa foi desenvolvido com o objetivo de gerir o processo de faturação de serviços em oficinas mecânicas. Utiliza uma base de dados SQLite para armazenar informações sobre clientes, faturas, materiais, serviços, veículos e ordens de reparação.

## Estrutura do Projeto
O projeto está estruturado da seguinte forma:

### /src
- main.py: contém a lógica principal do programa.
- bd.py: contém as funções para conexão e operações CRUD na BD.
- clientes.py: contém função para inserção de novo cliente na BD.
- faturas.py: contém função para inserção de nova fatura na BD.
- io_terminal.py: contém funções para exibição de resultados no terminal e para interação do utilizador com a aplicação.
- ordens_reparacao.py: contém função para inserção de nova ordem de reparação na BD.
- servicos.py: contém função para inserção de novo serviço na BD.
- veiculos.py: contém função para inserção de novo veículo na BD.

### /resources
- OFICINA.db: Arquivo da base de dados SQLite.

### /docs
- Contém a documentação.

### README.md
- Contém a descrição sumária do projeto.

### requirements.txt
- Contém as bibliotecas a serem instaladas.

### .gitignore
- Contém os ficheiros a serem ignorados pelo git.

## Tabelas da Base de Dados

O programa utiliza as seguintes tabelas na base de dados SQLite:

1. CLIENTE: Armazena informações sobre os clientes da oficina.
1. FATURA: Contém dados relacionados às faturas geradas para os serviços.
1. MATERIAL: Registra informações sobre os materiais utilizados nos serviços.
1. SERVICO: Detalha os diferentes tipos de serviços oferecidos pela oficina.
1. VEICULO: Armazena dados dos veículos dos clientes.
1. ORDEM_REPARACAO: Registra as ordens de reparação associadas aos serviços realizados.

## Guia de Utilização

### Requisitos
- Python 9.12 instalado.
- Módulos necessários estão listados no arquivo requirements.txt.
- Banco de dados SQLite (database.db) está configurado e acessível.

### Execução
1. Clone o repositório para sua máquina local.
1. Certifique-se de ter instalado os requisitos especificados.
1. Execute o programa usando o comando: python main.py.
1. Siga as instruções fornecidas no terminal para interagir com o programa.
1. Ao realizar alterações no código, pode gerar nova documentação automática através do sphinx (No terminal: cd docs > .\make.bat html)

## Contribuições
Contribuições são bem-vindas! Sinta-se à vontade para abrir issues ou pull requests.

## Autores
Este projeto foi desenvolvido por José Victor Santos, Marco Figueira e Rodrigo Pimenta e é mantido pelos mesmos e por colaboradores.

## Licença
Este projeto está sob a licença MIT License. Consulte o arquivo LICENSE.md para mais detalhes.
