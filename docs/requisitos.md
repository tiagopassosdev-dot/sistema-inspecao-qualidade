# Sistema de Inspeção de Qualidade

## Visão Geral

O Sistema de Inspeção de Qualidade tem como objetivo registrar inspeções realizadas em produtos industriais, controlar defeitos encontrados e auxiliar na decisão de aprovação, reprovação ou retrabalho dos produtos.

O sistema foi concebido para substituir controles realizados em papel ou planilhas, garantindo rastreabilidade das inspeções e geração de relatórios gerenciais.

---

# 1. Requisitos Funcionais

## RF01 – Autenticação e Controle de Acesso

O sistema deve permitir acesso por login e senha.

### Inspetor

Permissões:

- Registrar inspeções.
- Registrar defeitos.
- Aprovar produtos.
- Reprovar produtos.
- Direcionar produtos para retrabalho.
- Editar apenas suas próprias inspeções em até 3 dias após o registro.

### Coordenador

Permissões:

- Consultar todas as inspeções.
- Editar qualquer inspeção.
- Consultar indicadores e relatórios.

### Administrador

Permissões:

- Gerenciar usuários.
- Alterar permissões.
- Configurar parâmetros do sistema.

---

## RF02 – Cadastro de Produtos

O sistema deve permitir o cadastro de produtos contendo:

- Número único do produto.
- Cliente.
- Qualidade (1, 2 ou 3).
- Largura.
- Espessura.
- Peso.

---

## RF03 – Registro de Inspeção

O inspetor deve registrar uma inspeção informando:

- Produto inspecionado.
- Data e hora.
- Observações.
- Resultado da inspeção.

Resultados possíveis:

- Aprovado
- Reprovado
- Retrabalho

---

## RF04 – Registro de Defeitos

Durante a inspeção o inspetor pode registrar um ou mais defeitos contendo:

- Tipo de defeito.
- Intensidade (1 a 5).
- Posição do defeito.
- Percentual afetado.
- Descrição.

---

## RF05 – Validação da Qualidade

O sistema deve validar automaticamente as regras de qualidade.

### Qualidade 1

Aceita defeitos com intensidade:

- 1
- 2

Tolerância:

- Até 3% de defeitos acima da intensidade 2.

### Qualidade 2

Aceita defeitos com intensidade:

- 1
- 2
- 3

Tolerância:

- Até 3% de defeitos acima da intensidade 3.

### Qualidade 3

Aceita defeitos com intensidade:

- 1
- 2
- 3
- 4

Tolerância:

- Até 3% de defeitos acima da intensidade 4.

---

## RF06 – Consulta de Inspeções

O sistema deve permitir pesquisa por:

- Número do produto.
- Cliente.
- Qualidade.
- Data da inspeção.
- Resultado.
- Tipo de defeito.

---

## RF07 – Dashboard

O sistema deve apresentar indicadores contendo:

- Produtos inspecionados no dia.
- Produtos aprovados.
- Produtos reprovados.
- Produtos enviados para retrabalho.
- Defeitos mais frequentes.

---

## RF08 – Relatórios

O sistema deve permitir gerar relatórios contendo:

- Produtos inspecionados por período.
- Produtos aprovados por período.
- Produtos reprovados por período.
- Produtos retrabalhados por período.
- Defeitos registrados por período.

Os relatórios deverão poder ser exportados para Excel.

---

# 2. Requisitos Não Funcionais

## RNF01 – Desempenho

O sistema deve responder às operações em até 3 segundos.

---

## RNF02 – Compatibilidade

O sistema deve funcionar em:

- Tablets Android.
- Computadores desktop.

---

## RNF03 – Segurança

A sessão do usuário deve expirar após 15 minutos de inatividade.

---

## RNF04 – Disponibilidade

O sistema deverá estar disponível durante o horário produtivo da empresa.

---

# 3. Atores

## Inspetor

Responsável por executar e registrar as inspeções dos produtos.

Objetivos:

- Registrar inspeções.
- Registrar defeitos.
- Aprovar produtos.
- Reprovar produtos.
- Direcionar produtos para retrabalho.

Não pode:

- Editar inspeções de outros inspetores.

---

## Coordenador

Responsável pelo acompanhamento das inspeções.

Objetivos:

- Consultar inspeções.
- Editar inspeções.
- Gerar relatórios.
- Acompanhar indicadores.

Não pode:

- Gerenciar usuários.

---

## Administrador

Responsável pela administração do sistema.

Objetivos:

- Gerenciar usuários.
- Definir permissões.
- Manter o funcionamento do sistema.

---

# 4. Casos de Uso

## UC01 – Registrar Inspeção

**Ator Principal:** Inspetor

### Fluxo Principal

1. Seleciona o produto.
2. Visualiza os dados do produto.
3. Registra os defeitos encontrados.
4. Informa observações.
5. Define o resultado da inspeção.
6. Salva a inspeção.

### Pós-condição

A inspeção é registrada no sistema.

---

## UC02 – Registrar Defeito

**Ator Principal:** Inspetor

### Fluxo Principal

1. Seleciona a inspeção.
2. Informa o tipo do defeito.
3. Informa a intensidade.
4. Informa a posição.
5. Informa o percentual afetado.
6. Salva o defeito.

### Pós-condição

O defeito é vinculado à inspeção.

---

## UC03 – Consultar Produto

**Ator Principal:** Inspetor ou Coordenador

### Fluxo Principal

1. Pesquisa o número do produto.
2. Visualiza seus dados.
3. Visualiza inspeções realizadas.
4. Visualiza defeitos registrados.

### Pós-condição

O histórico do produto é exibido.

---

## UC04 – Emitir Relatório Diário

**Ator Principal:** Coordenador

### Fluxo Principal

1. Seleciona a data desejada.
2. Gera relatório.
3. Visualiza resultados.
4. Exporta para Excel.

### Pós-condição

Relatório disponível para consulta.
