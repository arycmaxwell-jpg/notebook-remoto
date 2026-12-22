# Lendas Pixel — atualização automática

Esta pasta guarda a versão atual do jogo para o atualizador automático
(dentro do próprio exe desde a etapa 4; os .bat antigos também leem daqui).

- `versao.txt` — versão atual (versão, nome, nº de partes).
- `Lendas-Pixel.pck.b64.parte0..N` — o jogo (.pck) em base64, em partes.
- `sha256.txt` — impressão digital do .pck.
- `mesa/` — Mesa (opengl32.dll.gz em base64 em partes + sha256) pro PC fraco,
  baixado pelo jogo em CFG quando o jogador pede.

Ao abrir, o jogo verifica esta pasta: se houver versão nova, baixa, confere
o sha256, guarda o .pck ao lado do exe e reinicia com ele. Sem internet,
abre com a versão que já está no PC.

Para publicar uma etapa nova: subir o novo `Lendas-Pixel.pck.b64.parte0..N`,
atualizar `sha256.txt` e aumentar o número em `versao.txt`.
