# Organizador de Tarefas

Este é um aplicativo web que desenvolvi para estudar PHP orientado a objetos, organizando as tarefas de cada usuário.

Depois de se cadastrar e entrar, a pessoa cadastra suas tarefas com prioridade, prazo e lembrete, enxerga apenas as próprias tarefas e pode editar ou excluir cada uma. Na listagem, a prioridade aparece também pela cor: alta em vermelho, média em amarelo e baixa em verde — um detalhe simples que deixa a leitura bem mais rápida.

## Como construí

- PHP puro, com as classes `Usuario` e `Tarefa` em `model/`
- HTML e CSS nas telas de `view/` (`index.php` é o login; `menu.php`, o menu principal)
- Sessões do PHP (`$_SESSION`) guardando usuários e tarefas — neste estudo, preferi concentrar o aprendizado em POO e sessões, sem banco de dados

## Como rodar

Com o PHP instalado, na raiz do repositório:

```bash
php -S localhost:8000
```

Depois abra `http://localhost:8000/view/index.php`, cadastre um usuário e faça login. Também funciona em um servidor local como o XAMPP, colocando a pasta em `htdocs`.

Mantenho o projeto como registro dessa etapa de estudos — foi nele que pratiquei modelar classes, trabalhar com sessões e montar um fluxo completo de cadastro, login e gerenciamento.

Autor: Silvio Calixto da Silva — [LinkedIn](https://www.linkedin.com/in/silviocalixto/)
