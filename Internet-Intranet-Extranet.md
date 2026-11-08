# Conceito e Aplicação: Internet, Intranet e Extranet

O projeto usa **HTML, CSS e JavaScript** no front-end, **Java** no back-end e **SQL Server** no banco de dados.

| Ambiente | Equipe | Responsabilidade |
|---|---|---|
| 🌐 **Internet** | Lucas, Matheus, Pablo | Área pública: informações da empresa, serviços, unidades, contatos e realização de agendamentos. |
| 🏢 **Intranet** | Marcos, Ruan | Área interna para colaboradores: gerenciamento de agendamentos e demais informações administrativas. |
| 🤝 **Extranet** | Bianca, Felipe, Guilherme | Área para usuários externos autorizados: informações, solicitações, agendamentos e histórico de atendimento conforme permissões. |

## Integração
As três equipes utilizam o **mesmo back-end e o mesmo banco de dados**, garantindo comunicação entre os ambientes.

```
        ┌───────────┐   ┌───────────┐   ┌───────────┐
        │ Internet  │   │ Intranet  │   │ Extranet  │
        └─────┬─────┘   └─────┬─────┘   └─────┬─────┘
              └───────────────┼───────────────┘
                        ┌─────▼─────┐
                        │ Back-end  │  (Java)
                        └─────┬─────┘
                        ┌─────▼─────┐
                        │ SQL Server│
                        └───────────┘
```
