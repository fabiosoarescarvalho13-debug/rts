# Roteiro Natal a Fortaleza

Site de um roteiro de viagem (29/11 a 04/12): Natal, Mossoró e Fortaleza, dia após dia.
Uma página só (`index.html`), feita para o celular, com cena 3D animada (three.js), progresso das paradas salvo no aparelho, links para o mapa e botão de enviar o roteiro.

## Publicar no GitHub Pages

1. Crie um repositório **público** e envie estes arquivos (o `index.html` precisa ficar na raiz, não dentro de pasta).
2. Em **Settings > Pages**, em **Source**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Espere cerca de 1 a 2 minutos. O site abre em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Editar o roteiro

No começo do `<script>` de `index.html`, a lista `D` guarda os dias e as paradas:
`[horário, emoji, título, detalhe, tipo, busca no mapa]`, com tipo `go`, `pl` ou `meal` (acrescente `opt` para opcional).

## Tecnologias

HTML, CSS e JavaScript puros, three.js r128 (CDN) e a fonte Outfit (Google Fonts). Precisa de internet para carregá-los.
