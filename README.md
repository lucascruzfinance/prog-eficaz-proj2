# API de Imóveis

**[Português](#português) · [English](#english)**

## Português

API REST de imobiliária em **Flask e MySQL**, feita no **Projeto 2 da disciplina Programação Eficaz**
(Ciência da Computação, Insper, set/2026). A API segue o nível 3 do modelo de maturidade de Richardson
(HATEOAS), e as rotas têm testes em pytest.

### Endpoints

| Método | Rota | O que faz |
|---|---|---|
| GET | `/` | Verificação de saúde da API |
| GET | `/imoveis` | Lista os imóveis; aceita os filtros `?tipo=` ou `?cidade=` |
| GET | `/imoveis/<id>` | Busca um imóvel pelo id |
| POST | `/imoveis` | Cria um imóvel |
| PUT | `/imoveis/<id>` | Atualiza um imóvel |
| DELETE | `/imoveis/<id>` | Apaga um imóvel |

### Como rodar

1. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

2. Copie `.env.example` para `.env` e preencha os dados do seu MySQL. O exemplo usa um MySQL gerenciado
   (Aiven) com certificado SSL.
3. Suba a API:

   ```bash
   python main.py
   ```

### Testes

```bash
pytest test_main.py -v
```

Os testes simulam o banco com `unittest.mock`, então rodam sem MySQL.

### Códigos HTTP

| Ação | Código |
|---|---|
| Listagem com resultados | 200 OK |
| Busca por id encontrado | 200 OK |
| Criação de imóvel | 201 Created |
| Exclusão bem-sucedida | 204 No Content |
| Campo obrigatório ausente | 400 Bad Request |
| Recurso não encontrado | 404 Not Found |
| Erro de conexão com o banco | 500 Internal Server Error |

### HATEOAS (nível 3 de Richardson)

Cada resposta inclui `_links` com as ações disponíveis para o recurso, e o cliente navega pela API sem
conhecer as URLs de antemão:

```json
{
  "id": 1,
  "logradouro": "Rua A",
  "_links": {
    "self": "/imoveis/1",
    "imoveis": "/imoveis",
    "atualizar": {"href": "/imoveis/1", "method": "PUT"},
    "deletar": {"href": "/imoveis/1", "method": "DELETE"}
  }
}
```

### Deploy

Em set/2026, a API foi publicada numa instância EC2 da AWS (Ubuntu 22.04), com Gunicorn como servidor WSGI e
Nginx como proxy reverso. A instância não é mais mantida: em 27/11/2026 o endpoint respondia erro 500. Para
testar, rode localmente.

### Stack

Python · Flask · MySQL (`mysql-connector-python`) · python-dotenv · pytest · Gunicorn · Nginx · AWS EC2

## English

A real-estate REST API in **Flask and MySQL**, built for **Project 2 of the Effective Programming course**
(Computer Science, Insper, Sep/2026). It follows Richardson maturity level 3 (HATEOAS: every response carries
`_links` to the available actions), returns proper HTTP status codes and has route tests in pytest that mock
the database. It was deployed on AWS EC2 with Gunicorn and Nginx in Sep/2026; that instance is no longer
maintained, so run it locally (`pip install -r requirements.txt`, fill `.env` from `.env.example`,
`python main.py`).
