# Projeto CRUD - Gerenciamento de Produtos

Aplicação web full stack para cadastro, consulta, atualização e remoção (**CRUD** — *Create, Read, Update, Delete*) de produtos, composta por uma API REST em **FastAPI**, banco de dados **PostgreSQL**, interface web em **Streamlit** e orquestração via **Docker Compose**.

## Conceitos Fundamentais

- **CRUD:** representa as quatro operações básicas de persistência em sistemas que utilizam banco de dados: criar (`POST`), consultar (`GET`), atualizar (`PUT`) e remover (`DELETE`) registros.
- **ORM (Object-Relational Mapping):** técnica usada pelo **SQLAlchemy** para mapear tabelas relacionais em classes e objetos Python. Além de permitir escrever consultas usando métodos Python sem depender diretamente de SQL manual, o ORM utiliza queries parametrizadas que protegem a aplicação contra ataques de **SQL Injection**.

## Arquitetura

```mermaid
flowchart LR
    U["Usuário (Navegador)"] -->|http://localhost:8501| F["Frontend - Streamlit (:8501)"]
    U -->|http://localhost:8000/docs| B["Backend - FastAPI (:8000)"]
    F -->|http://backend:8000| B
    B -->|SQLAlchemy ORM| D[("PostgreSQL (:5432)")]
    D --- V[("Volume: postgres_data")]
```

Todos os serviços comunicam-se internamente pela rede Docker customizada `mynetwork`.

## Tecnologias Utilizadas

### Backend
- **FastAPI:** framework web moderno baseado em Starlette para construção de APIs em Python, com validação automática e documentação interativa via *type hints*.
- **Uvicorn:** servidor web ASGI assíncrono utilizado para executar a aplicação FastAPI.
- **SQLAlchemy:** ORM responsável pela comunicação com o PostgreSQL de forma agnóstica ao banco de dados.
- **Pydantic:** biblioteca de validação e serialização de dados utilizada para definir os contratos de entrada e saída da API.

### Frontend
- **Streamlit:** framework em Python para construção rápida da interface web interativa.
- **Requests:** biblioteca para realizar as chamadas HTTP do frontend para a API backend.
- **Pandas:** utilizada para estruturar e exibir os produtos retornados pela API em formato tabular.

### Infraestrutura e Dependências
- **Docker & Docker Compose:** containerização e orquestração dos serviços (`postgres`, `backend` e `frontend`).
- **Poetry:** gerenciamento de dependências locais via `pyproject.toml` e `poetry.lock`.

## Estrutura do Projeto

```text
projeto_crud/
├── backend/
│   ├── crud.py             # Funções de CRUD utilizando SQLAlchemy ORM
│   ├── database.py         # Configuração de conexão, engine e sessão do banco
│   ├── Dockerfile          # Imagem Docker e comando Uvicorn do backend
│   ├── main.py             # Inicialização das tabelas, app FastAPI e registro das rotas
│   ├── models.py           # Modelo ORM (tabela products)
│   ├── requirements.txt    # Dependências do backend no container
│   ├── router.py           # Endpoints da API (/products)
│   └── schemas.py          # Schemas e validações Pydantic
├── frontend/
│   ├── .streamlit/
│   │   └── config.toml     # Tema visual personalizado do Streamlit
│   ├── app.py              # Interface web com formulários e listagem de produtos
│   ├── Dockerfile          # Imagem Docker do frontend
│   ├── logo.png            # Logotipo exibido na interface
│   └── requirements.txt    # Dependências do frontend no container
├── docker-compose.yml      # Orquestração dos serviços (postgres, backend, frontend)
├── poetry.lock             # Lockfile de dependências gerenciado pelo Poetry
├── pyproject.toml          # Configuração do projeto Poetry
└── README.md               # Documentação do projeto
```

## Como cada arquivo do Backend funciona

1. **`database.py`:** define a URL de conexão (`POSTGRES_DATABASE_URL`), cria a ponte com o banco (`create_engine`), configura a fábrica de sessões (`SessionLocal`), declara a classe mãe dos modelos (`Base = declarative_base()`) e expõe o gerador de sessão `get_db()` para injeção nas rotas.
2. **`models.py`:** define a tabela `products` através da classe `ProductModel` (herdando de `Base`). Configura a chave primária `id` (`primary_key=True`), as colunas de produto e o timestamp automático `created_at` (`default=func.now()`).
3. **`schemas.py`:** separa os contratos de entrada e saída usando Pydantic:
   - `ProductBase`: campos e validações compartilhadas (`PositiveFloat`, `EmailStr` e validação da categoria permitida).
   - `ProductCreate`: schema recebido na criação de um produto.
   - `ProductResponse`: schema retornado pela API, incluindo `id`, `created_at` e `ConfigDict(from_attributes=True)` para conversão direta de objetos ORM.
   - `ProductUpdate`: schema de atualização com todos os campos opcionais.
4. **`crud.py`:** implementa as operações no banco (`get_product`, `get_products`, `create_product`, `update_product` e `delete_product`) usando a sessão `Session` do SQLAlchemy.
5. **`router.py`:** define os endpoints `/products/` com `APIRouter`, recebendo os schemas de entrada, injetando a sessão via `Depends(get_db)` e validando a saída com `response_model=ProductResponse`.
6. **`main.py`:** cria as tabelas no banco (`models.Base.metadata.create_all(bind=engine)`), instancia `app = FastAPI()` e inclui o `router` (sendo iniciado pelo `uvicorn` definido no `backend/Dockerfile`).

## Como o `docker-compose.yml` orquestra os serviços

- **`postgres`:** sobe o PostgreSQL oficial e persiste os dados no volume `postgres_data` (mapeado para `/var/lib/postgresql/data`), garantindo que os registros não sejam perdidos ao reiniciar os containers.
- **`backend`:** constrói a imagem a partir de `./backend/Dockerfile`, monta `./backend:/app` (refletindo alterações de código em tempo real), expõe a porta `8000`, recebe `DATABASE_URL` e declara `depends_on: postgres`.
- **`frontend`:** constrói a imagem a partir de `./frontend/Dockerfile`, monta `./frontend:/app` e expõe a porta `8501`.
- **`mynetwork`:** rede interna que permite ao `frontend` acessar a API via `http://backend:8000` e ao `backend` acessar o banco via host `postgres`.

## Funcionalidades do Frontend

A interface em Streamlit (`frontend/app.py`) consome a API e disponibiliza cinco seções interativas:

- **Adicionar um Novo Produto:** formulário com validação de preço positivo, seleção de categoria e e-mail do fornecedor.
- **Visualizar Produtos:** listagem de todos os produtos cadastrados em tabela.
- **Obter Detalhes de um Produto:** busca individual por `ID`.
- **Atualizar Produto:** formulário para editar informações de um produto existente por `ID`.
- **Deletar Produto:** remoção de produto pelo `ID`.

## Pré-requisitos

- [Docker](https://www.docker.com/) e **Docker Compose** instalados e em execução (no Windows, certifique-se de que o Docker Desktop esteja aberto com o motor ativo).

## Como Executar

1. Clone o repositório e acesse a pasta do projeto:
   ```bash
   git clone <url-do-repositorio>
   cd projeto_crud
   ```

2. Construa e suba os containers:
   ```bash
   docker compose up --build
   ```
   > Caso queira rodar em segundo plano, utilize `docker compose up -d --build`.

3. Acesse as interfaces no navegador:
   - **Frontend (Streamlit):** http://localhost:8501
   - **Documentação interativa da API (Swagger UI):** http://localhost:8000/docs

4. Para encerrar os containers:
   ```bash
   docker compose down
   ```
   > Os dados ficam salvos no volume `postgres_data`. Para apagar também o volume do banco ao encerrar, use `docker compose down -v`.

## Variáveis de Ambiente (Docker Compose)

Os serviços utilizam a seguinte configuração padrão definida no `docker-compose.yml`:

| Serviço | Variável | Valor Padrão |
| :--- | :--- | :--- |
| `postgres` | `POSTGRES_DB` | `mydatabase` |
| `postgres` | `POSTGRES_USER` | `user` |
| `postgres` | `POSTGRES_PASSWORD` | `password` |
| `backend` | `DATABASE_URL` | `postgresql://user:password@postgres/mydatabase` |

## Endpoints da API

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/products/` | Cadastra um novo produto |
| `GET` | `/products/` | Lista todos os produtos |
| `GET` | `/products/{product_id}` | Busca um produto pelo ID |
| `PUT` | `/products/{product_id}` | Atualiza os dados de um produto |
| `DELETE` | `/products/{product_id}` | Remove um produto pelo ID |

### Regras de Validação (`Product`)

- `name` (`str`): Nome do produto (obrigatório)
- `description` (`str`, opcional): Descrição do produto
- `price` (`float > 0`): Preço positivo do produto (obrigatório)
- `categoria` (`str`): Deve ser exatamente um dos valores permitidos:
  - `Eletrônico`
  - `Eletrodoméstico`
  - `Móveis`
  - `Roupas`
  - `Calçados`
- `email_fornecedor` (`EmailStr`): E-mail válido do fornecedor (obrigatório)

### Exemplo de Requisição e Resposta

**`POST /products/` (Request JSON):**
```json
{
  "name": "Notebook",
  "description": "Notebook 16GB RAM",
  "price": 4500.0,
  "categoria": "Eletrônico",
  "email_fornecedor": "fornecedor@exemplo.com"
}
```

**Resposta (`200 OK`):**
```json
{
  "name": "Notebook",
  "description": "Notebook 16GB RAM",
  "price": 4500.0,
  "categoria": "Eletrônico",
  "email_fornecedor": "fornecedor@exemplo.com",
  "id": 1,
  "created_at": "2026-12-12T12:00:00Z"
}
```

## Solução de Problemas Comuns

- **Erro ao conectar no daemon do Docker (`npipe:////./pipe/dockerDesktopLinuxEngine`):** abra o **Docker Desktop** e aguarde até que o status fique como *Engine running* antes de executar `docker compose up`.
- **Backend falha na primeira inicialização:** na primeira vez que o container `postgres` é criado, ele pode levar alguns segundos para aceitar conexões antes do `backend` iniciar. Caso ocorra erro de conexão, execute novamente:
  ```bash
  docker compose up backend
  ```

## Deploy na Nuvem (Em construção)

Para levar containers Docker para produção sem precisar gerenciar um cluster Kubernetes completo, uma alternativa planejada para evolução do projeto é o **AWS ECS (Amazon Elastic Container Service)** com **ECS Fargate**:

- **AWS ECS:** serviço gerenciado de orquestração de containers da AWS para escalar e manter containers disponíveis.
- **ECS Fargate:** modo *serverless* do ECS em que a AWS gerencia os servidores, balanceamento de carga e *auto scaling* sem exigir administração de instâncias EC2.
- **Conceitos principais:**
  - **Cluster:** agrupamento lógico onde os serviços e tarefas são executados.
  - **Task Definition:** arquivo de configuração (JSON) que define a imagem Docker, CPU/memória, variáveis de ambiente e volumes.
  - **Task:** instância em execução de uma *Task Definition*.
  - **Service:** gerencia um grupo de *Tasks*, mantendo a quantidade desejada em execução e integrando com balanceamento de carga.

## Autora

- **Ludmila Cunha**
