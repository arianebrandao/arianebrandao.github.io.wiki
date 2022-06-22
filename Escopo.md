Escopo do projeto

Menu principal
Objetivo do componente: fazer a navegação entre as páginas

Estrutura do menu:

    - Home
    - Projetos e portfólio
    - Blog
    - Sobre mim
   - Orçamento (Formulário de contato)

O menu deve aparecer em todas as páginas, sem exceção. 

Header destaque pessoal

Objetivo do componente: me apresentar aos usuários do site e também deixar as informações de contato acessíveis a todos.

Esse header aparece em todas as páginas com a seguinte estrutura:

    - Foto pessoal
    - Nome
    - Breve descrição
    - Links para contatos com seus respectivos ícones

Exceção: 
   - Acesso às páginas de postagem do blog
   - Acesso às páginas de projetos (portfólio) 




Home

Objetivo do componente: mostrar um breve resumo de tudo que o usuário poderá ter acesso no site (sobre mim, navegação entre páginas, alguns projetos e posts recentes).


 
A estrutura da home deve mostrar os projetos (portfólio) e posts do blog recentes:

Nessa página é necessário fazer a listagem da últimas postagens no blog;
Também é necessário listar os últimos 10 projetos cadastrados;


Projetos e Portfólio

Objetivo do componente: listar todos os projetos publicados (posts feitos na categoria ‘projetos’).

Estrutura: listar posts, mostrando o título com link para a postagem.



/project/:slug - Ver post de projeto 

Objetivo do componente: mostrar o post completo.

Estrutura: o header mostra a imagem de destaque, o título, data de postagem e botão com link para Demonstração (se houver) e botão com link para o Código Fonte (se houver). O conteúdo pode conter textos, imagens, listas e links.


Autor do post

Objetivo do componente: reforçar minha breve apresentação aos usuários e botões para compartilhar o projeto/post.

Estrutura: foto pessoal, nome, breve descrição, botões para compartilhar em redes sociais.


Blog

Objetivo do componente: listar todos os posts feitos na categoria ‘blog’, com o limite de 20 por página.

Estrutura: listar posts, mostrando título com link para a postagem.


/blog/:slug - Ver post de blog
Objetivo do componente: mostrar a postagem completa.

Estrutura: o header mostra o título, data de postagem e botão com link para Demonstração (se houver) e botão com link para o Código Fonte (se houver). A postagem possui uma imagem de destaque e o conteúdo que pode ter textos, imagens, listas e links.
(mesma imagem de /project/:slug)
Sobre mim

Objetivo do componente: ter apresentação pessoal mais detalhada, sobre carreira, estudos, experiências.

Estrutura: texto de apresentação, link para github e linkedin:




Contato (formulário | orçamento)

Objetivo do componente: entrar em contato por meio de formulário.

Estrutura: formulário para contato com campos: nome, email e mensagem.



Footer

Objetivo do componente: mostrar título e ano de atividade do site, principais tecnologias utilizadas e onde está hospedado.

Estrutura: parágrafos podendo ter texto e links e ícone.




Features futuras:
Tags para projetos e blog
Performance and SEO improvements
Conteúdo dinâmico para redes sociais, textos do ‘header’ e ‘sobre mim’ (CMS)
