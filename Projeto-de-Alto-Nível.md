O projeto de alto nível de uma aplicação web para gerenciar uma Lista de Tarefas é composto por 3 partes: Interface do Usuário (UI), API e Banco de dados. Vou abordar os 3 aspectos de forma mais detalhada:

## 🖥️ Interface do Usuário (UI)

Essa parte é responsável por desenvolver uma interface que os usuários possam interagir com a aplicação seja listando, criando, editando ou deletando tarefas.

* Componentes UI incluem:

  * Campos de textos para criar uma tarefa.
  * Botão para salvar tarefas.
  * Botão para editar tarefas.
  * Botão para deletar tarefas.
  * Tarefas salvas listadas e distribuídas em cards.
  * **Sistema de ordenação** por nome e data de criação (default).
  * **Sistema de busca dinâmica** pelo nome da tarefa.
  * Sistema de filtros pelo status da tarefa.
  * **Sistema de paginação** com número máximo de elementos por página e numero de páginas.

* Interações com a aplicação:

  * Usuário clica para criar novas tarefas e salvar.
  * Usuário visualiza uma lista das tarefas salvas.
  * Usuário clica na tarefa e vê o corpo completo da mesma com descrição e a data de sua criação.
  * Usuário pode clicar para deletar uma tarefa.
  * Usuário pode clicar para editar e salvar as alterações em uma tarefa.
  * Usuário pode clicar para ordenar a listagem das tarefas por nome e data de criação.
  * Usuário pode selecionar por qual página ele quer navegar.

* Design

Na idealização e construção do design da aplicação foi utilizada como inspiração a própria identidade visual da Keevo. Tanto as cores e tipografia, quanto a logo, que recebeu uma releitura que faz alusão à original, foram cuidadosamente escolhidos para manter a essência dos softwares desenvolvidos pela empresa, garantindo uma experiência visual consistente e alinhada com a marca.

<p align="center">
  <img src="https://github.com/user-attachments/assets/83e94b82-e343-4888-b9a6-7fbc88494bcb" >
</p>

## 🌐 API

* A Api é responsável por gerenciar os requests e responses entre o cliente (user's browser) e o banco de dados.

* A Api foi construída para lidar com um CRUD (Create, Read, Update, Delete) para manipular as tarefas.

* Utiliza o **Swagger** para a documentação e teste da Api.

* Utiliza o **Docker** para a conteinerização da Api e do banco de dados.

* Interações com a Api:

  * Recebendo da parte do cliente requisições get, post, put, ou delete para manipular as tarefas.
  * Lidando com as operações correspondentes no banco de dados (e.g., inserindo uma nova tarefa, deletando uma tarefa, etc), e retornando as respostas proporcionais.

## 🗄️ Banco de Dados

* O banco de dados armazena todas as tarefas salvas com base no data model.

* Utilizando um banco de dados relacional como o PostgreSQL

* Interações com o Banco de dados:

  * Armazenando novas tarefas criadas pelo usuário.
  * Retornando as tarefas salvas pelo usuário em sua interface.
  * Deletando ou editando as notas quando solicitado pelo usuário.
