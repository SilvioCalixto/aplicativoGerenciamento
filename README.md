# Organizador de Tarefas

Aplicativo web de estudo para organizar tarefas por usuário, feito em PHP orientado a objetos.

Depois de se cadastrar e entrar, o usuário cadastra tarefas com prioridade, prazo e lembrete, consulta apenas as suas tarefas e pode editar ou excluir cada uma. A prioridade muda a cor exibida na listagem (alta em vermelho, média em amarelo e baixa em verde).

## Stack e estrutura

- PHP puro, com classes `Usuario` e `Tarefa` em `model/`
- HTML e CSS nas telas de `view/` (`index.php` é o login; `menu.php`, o menu principal)
- Sessões do PHP (`$_SESSION`) guardam usuários e tarefas — não há banco de dados

## Como rodar

Com o PHP instalado, na raiz do repositório:

```bash
php -S localhost:8000
```

Depois abra `http://localhost:8000/view/index.php`, cadastre um usuário e faça login. Também funciona em um servidor local como o XAMPP, colocando a pasta em `htdocs`.

## Estado do projeto

Projeto de estudo/portfólio, sem manutenção ativa. Como tudo fica na sessão, os dados se perdem ao encerrá-la, e a senha é guardada em texto puro na sessão — ou seja, é um exercício de POO e sessões, não um sistema pronto para uso real.

Autor: Silvio Calixto da Silva — [LinkedIn](https://www.linkedin.com/in/silviocalixto/)
