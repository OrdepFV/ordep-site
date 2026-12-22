# Como atualizar os vídeos do site

Os vídeos do carrossel ficam no arquivo `content/videos.json`. O primeiro da lista aparece primeiro.

## Jeito 1: painel (Pages CMS)
1. Entre em https://app.pagescms.org com a sua conta do GitHub e abra o repositório do site.
2. Clique em **Videos**.
3. **Adicionar:** botão Add, cole o link do YouTube, escolha o jogo, escreva título e canal.
4. **Retirar ou reordenar:** use os controles de cada item da lista.
5. Clique em **Save**. O site atualiza sozinho em cerca de 1 minuto.

## Jeito 2: editor local (reserva)
1. Abra o arquivo `editor-de-videos.html` no navegador (duplo clique). Ele não fica no site.
2. Na primeira vez, preencha o endereço do site e o do repositório no GitHub e clique em Salvar. Depois disso ele abre sozinho com a lista atual do site.
3. Adicione, retire ou reordene os vídeos.
4. Clique em **Publicar**: a lista é copiada e a página do GitHub abre. Ctrl+A, Ctrl+V e **Commit changes**.

## Regras
- Link no formato `https://www.youtube.com/watch?v=XXXXXXXXXXX`.
- O jogo precisa ser The Isle, DayZ ou ARK. O botão do jogo só aparece se existir vídeo dele.
- Poucos vídeos: o carrossel fica parado e centralizado. Muitos: rola sozinho.
- Se errar, o GitHub guarda o histórico: em Commits dá para voltar a versão anterior.
