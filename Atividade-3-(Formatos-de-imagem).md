# Semana 3: Online - Teoria (Formatos de imagem)

Atividade em grupo de até 4 pessoas.

`**Enunciado**`

`Nessa semana, vimos que os processos de amostragem e quantização são realizados para converter dados contínuos (capturados por sensores de aquisição de imagens) em dados discretos, resultando na geração de imagens digitais.`

`A discretização converte uma função contínua f(s, t) em uma matriz bidimensional f(x, y) com MxN elementos, sendo:`

    `M: Número de linhas da imagem.`
    `N: Número de colunas da imagem.`
    `(x, y): Coordenadas discretas.`
    `x = 0, 1, 2, …, M – 1.`
    `y = 0, 1, 2, …, N – 1.`

`Cada elemento da matriz bidimensional (e da imagem digital) corresponde a um pixel.`

`No entanto, quando trabalhamos com arquivos de imagem (isto é, o conteúdo desses arquivos é interpretado como a representação de uma imagem digital), eles raramente armazenam apenas as informações dos pixels que formam a imagem.`

`Sabendo disso, escolha um formato de arquivo de imagem e descreva como o conteúdo do arquivo é organizado. Na descrição, detalhe as principais seções do formato de arquivo de imagem escolhido.`

`Lembre-se de incluir todas as referências consultadas (livros, links de artigos, vídeos, etc.) e identificar todas as pessoas do grupo.`

`Publique o resultado dessa atividade no blog.`

`**Dica:**`
`O livro “Encyclopedia of Graphics File Formats” (Murray e vanRyper, 1996) é uma ótima referência e está disponível online sob licença Creative Commons.`

`**Entrega**`

`Quando? Entregar até 19/03/2024 23:59`
`Como? Uma pessoa integrante do grupo deve enviar um e-mail para o professor com as informações a seguir:`
`Assunto (por favor, coloque exatamente esse texto no assunto do e-mail!): [CompVis07N-2024-1] Entrega da atividade: Semana 3 (Formatos de imagem)`
`Corpo do e-mail: inclua a URL de onde o resultado desta atividade foi publicado (incluindo os desafios opcionais, caso aplicável).`

## **RESPOSTA**

### Caio Sampaio - RA 10391053
### Guilherme Picoli - RA 10389843

# GIF

O Graphics Interchange Format (GIF) é um formato do tipo Bitmap, com coloração de 8 bits, que utiliza o compressor LZW. Ele foi criado com o objetivo de facilitar a transferência e o armazenamento online de imagens, permitindo a inclusão de múltiplas imagens em um único arquivo, sendo amplamente suportado em diversas plataformas e sistemas, como MS-DOS, Macintosh,UNIX e Amiga.

Com isso, o GIF é baseado em Stream de dados (stream-based), consistindo em uma série de pacotes de dados chamados blocos, que devem ser lidos como um fluxo contínuo de dados. Esses blocos podem ser encontrados em qualquer lugar dentro do arquivo, o que torna difícil encapsular todas as possíveis disposições de dados GIF em estruturas C. Existem várias categorias de blocos, como Graphics Control block, Comment Extension e Application Extension blocks, cada um com diferentes tipos de blocos definidos, sendo o Bitmap um bloco de dados de imagem. Em adição, podem existir sub-blocos, cada um representado por um byte contador, podendo ir de 1 a 255, indicando o número de bytes a seguir, uma sequência de sub-blocos é determinada pelo byte contador sendo igual a zero. 

Além disso, este formato é capaz de armazenar dados de bitmap com profundidades de pixel de 1 a 8 bits, usando o modelo de cor RGB e dados de paleta. Embora possa armazenar várias imagens por arquivo, essa capacidade é pouco utilizada, e muitos visualizadores de arquivos GIF não suportam a exibição de múltiplas imagens. Ademais, os dados de imagem em um arquivo GIF são sempre comprimidos com LZW, um algoritmo que reduz o tamanho dos dados em até 40%.

Desse modo, o GIF, em ambas revisões (GIF87a e GIF89a), possui as seguintes seções: cabeçalho e tabela de cores (cabeçalho, descritor lógico de tela e tabela global de cores), imagens (descritor local de imagem, tabela local de cores e dados da imagem) e trailer (indica o final do fluxo de dados do GIF).

![1](https://github.com/CaioSampaio/Computa-o-Visual-07N-2024/assets/39320152/9307d30b-7472-4052-a614-c3a430d26f62)

 Figura GIF-1 de Encyclopedia of Graphics File Formats (Murray e vanRyper, 1996).

## Exemplo de GIF

![tenor (1)](https://github.com/CaioSampaio/Computa-o-Visual-07N-2024/assets/83010918/c8f6c410-3977-45a9-bbef-60d12abfe3f2)
- The Office S4-E8
## Referencias

* Murray, James D., and vanRyper, William. Encyclopedia of Graphics File Formats. O'REILLY & AssociATES, INc., CA, USA, 2nd Edition, 1996.
* The Office S4-E8. Disponível em <https://tenor.com/pt-BR/view/the-office-gif-26388513>. Acesso em: 15 de março de 2024.


