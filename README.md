# Editor de Traçado Top Gear

Editor no navegador para mudar o traçado das 32 pistas do Top Gear
(SNES): direção e intensidade das curvas e as colinas, trecho a trecho,
com mapa de cima mostrando o desenho da pista.

## Como usar

1. Abra o arquivo `index.html` no navegador.
2. Carregue a **sua própria cópia** da ROM do jogo. O editor valida o
   arquivo antes de abrir.
3. Edite os trechos da pista que quiser.
4. Salve: o editor gera uma ROM nova (`.sfc`) com o traçado editado e
   o checksum recalculado. **A sua ROM original nunca é alterada.**

## Limitação conhecida

O minimapa do jogo não é redesenhado: a tela de localização e o
mapinha durante a corrida continuam mostrando o desenho antigo da
pista. A corrida usa o traçado novo normalmente.

## Aviso

Projeto de fã, sem afiliação com os donos do jogo. Este repositório
contém só o código do editor — **nenhuma ROM e nenhum material do jogo
original**. Use apenas uma cópia do jogo que você tenha legalmente.

## Licença

O código do editor é MIT — veja o arquivo [LICENSE](LICENSE).
