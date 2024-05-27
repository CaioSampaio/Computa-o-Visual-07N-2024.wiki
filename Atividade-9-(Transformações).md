# Semana 13: Online - Teoria (Transformações)

`Atividade em grupo de até 4 pessoas.`

`Analise o exemplo de código C que usa SDL, OpenGL e GLSL para renderizar um triângulo, disponível em: https://github.com/profkishimoto/HelloGL.`

`O que deve ser alterado no código original para que o programa exiba um cubo de cores que fica girando em um ou mais eixos sem parar?`

`No "cubo de cores", a posição (x, y, z) de um vértice é mapeada para uma cor (r, g, b). Assim, um vértice na posição xyz(0, 0, 0) tem a cor preta rgb(0, 0, 0), um vértice na posição xyz(1, 0, 0) tem a cor vermelha rgb(1, 0, 0), e assim por diante.`

`Como referência do que o programa alterado deve fazer, veja o vídeo disponível no repositório acima.`

`Descreva as alterações que devem ser realizadas e publique o resultado dessa atividade no blog.`

`Lembre-se de incluir todas as referências consultadas (livros, links de artigos, vídeos, etc.) e identificar todas as pessoas do grupo.`

## **RESPOSTA**

### Caio Sampaio - RA 10391053
### Guilherme Picoli - RA 10389843

Para que o programa exiba um cubo de cores que gira em um ou mais eixos continuamente, deve-se alterar o looping `while (isRunning)` para atualizar as sua rotação (Rx, Ry, Rz) e Matriz do Modelo (para cada eixo) antes de renderizá-lo.

Assim, deverá ser acrescentado o seguinte código:


   

        SDL_Event event; 
        bool isRunning = true;
        while (isRunning){

                while (SDL_PollEvent(&event)){

                    if (event.type == SDL_QUIT){

                        isRunning = false;
                    }
                }

                // Limpa o buffer (tela) com a cor preta.
                glClearColor(0.0f, 0.0f, 0.1f, 1.0f);
                glClear(GL_COLOR_BUFFER_BIT);

                // Atualiza a rotação do cubo.
                rx += 0.5f;
                ry += 0.5f;
                rz += 0.5f;

                // Configuração da matriz do modelo.
                glm_mat4_identity(modelMatrix);
                glm_translate(modelMatrix, (vec3){ tx, ty, tz });
                glm_rotate(modelMatrix, glm_rad(rx), (vec3){ 1.0f, 0.0f, 0.0f });
                glm_rotate(modelMatrix, glm_rad(ry), (vec3){ 0.0f, 1.0f, 0.0f });
                glm_rotate(modelMatrix, glm_rad(rz), (vec3){ 0.0f, 0.0f, 1.0f });
                glm_scale(modelMatrix, (vec3){ sx, sy, sz });

                // RenderizaÃ§Ã£o do triÃ¢ngulo.
                glDrawArrays(GL_TRIANGLES, 0, 3);

                // AtualizaÃ§Ã£o da janela.
                SDL_GL_SwapWindow(window);
        }


Nele, soma ao valor de cada eixo 0.5f:

                // Atualiza a rotação do cubo.
                rx += 0.5f;
                ry += 0.5f;
                rz += 0.5f;

e faz-se a configuração da Matriz do modelo, instanciando a matriz e indentidade e as transformações:

        // Configuração da matriz do modelo.
        glm_mat4_identity(modelMatrix);
        glm_translate(modelMatrix, (vec3){ tx, ty, tz });

Rotacionando os eixo X, Y e Z (com Rx, Ry, Rz criados):

        glm_rotate(modelMatrix, glm_rad(rx), (vec3){ 1.0f, 0.0f, 0.0f });
        glm_rotate(modelMatrix, glm_rad(ry), (vec3){ 0.0f, 1.0f, 0.0f });
        glm_rotate(modelMatrix, glm_rad(rz), (vec3){ 0.0f, 0.0f, 1.0f });

e, por fim, instanciando a Escala:

        glm_scale(modelMatrix, (vec3){ sx, sy, sz });

Os demais códigos do looping podem ser mantidos como foram escritos.

### Referências

* Mr. Santosh E. Draw Color Cube & Spin It using OpenGL Program | Transformation from 2D Program to 3D Program. Disponível em <https://www.youtube.com/watch?v=CrX2C56ue8U>. Acesso em: 27 de maio de 2024. YouTube Vídeo Mídia.
* Code Imposter. OpenGL Tutorial 3 (QS) – Spinning Orbiting Cubes – Transformations & Lighting. Disponível em <https://www.youtube.com/watch?v=CR-xrnGxCwE>. Acesso em: 27 de maio de 2024. YouTube Vídeo Mídia.
* Trinity University San Antonio. A Sample Application: Rotating Cube with Color Interpolation. Disponível em <https://cs.trinity.edu/~jhowland/ccsc97j/jglpaper/node3.html>. Acesso em: 27 de maio de 2024.
* OpenGL. Viewing and Transformations. Disponível em <https://www.khronos.org/opengl/wiki/Viewing_and_Transformations>. Acesso em: 27 de maio de 2024.
* opengl-tutorial. Tutorial 4: A Colored Cube. Disponível em <https://www.opengl-tutorial.org/beginners-tutorials/tutorial-4-a-colored-cube/>. Acesso em: 27 de maio de 2024.
* gamedev.net. Spinning Cube. Disponível em <https://www.gamedev.net/tutorials/programming/graphics/spinning-cube-r1681/>. Acesso em: 27 de maio de 2024.