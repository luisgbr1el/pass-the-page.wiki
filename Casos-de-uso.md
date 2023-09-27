|Caso|Descrição|
|-|-|
|Doar livro|Um usuário possui um livro que o mesmo já leu ou não lhe é mais necessário. O usuário então adiciona o livro na plataforma com suas informações (título, autor, editora, edição, sinopse, etc).|
|Enviar livro|O usuário proprietário do livro que outro usuário solicitou recebe uma notificação de que possui um usuário interessado no livro. O proprietário então terá acesso ao endereço do usuário e irá até a transportadora para enviar o livro.|

## Solicitar livro

**Pré-requisito:** ter em mente um título de livro.

**Ator principal:** Usuário.

**Interessados:** Usuário que deseja solicitar um livro.

**Garantia de sucesso:** O sistema receberá a solicitação do usuário.

### Fluxo principal:
1. Sistema recebe do usuário o título de um livro.
2. Sistema reconhece o livro e pede ao usuário para adicionar o autor, editora, edição, sinopse e etc.
3. Sistema adiciona a solicitação no perfil do usuário.

### Fluxo alternativo: 
1. O usuário informa um título de livro não reconhecido pelo sistema.
2. O usuário deve informar o título novamente, o corrigindo.