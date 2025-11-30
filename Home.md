# Documentação do site da Lóng

<img width="298" height="563" alt="image" src="https://github.com/user-attachments/assets/76701ff5-7acd-4982-89d4-fb93fd8bd262" />
<br>
Esse site foi desenvolvido usando HTML, CSS e JS, ele é One Page, então só tem um arquivo HTML, todo o Java Script a gente usou em um mesmo arquivo, já o CSS foi separado em diferentes arquivos, para melhor organização, cada um representando uma parte do site.
<br>
<br>

## HTML
<img width="1039" height="272" alt="image" src="https://github.com/user-attachments/assets/51044e22-a874-4ccc-980f-3f86eeab147b" />
<br>
Nessa primeira parte colocamos o título do site, sendo ele o nome da empresa, chamamos o arquivo principal do CSS, definimos o idioma da página e o sistema de caractéres.

### Div Topo
<img width="1573" height="610" alt="image" src="https://github.com/user-attachments/assets/e4eebcbb-1592-4bde-870c-e73c063be93f" />
<img width="1202" height="553" alt="image" src="https://github.com/user-attachments/assets/ff5a07df-d34e-44f6-aa9e-19fae59420f1" />
<img width="1322" height="514" alt="image" src="https://github.com/user-attachments/assets/49a5c9e0-e540-4cbb-87ce-771b6e99be60" />
<br>
Essa div é responsável pelo menu superior do site, onde tem os links para as partes do site, tem a logo, possui também a parte de mudar o idioma e o tema da página.

### Section inicio
<img width="1519" height="695" alt="image" src="https://github.com/user-attachments/assets/c3eb8685-2e31-404f-86d8-b463d1108154" />
Essa Section representa a parte de início do site, onde tem uma frase slogan da nossa empresa, o dragão que é um dos nosso símbolos e uma div com as nossas redes sociais, sendo que o ícone da rede é um link "<a>" que direciona para a página da nossa rede social, usamos o 'target="_blank"' para que ele abra em uma nova guia ao invés de ir direto na do site.

### Div PorC
<img width="1283" height="581" alt="image" src="https://github.com/user-attachments/assets/da0eacd6-9ab6-4de9-912f-59ce401bc882" />
Essa div contém apenas uma parte que mostra o índice de satisfação dos clientes, quantos projetos foram concluídos e a quantidade de integrantes na nossa equipe.

### Section Soluções
<img width="1458" height="718" alt="image" src="https://github.com/user-attachments/assets/84e5dbb7-5630-4f73-b244-2c9af7be9c63" />
<br>
<br>


## Variáveis JS
<img width="851" height="306" alt="image" src="https://github.com/user-attachments/assets/a7522ff6-6034-4c5b-8a3f-57cb31b57c23" />
<br>
Como fizemos um arquivo único para o Java Script, essas são todas as variáveis que vão ser usadas no decorrer do código.

## Menu
<img width="1573" height="610" alt="image" src="https://github.com/user-attachments/assets/e4eebcbb-1592-4bde-870c-e73c063be93f" />
<img width="1202" height="553" alt="image" src="https://github.com/user-attachments/assets/ff5a07df-d34e-44f6-aa9e-19fae59420f1" />
<img width="1322" height="514" alt="image" src="https://github.com/user-attachments/assets/49a5c9e0-e540-4cbb-87ce-771b6e99be60" />
<br>
Essa div é responsável pelo menu superior do site, onde tem os links para as partes do site, tem a logo, possui também a parte de mudar o idioma e o tema da página.
<br>
Tem um arquivo de CSS só para o menu, para facilitar a manutenção e organização.


## Java Script
<img width="851" height="306" alt="image" src="https://github.com/user-attachments/assets/a7522ff6-6034-4c5b-8a3f-57cb31b57c23" />
<br>
Nessa parte do código declaramos as variáveis que usaremos no decorrer dele. O JS foi feito todo em um único arquivo, então aqui temos variáveis para mudança de tema (claro ou escuro), incluindo a imagem de lua ou sol que aparece quando troca o tema, e as variáveis para mudar o idioma.
<br>
<br>

### Função de mudança de idiomas
A parte de mudança de idiomas é um tanto complexa. Primeiramente ela envolve o gerenciamento do estado da div para mudança de idiomas.
<br>
<img width="998" height="614" alt="image" src="https://github.com/user-attachments/assets/e24e7d21-d024-4cb9-a5ee-5fd34ef237a2" />
<br>
Esse é o código HTML da parte que muda o idioma.
<br>
<br>
<img width="1006" height="178" alt="image" src="https://github.com/user-attachments/assets/0260585c-ed77-40ec-9b35-172e09525d5e" />
<img width="1272" height="727" alt="image" src="https://github.com/user-attachments/assets/ba645c06-36f7-467e-9633-609b2850b3e3" />
A primeira foto adiciona evento de click na "divIdiomas", esse evento muda o "estadoIdiomas" e chama a função que está na segunda foto.
<br>
A função vai verificar qual o estado atual, vai remover e adicionar as classes, que possuem o código em CSS já definido, e mudar a imagem da seta de acordo com a necessidade do estado. Essa mudança da imagem também verifica se está no modo escuro ou claro, para mudar de forma correta.
<br>
<img width="376" height="261" alt="image" src="https://github.com/user-attachments/assets/089487e7-4665-4f5f-a5ff-71735428bab5" />
<br>
Esse é o código CSS das classes que são adicionadas. Ele faz a div ficar totalmente visível no topo da página ou ela subir para fora da visão.
<br>
Apos clicar na div e fazer ela aparecer para o usuário, vão aparecer os três idiomas que nosso site traduz, português, inglês e mandarim. Quando o cliente clicar em cada um dos idiomas, aparece um sinal de "check" no idioma escolhido e a página é traduzida. Essa mudança no sinal também é feita com JS.
<br>
<br>
<img width="1025" height="418" alt="image" src="https://github.com/user-attachments/assets/c71b5703-9735-4dd1-baeb-f4baf6fbdc86" />
<img width="976" height="413" alt="image" src="https://github.com/user-attachments/assets/521d6264-fe52-48ab-ae78-0cf38de3e4e7" />
<img width="991" height="417" alt="image" src="https://github.com/user-attachments/assets/3f61fde5-8919-42cc-9236-51163ac54c7c" />
<br>
Cada uma dessas fotos representa o evento de click em cada idioma. Aqui também é adicionado e removido classes pro CSS para que fique visível ou não.
<br>
<br>
<img width="492" height="260" alt="image" src="https://github.com/user-attachments/assets/c0faace7-fe3a-4b72-8721-67bb993626c6" />
Esse é o código das classes.
<br>
<br>
Por fim, é realizada a tradução de fato. 
<br>
<br>
<img width="799" height="280" alt="image" src="https://github.com/user-attachments/assets/239ea47d-e50c-4a9e-89c2-2b3cb8cc6eb0" />
<br>
No código em HTML usamos o "data-translation-key" para criar uma chave de tradução que vai ser manipulada no Java Script.
<br>
<br>
<img width="1251" height="792" alt="image" src="https://github.com/user-attachments/assets/2e16d1a1-ce32-433a-97a7-0a2e932d57f6" />
<br>
Essa função funciona selecionando todos os atributos que possuem o "data-translation-key", pegando o idioma escolhido e buscando no array "traducoes" a tradução da chave para o idioma escolhido.
<br>
<br>
<img width="1269" height="756" alt="image" src="https://github.com/user-attachments/assets/8f454257-cb6a-47a7-9ee4-c8c5d08d53dc" />
<img width="1185" height="659" alt="image" src="https://github.com/user-attachments/assets/d8f762b0-517d-4bf6-9b7a-2e3e06e2b45f" />
Esse é o funcionamento do array "traducoes". Ele possui o objeto de cada idioma, e dento desse objeto é passado a chave de tradução, e o texto já na língua escolhida. Ai esse texto vai ser inserido por meio de um "innerHTML" na função "aplicarIdioma".

### Função de mudar o tema da página
Nós implementamos a mudança de tema (escuro ou claro) usando tanto o CSS quanto o JS. O JS foi usado para mudar as imagens adicionando no caminho delas "-escuro.png" ou "-claro.png"
<br>
<br>
<img width="1005" height="592" alt="image" src="https://github.com/user-attachments/assets/d819c4cf-277e-421e-90a7-fe33f184ee78" />
<br>
Essa mudança é feita ao clicar no ícone de lua ou sol que se encontra no menu do site.
<img width="618" height="41" alt="image" src="https://github.com/user-attachments/assets/4069fa93-6bea-46db-a9eb-0851fc5cb962" />
<img width="855" height="190" alt="image" src="https://github.com/user-attachments/assets/9cc34d28-9c58-47e4-90c7-a9c933ede332" />
<br>
Ao clicar na imagem a função "aplicarTema" aplicar tema é chamada e executa a mudança das imagens e adiciona um "modo-escuro" na classe do body, que vai mudar a cor da página.
<br>
<br>
<img width="576" height="725" alt="image" src="https://github.com/user-attachments/assets/d5b0b7c1-07c8-44f8-952c-469898146eb8" />
Esse é como fica no arquivo CSS, esse código esta localizado no arquivo "escuro.css". Aqui só inverte as cores da página.

### Função do carrossel do portifólio
<img width="1228" height="668" alt="image" src="https://github.com/user-attachments/assets/8af6ca8e-47ac-4b0b-bf9f-99a9d6a23b36" />
<img width="882" height="757" alt="image" src="https://github.com/user-attachments/assets/63e61614-9945-4e2b-b78a-db2a6dc13289" />
<br>
Essa função é responsável por fazer o carrossel  do portifólio girar ao clicar no botão. Ela faz isso pegando o item correspondente ao índice atual, obtendo a sua posição horizontal e rolando suavemente ate ela, além disso ela atualiza o estado dos botões para permitir ou não que ele seja clicado mais uma vez.
