# OVER94 MMA Arena — atualização automática

Esta pasta guarda a versão atual do jogo para o atualizador automático.

- `versao.txt` — número da versão atual (primeira linha).
- `MMA-Arena.pck.b64.parte0..N` — o arquivo do jogo (MMA-Arena.pck) em base64, dividido em partes (nº em versao.txt).
- `sha256.txt` — impressão digital do .pck, para conferir se baixou certo.

Os arquivos `.bat` do jogo verificam esta pasta ao abrir: se houver
versão nova, baixam e atualizam sozinhos. Sem internet, o jogo abre
com a versão que já está no PC.

Para publicar uma etapa nova: subir o novo `MMA-Arena.pck.b64.parte0..N` — o arquivo do jogo (MMA-Arena.pck) em base64, dividido em partes (nº em versao.txt).
atualizar `sha256.txt` e aumentar o número em `versao.txt`.
