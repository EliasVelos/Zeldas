# Biblioteca de Jogos

Biblioteca web independente dos jogos principais de **The Legend of Zelda** lançados de 1986 a 2006. Não inclui ROMs, BIOS, imagens oficiais ou áudio dos jogos.

## Executar

Abra `index.html` em um servidor estático (por exemplo, `python3 -m http.server 3000`) e acesse a página. Para publicar, use qualquer hospedagem estática HTTPS.

## Jogar

Escolha um título de NES, Super Nintendo, Game Boy, Game Boy Color, Game Boy Advance ou Nintendo 64 e selecione uma ROM que você tenha direito de usar. O emulador [EmulatorJS](https://emulatorjs.org/) e seus núcleos são servidos localmente a partir de `vendor/emulatorjs/`. A ROM fica na sessão local do navegador; o site não faz upload. Favoritos e indicação de jogos adicionados ficam no `localStorage` do dispositivo. É necessário selecionar o arquivo novamente em uma nova sessão. Recursos de salvamento dependem do EmulatorJS e do navegador.

Os jogos de GameCube e Wii aparecem apenas como itens de catálogo, pois esta versão não oferece emulação desses consoles. Algumas ROMs podem exigir formatos ou ajustes adicionais do EmulatorJS.

## Escopo

A coleção lista as edições principais até 2006 e as versões distintas de Four Swords, A Link to the Past para GBA, Link’s Awakening DX e Twilight Princess em GameCube e Wii. Não inclui participações especiais, jogos licenciados fora da série principal ou versões posteriores.

Este projeto não é afiliado à Nintendo. The Legend of Zelda e os títulos dos jogos pertencem aos respectivos titulares.

## Diagnóstico

O botão **Testar player NES** usa `tests/diagnostic.nes`, um cartucho original gerado por `tests/make_demo.py`, sem áudio ou conteúdo de Zelda. Ele verifica o carregamento do emulador e deve mostrar um padrão de listras. Isso não testa a compatibilidade de todos os jogos.

## Hospedagem

A versão publicada usa o Sites em modo privado. O código fonte principal permanece neste repositório; os arquivos estáticos são copiados para a hospedagem privada.

## Biblioteca privada

O site privado pode definir `window.GAME_ROM_PATHS` em um `roms.js` próprio e servir arquivos pela pasta `roms/`. Esses arquivos não devem ser colocados neste repositório público. Os itens assim configurados exibem **Jogar agora**; os demais continuam aceitando seleção local de arquivos.

## Progresso e capas

Cada jogo pode ser marcado como **Zerado** no card; a seção Zerados filtra a coleção. Esse estado é salvo no navegador via `localStorage`, portanto é específico do dispositivo e do navegador. A logo e as dezesseis capas ilustrativas em `assets/` são imagens originais geradas para esta interface; não são capas oficiais.
