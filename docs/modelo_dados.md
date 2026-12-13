

# 5. Modelo de Dados

## Tabela: usuarios

Armazena os usuários do sistema.

| Campo | Tipo |
|---------|---------|
| id | PK |
| nome | VARCHAR |
| email | VARCHAR |
| senha | VARCHAR |
| perfil | VARCHAR |

---

## Tabela: produtos

Armazena os produtos inspecionados.

| Campo | Tipo |
|---------|---------|
| id | PK |
| numero_produto | VARCHAR |
| cliente | VARCHAR |
| qualidade | INTEGER |
| largura | DECIMAL |
| espessura | DECIMAL |
| peso | DECIMAL |

---

## Tabela: inspecoes

Armazena o resultado da inspeção dos produtos.

| Campo | Tipo |
|---------|---------|
| id | PK |
| produto_id | FK |
| inspetor_id | FK |
| data_inspecao | TIMESTAMP |
| observacao | TEXT |
| resultado | VARCHAR |

Resultados possíveis:

- APROVADO
- REPROVADO
- RETRABALHO

---

## Tabela: defeitos

Armazena os defeitos registrados durante uma inspeção.

| Campo | Tipo |
|---------|---------|
| id | PK |
| inspecao_id | FK |
| tipo_defeito | VARCHAR |
| intensidade | INTEGER |
| posicao | VARCHAR |
| percentual | DECIMAL |
| descricao | TEXT |

---

# Relacionamentos

- Um usuário pode realizar várias inspeções.
- Um produto pode possuir várias inspeções.
- Uma inspeção pode possuir vários defeitos.
- Todo defeito pertence a uma única inspeção.

---

# Consultas que o Sistema Deve Responder

- Produtos inspecionados hoje.
- Produtos aprovados hoje.
- Produtos reprovados hoje.
- Produtos enviados para retrabalho hoje.
- Histórico de inspeções de um produto.
- Defeitos mais frequentes do mês.
- Quantidade de inspeções por inspetor.
- Relatório diário de produção.

---

# Fora de Escopo

A primeira versão não contempla:

- Integração com ERP.
- Integração com MES.
- Inteligência Artificial.
- Funcionamento offline.
- Integração com sensores industriais.
- Integração com câmeras.
- Aplicativo mobile nativo.


