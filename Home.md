# Documentação do site da Lóng Technology

Esse site foi desenvolvido usando HTML, CSS e JS. Ele é One Page, então só tem um arquivo HTML. Todo o Java Script a gente usou em um mesmo arquivo. Já o CSS foi separado em diferentes arquivos, para melhor organização, cada um representando uma parte do site.
<br>
<br>
<img width="298" height="563" alt="image" src="https://github.com/user-attachments/assets/76701ff5-7acd-4982-89d4-fb93fd8bd262" />
<br>

## HTML incial
<img width="1039" height="272" alt="image" src="https://github.com/user-attachments/assets/51044e22-a874-4ccc-980f-3f86eeab147b" />
<br>
Nessa primeira parte colocamos o título do site, sendo ele o nome da empresa, chamamos o arquivo principal do CSS, definimos o idioma da página e o sistema de caractéres.

## Arquivo CSS principal
<img width="614" height="684" alt="image" src="https://github.com/user-attachments/assets/e17abb02-850a-478a-ae5e-c3aa091fad43" />
<br>
No arquivo CSS principal nós importamos todos os outros arquivos, pois é ele quem é chamado no HTML. Aqui também é definido a cor de fundo, a margem inicial e a transição da página.

## Variáveis do Java Script
<img width="851" height="306" alt="image" src="https://github.com/user-attachments/assets/a7522ff6-6034-4c5b-8a3f-57cb31b57c23" />
<br>
Nessa parte do código declaramos as variáveis que usaremos no decorrer dele. O JS foi feito todo em um único arquivo, então aqui temos variáveis para mudança de tema (claro ou escuro), incluindo a imagem de lua ou sol que aparece quando troca o tema, e as variáveis para mudar o idioma.
<br>
<br>

## Função de mudança de idiomas
A parte de mudança de idiomas é um tanto complexa. Primeiramente ela envolve o gerenciamento do estado da div para mudança de idiomas.
<br>
> **Esse é o código HTML da parte que muda o idioma:**
> <img width="998" height="614" alt="image" src="https://github.com/user-attachments/assets/e24e7d21-d024-4cb9-a5ee-5fd34ef237a2" />

***

> **Aqui, adicionamos o evento de click na "divIdiomas", esse evento muda o "estadoIdiomas" e chama a função que está na segunda foto.**
> <img width="1006" height="178" alt="image" src="https://github.com/user-attachments/assets/0260585c-ed77-40ec-9b35-172e09525d5e" />
> <br>
> <br>
> A função vai verificar qual o estado atual, vai remover e adicionar as classes, que possuem o código em CSS já definido, e mudar a imagem da seta de acordo com a necessidade do estado. Essa mudança da imagem também verifica se está no modo escuro ou claro, para mudar de forma correta.
> <img width="1272" height="727" alt="image" src="https://github.com/user-attachments/assets/ba645c06-36f7-467e-9633-609b2850b3e3" />

***

> **Esse é o código CSS das classes que são adicionadas:**
> <br>
> <img width="376" height="261" alt="image" src="https://github.com/user-attachments/assets/089487e7-4665-4f5f-a5ff-71735428bab5" />
> <br>
> Ele faz a div ficar totalmente visível no topo da página ou ela subir para fora da visão.
> <br>
> Apos clicar na div e fazer ela aparecer para o usuário, vão aparecer os três idiomas que nosso site traduz, português, inglês e mandarim. Quando o cliente clicar em cada um dos idiomas, aparece um sinal de "check" no idioma escolhido e a página é traduzida. Essa mudança no sinal também é feita com 

***

> **JS.**
> <br>
> <br>
> <img width="1025" height="418" alt="image" src="https://github.com/user-attachments/assets/c71b5703-9735-4dd1-baeb-f4baf6fbdc86" />
> <img width="976" height="413" alt="image" src="https://github.com/user-attachments/assets/521d6264-fe52-48ab-ae78-0cf38de3e4e7" />
> <img width="991" height="417" alt="image" src="https://github.com/user-attachments/assets/3f61fde5-8919-42cc-9236-51163ac54c7c" />
> <br>
> Cada uma dessas fotos representa o evento de click em cada idioma. Aqui também é adicionado e removido classes pro CSS para que fique visível ou não.

***

> **Esse é o código das classes.**
> <br>
> <img width="492" height="260" alt="image" src="https://github.com/user-attachments/assets/c0faace7-fe3a-4b72-8721-67bb993626c6" />

***

> **Por fim, é realizada a tradução de fato.**
> <br>
> No código em HTML usamos o "data-translation-key" para criar uma chave de tradução que vai ser manipulada no Java Script
> <br>
> <img width="799" height="280" alt="image" src="https://github.com/user-attachments/assets/239ea47d-e50c-4a9e-89c2-2b3cb8cc6eb0" />

***

> **Essa função funciona selecionando todos os atributos que possuem o "data-translation-key", pegando o idioma escolhido e buscando no array "traducoes" a tradução da chave para o idioma escolhido**
> <br>
> <img width="1251" height="792" alt="image" src="https://github.com/user-attachments/assets/2e16d1a1-ce32-433a-97a7-0a2e932d57f6" />
> <br>
> <br>
> Esse é o funcionamento do array "traducoes". Ele possui o objeto de cada idioma, e dento desse objeto é passado a chave de tradução, e o texto já na língua escolhida. Ai esse texto vai ser inserido por meio de um "innerHTML" na função "aplicarIdioma"
> <br>
> <img width="1269" height="756" alt="image" src="https://github.com/user-attachments/assets/8f454257-cb6a-47a7-9ee4-c8c5d08d53dc" />
> <img width="1185" height="659" alt="image" src="https://github.com/user-attachments/assets/d8f762b0-517d-4bf6-9b7a-2e3e06e2b45f" />


## Função de mudar o tema da página
> **Nós implementamos a mudança de tema (escuro ou claro) usando tanto o CSS quanto o JS. O JS foi usado para mudar as imagens adicionando no caminho delas "-escuro.png" ou "-claro.png"**
> <br>
> <br>
> <img width="1005" height="592" alt="image" src="https://github.com/user-attachments/assets/d819c4cf-277e-421e-90a7-fe33f184ee78" />

> ***

> **Essa mudança é feita ao clicar no ícone de lua ou sol que se encontra no menu do site:**
> <img width="618" height="41" alt="image" src="https://github.com/user-attachments/assets/4069fa93-6bea-46db-a9eb-0851fc5cb962" />

***

> **Ao clicar na imagem a função "aplicarTema" aplicar tema é chamada e executa a mudança das imagens e adiciona um "modo-escuro" na classe do body, que vai mudar a cor da página.**
> <img width="855" height="190" alt="image" src="https://github.com/user-attachments/assets/9cc34d28-9c58-47e4-90c7-a9c933ede332" />
> <br>


> ***

> Esse é como fica no arquivo CSS, esse código esta localizado no arquivo "escuro.css": 
> <img width="576" height="725" alt="image" src="https://github.com/user-attachments/assets/d5b0b7c1-07c8-44f8-952c-469898146eb8" />
> <br>
> Aqui só inverte as cores da página.

## Função de carrossel do portifólio
> HTML
> <img width="1268" height="587" alt="image" src="https://github.com/user-attachments/assets/4f779a99-de7b-4708-8fc9-5a3f12e5f9e4" />
> <img width="1104" height="613" alt="image" src="https://github.com/user-attachments/assets/0d3c5de7-b0df-45e6-8fc0-bf5490ad52cc" />
> <br>
> Esse é o código de dois dos items do portifólio. O primeiro usa o código padrão dos outros, já o segundo nós fizemos um pouco diferente, adicionamos uma imagem de um projeto bem maior do que a do computador propositalmente, para ajustar e permitir que o usuário de scroll como se estivesse vendo o site na tela de um computador mesmo. 

***

> CSS
> <br>
> Para conferirmos esse aspecto, usamos as seguintes classe no CSS:
> <br>
> <br>
> <img width="778" height="561" alt="image" src="https://github.com/user-attachments/assets/900d34c2-6e43-47ce-b8a3-e0f981d5513b" />

***

> JS
> <img width="1228" height="668" alt="image" src="https://github.com/user-attachments/assets/8af6ca8e-47ac-4b0b-bf9f-99a9d6a23b36" />
> <img width="882" height="757" alt="image" src="https://github.com/user-attachments/assets/63e61614-9945-4e2b-b78a-db2a6dc13289" />
> <br>
> Essa função é responsável por fazer o carrossel  do portifólio girar ao clicar no botão. Ela faz isso pegando o item correspondente ao índice atual, obtendo a sua posição horizontal e rolando suavemente ate ela, além disso ela atualiza o estado dos botões para permitir ou não que ele seja clicado mais uma vez.

## Transição dos cards de solução
Essa transição foi feita apenas utilizando HTML e CSS. Foi confeccionada por meio do "hover", propriedade do CSS que muda um elemento quando o mouse passa em cima.

> **Esse é código em HTML para o card:**
> <br>
> <img width="1155" height="648" alt="image" src="https://github.com/user-attachments/assets/83512740-e737-4217-95c8-63e6d05c0b3e" />
> <img width="1163" height="411" alt="image" src="https://github.com/user-attachments/assets/a99a8ba2-f267-4ed3-b311-e3155ff2283c" />
> <br>
> O código do card é dividido em duas divs, "conteudoAntes", que representa a parte que vai aparecer normalmente, e "conteudoHover", que vai aparecer apenas quando passar o mouse em cima.

***

> **Código em CSS para o card:**
> <br>
> <img width="826" height="721" alt="image" src="https://github.com/user-attachments/assets/88b19b43-9ebc-4ff9-b16b-51beba70f0ac" />
> <br>
> O CSS funciona deixando a parte do card visível ou invisível de acordo com o seu cursor do mouse. Além disso, colocamos um delay na transição para que quando o usuário tirar o mouse de cima, continuar aparecendo por um período de tempo antes de voltar à como ficava antes.

## Transição na parte das ferramentas
Essa transição também foi feita apenas utilizando HTML e CSS. Foi confeccionada por meio do "hover", propriedade do CSS que muda um elemento quando o mouse passa em cima.

> **Código em HTML:**
> <br>
> <img width="1216" height="677" alt="image" src="https://github.com/user-attachments/assets/ee0619a5-9ee4-4e84-8f0e-c51e4b4695b7" />
> <img width="1126" height="583" alt="image" src="https://github.com/user-attachments/assets/a42e553b-8407-41f6-9cd3-2b8763ef63b5" />
> <img width="549" height="67" alt="image" src="https://github.com/user-attachments/assets/c51afe23-51a3-424b-86c1-7300206df34c" />

***

> **Código em CSS:**
> <br>
> <img width="605" height="766" alt="image" src="https://github.com/user-attachments/assets/1473eaf1-00e3-4149-80c2-6c2bdb7e5cf1" />
> <br>
> Nós deixamos as imagens uma do lado da outra com o "display: flex". A "divCarrossel" tem largura de 200% pois ela contém a parte inicial e a parte que aparece com o hover, então ela tem que possuir o dobro do tamanho que deveria se fosse conter apenas uma parte. Ela tem um efeito de transição para deixar um visual melhor no site.
> <br>
> Por fim, quando passa o cursor do mouse por cima desse container, ele da um "transform: translateX(-50%);" na "divCarrossel" para mostrar a segunda parte das ferramentas.