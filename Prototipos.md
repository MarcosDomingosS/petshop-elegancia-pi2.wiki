# Protótipo de Interfaces — Pet Shop Elegância

## Visão Geral
O protótipo estático do sistema **Pet Shop Elegância** foi concebido para validar a identidade visual, a organização das informações e o fluxo de navegação entre as principais telas previstas no modelo conceitual de dados.

* **Ferramentas utilizadas:** Google Stitch (concepção das interfaces), HTML5, CSS3 e Vite (estruturação e build do webapp estático).
* **Dados apresentados:** Fictícios/demonstrativos, alinhados às entidades documentadas no modelo conceitual (`CLIENTE`, `PET`, `SERVICO`, `UNIDADE`, `FUNCIONARIO` e `AGENDAMENTO`).

---

## Telas do Protótipo

1. **Página Inicial (`inicial.html` / `App.vue`)**
   * **Objetivo:** Apresentar o Pet Shop Elegância, destacar os principais serviços oferecidos (banho, tosa, consultas), exibir informações das unidades e servir como ponto de entrada para o fluxo de navegação.

2. **Cadastro / Acesso (`cadastro.html`)**
   * **Objetivo:** Simular o registro de novos tutores (`CLIENTE` / `USUARIO`) com campos demonstrativos (nome, CPF, e-mail, telefone e endereço) e o acesso à plataforma.

3. **Área do Cliente (`area-cliente.html`)**
   * **Objetivo:** Exibir o perfil do tutor autenticado e a listagem dos seus animais cadastrados (`PET`), apresentando nome, espécie, raça, data de nascimento e observações, além de atalhos para gerenciar pets e solicitar atendimentos.

4. **Novo Agendamento (`agendar.html`)**
   * **Objetivo:** Disponibilizar o formulário demonstrativo para marcação de serviços (`AGENDAMENTO`), permitindo selecionar o pet, o serviço desejado, a unidade de atendimento, o profissional responsável e a data/horário.

5. **Meus Agendamentos (`agendamentos.html`)**
   * **Objetivo:** Listar os agendamentos realizados pelo cliente, exibindo detalhes do atendimento (pet, serviço, unidade, profissional, data/hora) e o status atual (ex.: *Confirmado*, *Pendente*, *Concluído*).

---

## Fluxo de Navegação
1. O usuário acessa a **Página Inicial** para conhecer os serviços e unidades.
2. A partir do menu principal ou dos botões de ação, pode realizar seu **Cadastro** ou acessar a **Área do Cliente**.
3. Na **Área do Cliente**, visualiza seus dados e pets cadastrados e segue para a tela de **Agendar**.
4. Após preencher os dados na tela **Agendar**, acompanha o histórico e o status dos pedidos na tela **Meus Agendamentos**.
```[cite: 1, 2]

Se quiser ajustar algum detalhe do que você colocou dentro de cada tela (por exemplo, se `cadastro.html` também faz login ou se `area-cliente.html` tem alguma seção extra), é só me falar!