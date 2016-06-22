# Descrição

O Factory é um padrão de projeto de criação que tem como objetivo simplificar o processo de criação de objetos quando a lógica de criação dos mesmos é complexa.

# Exemplo

O exemplo criado no código fonte mostra a criação de uma `<div>` representando o item de um álbum em uma galeria de fotos. Geralmente nestes casos, o tamanho do item a ser criado depende da resolução da tela do usuário, pois ele pode estar usando um _Notebook_, _Tablet_ ou mesmo um _Spartphone_ para visualizar a galeria. Nestes casos a `<div>` deve ser criada com tamanho compatível com o dispositivo em uso. O padrão Factory pode resolver este problema.

No nosso exemplo, temos 3 Classes:
* `GalleryItem1024x768` que representa um item de uma galeria numa resolução de 1024x768 pixels.
* `GalleryItem800x600` que representa um item de uma galeria numa resolução de 800x600 pixels.
* `GalleryItem640x480` que representa um item de uma galeria numa resolução de 640x480 pixels.

Uma classe `GalleryItemFactory` foi criada para gerenciar qual classe deve ser criada dependendo da resolução da tela do usuário.
Esta classe  dispõe de um método `registerClass` que registra qualquer nova classe `GalleryItem...` para abranger novas resoluções de tela, e outro método `createGalleryItem` que é responsável por detectar a resolução de tela do usuário e encontrar a melhor classe correspondente para ser instanciada.

Num contexto real, o sistema do cliente apenas registraria as classes disponíveis na inicialização do sistema:

`var galleryItemFactory = new GalleryItemFactory();
galleryItemFactory.registerClass("1024x768", GalleryItem1024x768);
galleryItemFactory.registerClass("800x600", GalleryItem800x600);
galleryItemFactory.registerClass("640x480", GalleryItem640x480);`

e num lugar apropriado, apenas diria à classe _GalleryItemFactory_: "Ei! Crie um item de galeria de fotos pra mim!":

`var galleryItem = galleryItemFactory.createGalleryItem();`

Então a classe _GalleryItemFactory_ cuidaria de todo este processo.

# Vantagens e Desvantagens

Um padrão como o _Facotry_ apoia o princípio GRASP de alta coesão, já que cada classe teria um propósito bem definido para a criação dos objetos, melhorando e muito a manutenabilidade do sistema. Porém isso também aumenta e muito o numero de classes do sistema.

O exemplo pode ser conferido em `http://your host/factory/`.