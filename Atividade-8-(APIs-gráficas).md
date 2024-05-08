# Semana 11: Online - Teoria (APIs gráficas)

`Atividade em grupo de até 4 pessoas.`

`**Enunciado**`

`Faça uma pesquisa sobre APIs gráficas e elabore um texto descrevendo os resultados da pesquisa.`

`O seu texto deve conter:`

       Uma breve descrição da API gráfica que você selecionou para a pesquisa;
       Como a pipeline é documentada pelos desenvolvedores da API;
       Quais linguagens de shading (shaders) são suportadas pela API;
       Um exemplo de código que demonstra o uso da API (pode ser um “Hello, World!” gráfico – renderizar um triângulo na tela);
       Um exemplo de código de shader suportado pela API;
       A descrição de um exemplo de aplicação que usa a API.

`Lembre-se de incluir todas as referências consultadas (livros, links de artigos, vídeos, etc.) e identificar todas as pessoas do grupo.`

`Publique o resultado dessa atividade no blog.`

## **RESPOSTA**

### Caio Sampaio - RA 10391053
### Guilherme Picoli - RA 10389843

### Uma breve descrição da API gráfica que você selecionou para a pesquisa

A API gráfica Direct3D 11 é parte do DirectX, oferecendo suporte para gráficos 3D de alto desempenho. Ele permite a criação de jogos e outros aplicativos multimídia de alta qualidade, aproveitando a capacidade de processamento gráfico dos dispositivos modernos. O Direct3D 11 introduziu melhorias significativas em relação às versões anteriores, incluindo suporte para shaders programáveis, permitindo maior flexibilidade na manipulação de gráficos e sombras, além de otimizações de desempenho e eficiência energética.

O Direct3D 11 inclui vários elementos principais, como a definição de dispositivos e contextos de dispositivo, recursos gráficos, pipeline de elementos gráficos, sombreadores de computação (DirectCompute), e tecnologias de renderização avançadas. Além disso, o Direct3D 11 suporta a criação de sombreadores programáveis, escritos em HLSL (High-Level Shading Language), permitindo a personalização extensiva do processo de renderização.

Além disso, a API também oferece compatibilidade com hardware de níveis 9 e 10, permitindo que desenvolvedores direcionem recursos para dispositivos mais antigos enquanto ainda aproveitam as funcionalidades avançadas da Direct3D 11. Isso é feito através do conceito de "nível de recurso", que permite que o aplicativo seja executado em diferentes níveis de hardware sem necessidade de recompilação do código. Ademais, ela é projetada para ser usada em conjunto com outras APIs do DirectX, como Direct2D para gráficos 2D, DirectWrite para renderização de texto, e DirectCompute para computação de propósito geral em GPUs. Isso permite a criação de aplicativos multimídia complexos que combinam gráficos 2D e 3D, sombra, e processamento de dados em tempo real.

Desse modo, o Direct3D 11 é uma API flexível para desenvolvimento de gráficos 3D, oferecendo uma ampla gama de recursos e opções de personalização para criar experiências gráficas de alta qualidade em jogos e aplicativos multimídia.

### Como a pipeline é documentada pelos desenvolvedores da API

A pipeline é documentada por meio de um diagrama, como mostrado na figura 1, que mostra o fluxo de dados da entrada à saída através de cada estágio programável. Complementarmente, a documentação possui uma tabela explicando cada elemento do diagrama. Assim, podemos verificar que: 
* O primeiro estágio no pipeline é o de Montagem de Entrada; 
* Desse modo, os dados de entrada seguem para o estágio do Vertex Shader, responsável por processar os vértices do montador de entrada e realizar operações por vértice como transformações, skinning, morphing e iluminação por vértice; 
* Depois segue para o estágio Hull Shader, um dos estágio de tessellation, e para o estágio de tessellation, que  converte as superfícies de subdivisão de baixo detalhe em primitivas de maior detalhe na GPU; 
* Segue para o estágio Domain Shader, que calcula a posição do vértice de um ponto subdividido no patch de saída; 
* Posteriormente, passa pelo estágio do Geometry Shader, que executa código de shader especificado pelo aplicativo com vértices como entrada e a capacidade de gerar vértices na saída; 
* Assim, os dados seguem tanto para o estágio de Saída de Fluxo, que transmite continuamente os dados de vértice do estágio de Geometry Shader para o buffer na memória, quanto para o estágio de Rasterização, que converte informações vetoriais (compostas por formas ou primitivas) em uma imagem raster (composta por pixels) com o objetivo de exibir gráficos 3D em tempo real.
* Saindo do estágio de Rasterização, os dados seguem para o estágio de Pixel Shader, que permite técnicas avançadas de sombreamento, como iluminação por pixel e pós-processamento.
* Por fim, os dados passam pelo o estágio de Mesclagem de Saída. que gera a cor final renderizada do pixel usando uma combinação de estado do pipeline, os dados de pixel gerados pelos pixel shaders, o conteúdo dos alvos de renderização e o conteúdo dos buffers de profundidade/estêncil.

![d3d11-pipeline-stages](https://github.com/CaioSampaio/Computa-o-Visual-07N-2024/assets/39320152/b703380b-f46e-4461-897a-ddd4b67e0023)
Figura 1: Graphics pipeline. Fonte: Microsoft Learn.

### Quais linguagens de shading (shaders) são suportadas pela API

A HLSL (High-Level Shading Language) é a linguagem de shading suportada pelo Direct3D 11.

### Um exemplo de código que demonstra o uso da API (pode ser um “Hello, World!” gráfico – renderizar um triângulo na tela)

Criação de um buffer de entrada

D3D11_INPUT_ELEMENT_DESC layout[] =
{
    { L"POSITION", 0, DXGI_FORMAT_R32G32B32_FLOAT, 0, 0, 
          D3D11_INPUT_PER_VERTEX_DATA, 0 },
    { L"TEXCOORD", 0, DXGI_FORMAT_R32G32_FLOAT, 0, 12, 
          D3D11_INPUT_PER_VERTEX_DATA, 0 },
    { L"NORMAL", 0, DXGI_FORMAT_R32G32B32_FLOAT, 0, 20, 
          D3D11_INPUT_PER_VERTEX_DATA, 0 },
};


### Um exemplo de código de shader suportado pela API

// Shader de Píxeis HLSL para Direct3D 11
Texture2D Texture : register(t0); // Textura registrada no slot t0
SamplerState Sampler : register(s0); // Sampler State registrada no slot s0

// Entrada do shader
struct PixelInput
{
    float4 Color : COLOR; // Cor do pixel
};

// Saída do shader
float4 PixelShaderFunction(PixelInput input) : SV_TARGET
{
    // Altera a cor de fundo para vermelho
    return float4(1.0f, 0.0f, 0.0f, 1.0f);
}

technique Technique1
{
    pass Pass1
    {
        SetVertexShader(CompileShader(vs_4_0, VertexShaderFunction()));
        SetPixelShader(CompileShader(ps_4_0, PixelShaderFunction()));
    }
}

### A descrição de um exemplo de aplicação que usa a API

Um exemplo de aplicação que utiliza o Direct3D 11 é um jogo simples de primeira pessoa em 3D. Este tipo de aplicação demonstra a implementação básica de um jogo 3D usando DirectX, incluindo Direct3D 11.2, Direct2D, Windows.Gaming.Input, e XAudio2, tudo dentro de uma aplicação C++. O jogo inclui:

Um modelo de entrada de toque.
Um modelo de entrada de mouse e teclado.
Um modelo de entrada de controlador de jogo.
Exibição estereoscópica 3D.
Um display de cabeçalho Direct2D.
Um estado de jogo persistente.
Reprodução de efeitos sonoros.

### Referências

* Microsoft Learn. Graphics pipeline. Disponível em <https://learn.microsoft.com/en-us/windows/win32/direct3d11/overviews-direct3d-11-graphics-pipeline>. Acesso em: 08 de maio de 2024.
* Microsoft Learn. Como usar o Direct3D 11. Disponível em <https://learn.microsoft.com/pt-br/windows/win32/direct3d11/how-to-use-direct3d-11>. Acesso em: 08 de maio de 2024.
* Microsoft Learn. Introdução ao Direct3D. Disponível em <https://learn.microsoft.com/pt-br/windows/win32/getting-started-with-direct3d>. Acesso em: 08 de maio de 2024.
* Microsoft Learn. HLSL (linguagem do sombreador de alto nível). Disponível em <https://learn.microsoft.com/pt-br/windows/win32/direct3dhlsl/dx-graphics-hlsl>. Acesso em: 08 de maio de 2024.
* Microsoft Learn. Introdução ao DirectX Graphics. Disponível em <https://learn.microsoft.com/pt-br/windows/win32/getting-started-with-directx-graphics>. Acesso em: 08 de maio de 2024.
* Microsoft Learn. Guia de programação para Direct3D 11. Disponível em <https://learn.microsoft.com/pt-br/windows/win32/direct3d11/dx-graphics-overviews>. Acesso em: 08 de maio de 2024.
* Microsoft Learn. How To: Create a Reference Device. Disponível em <https://learn.microsoft.com/en-us/windows/win32/direct3d11/overviews-direct3d-11-devices-create-ref>. Acesso em: 08 de maio de 2024.
* Microsoft Learn. Direct3D game sample. Disponível em <https://learn.microsoft.com/en-us/samples/microsoft/windows-universal-samples/simple3dgamedx/>. Acesso em: 08 de maio de 2024.
* Alain Galvan. A Review of Shader Languages. Disponível em <https://alain.xyz/blog/a-review-of-shader-languages>. Acesso em: 08 de maio de 2024.