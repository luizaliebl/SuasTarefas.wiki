# Detalhamento dos Casos de Uso

## Cadastrar Conta
* Objetivo: Cadastrar um novo usuário.
* Dados: Nome, e-mail e senha.
* Atores: Novo usuário da aplicação.
* Pré-condições: Ter uma conta de e-mail ativa e acessível.
* Pós-condições: Após o preenchimento de todos os campos, os valores são salvos no banco de dados, sendo possível realizar o login com o e-mail e senha informados. 

## Fazer Login
* Objetivo: Fazer login na aplicação.
* Dados: E-mail e senha.
* Atores: Usuário da aplicação.
* Pré-condições: Ter uma cadastro ativo.
* Pós-condições: Após a validação dos dados, o usuário será redirecionado à tela contendo as tarefas.

## Alterar Conta
* Objetivo: Alterar o cadastro da conta.
* Dados: Nome, e-mail e senha.
* Atores: Usuário da aplicação.
* Pré-condições: Ter uma cadastro ativo, estar logado na aplicação e preencher todos os campos.
* Pós-condições: As informações do usuário serão alteradas.

## Sair da Conta
* Objetivo: Encerrar a sessão de login atual.
* Dados: -
* Atores: Usuário da aplicação.
* Pré-condições: Ter uma cadastro ativo e estar logado na aplicação.
* Pós-condições: A sessão será encerrada e o usuário será redirecionado para a tela de login.

## Excluir Conta
* Objetivo: Excluir o cadastro da conta.
* Dados: -
* Atores: Usuário da aplicação.
* Pré-condições: Ter uma cadastro ativo e estar logado na aplicação.
* Pós-condições: Os dados do usuário e suas respectivas tarefas serão excluídas, e o usuário será redirecionado para a tela de login.

## Cadastrar tarefa
* Objetivo: Cadastrar uma nova tarefa.
* Dados: Texto da tarefa.
* Atores: Usuário da aplicação.
* Pré-condições: Ter uma cadastro ativo, estar logado na aplicação e descrever a nova tarefa.
* Pós-condições: A nova tarefa será salva e relacionada com o usuário logado. 

## Alterar tarefa
* Objetivo: Alterar uma tarefa existente.
* Dados: Identificador da tarefa e novo texto da tarefa.
* Atores: Usuário da aplicação.
* Pré-condições: Ter uma cadastro ativo, estar logado na aplicação e descrever a nova texto da tarefa.
* Pós-condições: A tarefa terá a sua descrição alterada.

## Excluir tarefa
* Objetivo: Excluir uma tarefa existente.
* Dados: Identificador da tarefa.
* Atores: Usuário da aplicação.
* Pré-condições: Ter uma cadastro ativo, estar logado na aplicação e estar com a tarefa selecionada.
* Pós-condições: A tarefa será excluída.