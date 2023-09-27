## 1. Resumidos
> Listagem de casos de uso resumidos.
- ...

## 2. Informais
> Listagem de casos de uso informais.

### 2.1. Doar livro
Um usuário possui um livro que o mesmo já leu ou não lhe é mais necessário. O usuário então adiciona o livro na plataforma com suas informações (título, autor, editora, edição, sinopse, etc).

### 2.2. Enviar livro
O usuário proprietário do livro que outro usuário solicitou recebe uma notificação de que possui um usuário interessado no livro. O proprietário então terá acesso ao endereço do usuário e irá até a transportadora para enviar o livro.

## 3. Completos
> Listagem de casos de uso completos.

### 3.1. Solicitar livro

**Pré-requisito:** ter em mente um título de livro.

**Ator principal:** Usuário.

**Interessados:** Usuário que deseja solicitar um livro.

**Garantia de sucesso:** O sistema receberá a solicitação do usuário.

**Fluxo principal:**
1. Sistema recebe do usuário o título de um livro;
2. Sistema reconhece o livro e pede ao usuário para adicionar o autor, editora, edição, sinopse e etc;
3. Sistema adiciona a solicitação no perfil do usuário.

**Fluxo alternativo:**
1. O usuário informa um título de livro não reconhecido pelo sistema.
     - O usuário deve informar o título novamente, o corrigindo.

### 3.2. Editar perfil

**Pré-requisito:** ter uma conta cadastrada no Pass the Page.

**Ator principal:** Usuário.

**Interessados:** Usuários que desejam adicionar ou editar informações da sua conta.

**Garantia de sucesso:** As alterações feitas pelo usuário serão salvas.

**Fluxo principal:**
1. O usuário faz login na sua conta e seleciona a opção de editar perfil;
2. O usuário altera sua foto de perfil, seu _nickname_ (nome de usuário), adiciona ou modifica seu endereço residencial, etc.

**Fluxo alternativo:**
1. O usuário seleciona um formato de arquivo inválido para adicionar como foto de perfil;
     - O usuário deve escolher outra imagem.
2. O usuário adiciona um endereço não reconhecido.
     - O usuário deve informar um endereço novo e válido.