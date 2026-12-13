# Banco de Dados

Esta página documenta o modelo de dados do sistema Elegância Pet Shop. Nesta
etapa o banco **não está implementado**: o modelo foi levantado a partir dos
requisitos, regras de negócio e telas do protótipo, e servirá de base para a
implementação futura. As seções seguem a sequência: MER (17), dicionário de
dados (18), modelo físico (19) e script DDL (20, previsto para a implementação).

**Decisões do modelo:** *Unidade* e *Funcionário* existem por causa das duas
unidades com agendas próprias (RF06, RN05) e do painel da equipe (RF11 a RF14).
O histórico de atendimentos não é uma entidade, pois é a lista de agendamentos
concluídos. Pacote mensal e pontos de fidelidade ficam como evolução futura.

## 17. MER (Modelo Entidade-Relacionamento)

```mermaid
erDiagram
    CLIENTE ||--o{ PET : possui
    PET ||--o{ AGENDAMENTO : "é atendido em"
    SERVICO ||--o{ AGENDAMENTO : "é solicitado em"
    UNIDADE ||--o{ AGENDAMENTO : recebe
    UNIDADE ||--o{ FUNCIONARIO : emprega
    FUNCIONARIO |o--o{ AGENDAMENTO : trata
    USUARIO |o--o| CLIENTE : "acessa como cliente"
    USUARIO ||--o| FUNCIONARIO : "acessa como funcionário"

    CLIENTE {
        int id PK
        string nome
        string cpf
        string email
        string telefone
        string endereco
        date data_cadastro
        string status
    }
    PET {
        int id PK
        string nome
        string especie
        string raca
        date data_nascimento
        string observacoes
    }
    SERVICO {
        int id PK
        string nome
        string descricao
        decimal preco
        int duracao_minutos
    }
    UNIDADE {
        int id PK
        string nome
        string endereco
        string telefone
        time hora_abertura
        time hora_fechamento
    }
    AGENDAMENTO {
        int id PK
        datetime data_hora
        string status
        datetime data_solicitacao
        string observacoes
    }
    FUNCIONARIO {
        int id PK
        string nome
        string cargo
    }
    USUARIO {
        int id PK
        string email
        string senha_hash
        string perfil
    }
```

### Cardinalidades

| Relacionamento | Cardinalidade | Leitura |
|---|---|---|
| Cliente possui Pet | 1:N | Um cliente possui 0 ou N pets; cada pet pertence a 1 cliente |
| Pet é atendido em Agendamento | 1:N | Um pet tem 0 ou N agendamentos; cada agendamento é de 1 pet |
| Serviço é solicitado em Agendamento | 1:N | Um serviço está em 0 ou N agendamentos; cada agendamento tem 1 serviço |
| Unidade recebe Agendamento | 1:N | Uma unidade recebe 0 ou N agendamentos; cada agendamento ocorre em 1 unidade |
| Unidade emprega Funcionário | 1:N | Uma unidade emprega 0 ou N funcionários; cada funcionário atua em 1 unidade |
| Funcionário trata Agendamento | 1:N (opcional) | Um funcionário trata 0 ou N agendamentos; um agendamento é tratado por 0 ou 1 funcionário (o que confirmou, recusou ou concluiu) |
| Usuário acessa como Cliente | 1:1 (opcional) | Um cliente tem 0 ou 1 conta de acesso |
| Usuário acessa como Funcionário | 1:1 | Todo funcionário tem 1 conta de acesso |

O cliente de um agendamento é obtido pelo pet. O perfil Administrador é um usuário
com `perfil = 'administrador'`.

### Dados calculados (não são entidades)
- Idade do pet: calculada a partir de `data_nascimento`.
- Indicadores do painel (agendamentos do dia, confirmados, pendentes, clientes): contagens.
- Histórico de atendimentos: agendamentos do pet com status Concluído.

### Como as regras de negócio aparecem no modelo
| Regra | Onde fica |
|---|---|
| RN01 (2 h a 60 dias de antecedência) | Validação na aplicação, comparando `data_hora` e `data_solicitacao` |
| RN02 (mesmo pet, mesmo horário) | Restrição de unicidade em `(pet, data_hora)` |
| RN03 (cancelar com 24 h) | Validação na aplicação, comparando `data_hora` com o momento do cancelamento |
| RN04 (horário de funcionamento) | `hora_abertura` e `hora_fechamento` da UNIDADE |
| RN05 (agenda própria por unidade) | Relação AGENDAMENTO → UNIDADE |
| RN06 (mesma unidade, mesmo horário) | Restrição de unicidade em `(unidade, data_hora)` |

## 18. Dicionário de Dados

| Tabela | Coluna | Tipo | Nulo | Chave | Descrição |
|---|---|---|---|---|---|
| unidade | id | INT | Não | PK | Identificador |
| unidade | nome | VARCHAR(60) | Não | UK | Gonzaga ou Boqueirão |
| unidade | endereco | VARCHAR(200) | Não | | Endereço da unidade |
| unidade | telefone | VARCHAR(20) | Sim | | Telefone da unidade |
| unidade | hora_abertura | TIME | Não | | Início do funcionamento |
| unidade | hora_fechamento | TIME | Não | | Fim do funcionamento |
| usuario | id | INT | Não | PK | Identificador |
| usuario | email | VARCHAR(120) | Não | UK | Login |
| usuario | senha_hash | VARCHAR(255) | Não | | Senha criptografada (RNF01) |
| usuario | perfil | VARCHAR(20) | Não | | cliente, funcionario ou administrador |
| cliente | id | INT | Não | PK | Identificador |
| cliente | usuario_id | INT | Sim | FK, UK | Conta de acesso, se houver |
| cliente | nome | VARCHAR(120) | Não | | Nome completo |
| cliente | cpf | CHAR(11) | Não | UK | CPF, só números |
| cliente | email | VARCHAR(120) | Não | | E-mail de contato |
| cliente | telefone | VARCHAR(20) | Não | | Telefone ou WhatsApp |
| cliente | endereco | VARCHAR(200) | Sim | | Endereço |
| cliente | data_cadastro | DATE | Não | | Data do cadastro |
| cliente | status | VARCHAR(10) | Não | | Ativo ou Inativo |
| funcionario | id | INT | Não | PK | Identificador |
| funcionario | usuario_id | INT | Não | FK, UK | Conta de acesso |
| funcionario | unidade_id | INT | Não | FK | Unidade onde atua |
| funcionario | nome | VARCHAR(120) | Não | | Nome completo |
| funcionario | cargo | VARCHAR(60) | Sim | | Cargo ou função |
| pet | id | INT | Não | PK | Identificador |
| pet | cliente_id | INT | Não | FK | Tutor do pet |
| pet | nome | VARCHAR(60) | Não | | Nome do pet |
| pet | especie | VARCHAR(30) | Não | | Cachorro, Gato etc. |
| pet | raca | VARCHAR(60) | Sim | | Raça |
| pet | data_nascimento | DATE | Sim | | Base para calcular a idade |
| pet | observacoes | VARCHAR(500) | Sim | | Alertas de comportamento ou saúde |
| servico | id | INT | Não | PK | Identificador |
| servico | nome | VARCHAR(80) | Não | UK | Banho, Tosa, Consulta etc. |
| servico | descricao | VARCHAR(300) | Sim | | Descrição exibida no site (RF02) |
| servico | preco | DECIMAL(10,2) | Não | | Valor (RF02) |
| servico | duracao_minutos | INT | Não | | Duração estimada |
| agendamento | id | INT | Não | PK | Identificador |
| agendamento | pet_id | INT | Não | FK | Pet atendido |
| agendamento | servico_id | INT | Não | FK | Serviço solicitado |
| agendamento | unidade_id | INT | Não | FK | Unidade escolhida (RF06) |
| agendamento | funcionario_id | INT | Sim | FK | Quem tratou o pedido |
| agendamento | data_hora | DATETIME2 | Não | | Dia e horário marcados |
| agendamento | status | VARCHAR(15) | Não | | Pendente, Confirmado, Recusado, Cancelado ou Concluido |
| agendamento | data_solicitacao | DATETIME2 | Não | | Quando foi solicitado (RN01) |
| agendamento | observacoes | VARCHAR(300) | Sim | | Observações do cliente |

## 19. Modelo Físico

```mermaid
erDiagram
    UNIDADE ||--o{ AGENDAMENTO : recebe
    UNIDADE ||--o{ FUNCIONARIO : emprega
    CLIENTE ||--o{ PET : possui
    PET ||--o{ AGENDAMENTO : "é atendido em"
    SERVICO ||--o{ AGENDAMENTO : "é solicitado em"
    FUNCIONARIO |o--o{ AGENDAMENTO : trata
    USUARIO |o--o| CLIENTE : "acessa como cliente"
    USUARIO ||--o| FUNCIONARIO : "acessa como funcionário"

    UNIDADE {
        INT id PK
        VARCHAR(60) nome UK
        VARCHAR(200) endereco
        VARCHAR(20) telefone
        TIME hora_abertura
        TIME hora_fechamento
    }
    USUARIO {
        INT id PK
        VARCHAR(120) email UK
        VARCHAR(255) senha_hash
        VARCHAR(20) perfil
    }
    CLIENTE {
        INT id PK
        INT usuario_id FK, UK
        VARCHAR(120) nome
        CHAR(11) cpf UK
        VARCHAR(120) email
        VARCHAR(20) telefone
        VARCHAR(200) endereco
        DATE data_cadastro
        VARCHAR(10) status
    }
    FUNCIONARIO {
        INT id PK
        INT usuario_id FK, UK
        INT unidade_id FK
        VARCHAR(120) nome
        VARCHAR(60) cargo
    }
    PET {
        INT id PK
        INT cliente_id FK
        VARCHAR(60) nome
        VARCHAR(30) especie
        VARCHAR(60) raca
        DATE data_nascimento
        VARCHAR(500) observacoes
    }
    SERVICO {
        INT id PK
        VARCHAR(80) nome UK
        VARCHAR(300) descricao
        DECIMAL(10,2) preco
        INT duracao_minutos
    }
    AGENDAMENTO {
        INT id PK
        INT pet_id FK
        INT servico_id FK
        INT unidade_id FK
        INT funcionario_id FK
        DATETIME2 data_hora
        VARCHAR(15) status
        DATETIME2 data_solicitacao
        VARCHAR(300) observacoes
    }
```

### Diferença para o MER (seção 17)
O MER é o modelo **conceitual**: mostra só entidades, atributos e relacionamentos.
O modelo físico mostra como isso vira tabelas no SQL Server: tipos de dados,
chaves primárias (PK), chaves estrangeiras (FK) e chaves únicas (UK).

### Chaves estrangeiras
| Tabela | Coluna | Referencia |
|---|---|---|
| cliente | usuario_id | usuario(id) |
| funcionario | usuario_id | usuario(id) |
| funcionario | unidade_id | unidade(id) |
| pet | cliente_id | cliente(id) |
| agendamento | pet_id | pet(id) |
| agendamento | servico_id | servico(id) |
| agendamento | unidade_id | unidade(id) |
| agendamento | funcionario_id | funcionario(id) |

### Restrições adicionais (índices únicos)
- `(unidade_id, data_hora)` único para agendamentos ativos: regra RN06.
- `(pet_id, data_hora)` único para agendamentos ativos: regra RN02.

## 20. Script DDL
```sql
-- SQL Server
-- CREATE TABLE ...
```
