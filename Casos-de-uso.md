## 1. Resumidos
> Listagem de casos de uso resumidos.

### 1.1. Remover livro
- Selecione a aba "meu perfil";
- Selecione a opção "meus livros";
- Selecione a opção "doação";
- Selecione um dos livros da sua coleção de livros para doação e clique em remover;
- Informe qual o motivo da remoção (perdeu, vendeu, desistiu, etc).

### 1.2. Comentar livro
- selecione um livro (da aba explorar ou do perfil de algum usuário);
- clique em "comentários";
- clique em "escrever um comentário";
- escreva seus pensamentos acerca do livro (críticas, avaliações, gostos).
- clique em "publicar".

### 1.3. Avaliar livro recebido
- selecione a aba "meu perfil";
- selecione a opção "meus livros";
- selecione a opção "recebidos";
- escolha um de seus livros e o selecione;
- clique em "escrever avaliação";
- escreva seus pensamentos nos campos "condições do livro", "experiência na retirada" e "tempo de entrega";
- adicione suas considerações gerais;
- clique em enviar.

### 1.4. Adicionar livro em uma lista
- selecione a aba "explorar";
- escolha um livro de sua preferência e o selecione;
- clique no ícone "+" ao lado do título do livro;
- adicione o livro em uma lista já existente ou crie uma nova, a nomendo por exemplo como "livros lidos". A lista será exibida no seu perfil.


## 2. Informais
> Listagem de casos de uso informais.

### 2.1. Doar livro
Um usuário possui um livro que o mesmo já leu ou não lhe é mais necessário. O usuário então adiciona o livro na plataforma com suas informações (título, autor, editora, edição, sinopse, etc).

### 2.2. Enviar livro
O usuário proprietário do livro que outro usuário solicitou recebe uma notificação de que possui um usuário interessado no livro. O proprietário então terá acesso ao endereço do usuário e irá até a transportadora para enviar o livro.

### 2.3. Buscar livros disponíveis
O usuário pode pesquisar por livros disponíveis para doação, procurando tanto por títulos específicos quanto navegando por um tema e filtrando os resultados por gênero, autor, ou localização (proximidade do doador).

**Protótipo:**

<img src="https://github.com/luisgbr1el/pass-the-page/assets/62726888/84d85bad-ce0f-4691-a668-a44b503f228e" width="300px">

### 2.4. Chat entre usuários
Os usuários podem conversar entre si por meio de mensagems diretas dentro da plataforma, tanto para combinar detalhes sobre as doações quanto para criar amizades. A conversa pode ser iniciada quando os usuários seguirem um ao outro ou quando um usuário enviar solicitação de mensagem e o outro usuário aceitar.

## 3. Completos
> Listagem de casos de uso completos.

### 3.1. Fazer cadastro

**Pré-requisito:** Ter 18 anos ou mais.

**Ator principal:** Usuário.

**Interessados:** Usuário que deseja criar uma conta no Pass the Page.

**Garantia de sucesso:** O usuário será cadastrado no sistema.

**Fluxo principal:**
1. O usuário deve criar um nome de usuário.
2. O usuário deve informar seu endereço de _e-mail_;
3. O usuário deve criar uma senha para ser usada no _login_;
4. O usuário deve informar sua data de nascimento;
5. O usuário deve informar seu número de telefone.

**Fluxo alternativo:**
1. O usuário escolhe um nome de usuário que já está em uso;
     - O sistema deve pedir que o usuário digite um _username_ válido.
2. O usuário informa um endereço de _e-mail_ que já está sendo utilizando em outra conta;
     - O sistema deve informar o problema ao usuário e pedir que ele tente fazer _login_ na conta já existente.
3. O usuário informa uma senha fraca ou que não corresponda ao tamanho mínimo de caracteres;
     - O sistema deve informar o problema ao usuário e pedir que ele digite uma senha válida.
4. O usuário informa uma data de nascimento inválida ou que corresponda a menos de 18 anos;
     - O sistema deve informar o problema ao usuário e pedir que ele digite uma data de nascimento válida.
5. O usuário informa um número de telefone inválido ou que já está em uso.
     - O sistema deve informar o problema ao usuário e pedir que ele digite um número de telefone válido.

**Protótipo:**

<img src="https://github.com/luisgbr1el/pass-the-page/assets/62726888/b6fe769e-a023-4a51-8322-8d0bb12f052e" width="300px">

### 3.2. Editar perfil

**Pré-requisito:** Ter uma conta cadastrada no Pass the Page.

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

### 3.3. Visualizar informações do livro

**Pré-requisito:** Selecionar um livro dos resultados vindos da pesquisa realizada anteriormente.

**Ator principal:** Usuário.

**Interessados:** Usuário que deseja solicitar um livro.

**Garantia de sucesso:** O sistema mostrará as informações do livro anunciado.

**Fluxo principal:**
1. O usuário seleciona um livro dos resultados da pesquisa;
2. Sistema mostra as informações do livro contendo título, autor, edição, editora, ano, nome do proprietário, localização do proprietário, etc;

**Fluxo alternativo:**
1. O livro não existe mais no banco de dados ou já foi "resgatado" durante a busca feita pelo usuário.
     - O sistema deve mostrar a mensagem de que o livro não está mais disponível para "resgatar".

**Protótipo:**

<img src="https://github.com/luisgbr1el/pass-the-page/assets/62726888/a3583372-1b64-47f6-b62c-2676c74aac00" width="300px">

### 3.4. Excluir livro

**Pré-requisito:** Um livro ter sido doado.

**Ator principal:** Sistema.

**Interessados:** Usuário que vai receber os livros doados, pois não pode receber um livro que já foi repassado.

**Garantia de sucesso:** o livro será excluído do sistema/aba de livros disponíveis do usuário doador.

**Fluxo principal:** 
1. O sistema constata que o livro foi doado.
2. O livro é retirado pelo sistema das abas de livros disponíveis, tanto no perfil do usuário doador quanto das páginas de explorar.