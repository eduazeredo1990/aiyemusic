# Àiyé — TRANSES

Landing page da artista Àiyé: vídeo e cadastro de e-mail no hero, players (Spotify e Deezer), bio, agenda (Songkick), contatos e EPK para download. Página estática em um único `index.html`, em português, inglês e espanhol.

## Estrutura

```
index.html          página inteira (HTML, CSS e JS)
img/                KV de fundo, logo, fotos e capa do EPK
epk/                PDFs do press kit
```

## Publicar no GitHub Pages

Settings → Pages → Source: "Deploy from a branch" → branch `main`, pasta `/ (root)`. O site fica em `https://eduazeredo1990.github.io/aiyemusic/`. Para usar o domínio oficial, configure-o em Settings → Pages → Custom domain.

## Configuração (no `<script>` do fim do `index.html`)

- `VIDEO_ID`: ID do vídeo do YouTube no hero.
- `USE_EMBEDS`: `true` carrega os players reais (Spotify, Deezer) e o widget do Songkick; `false` mostra as prévias ilustradas.
- Formulário de e-mail: embed do Mailmarkit no hero (`data-mailmarkit-lead-page`). Campos, textos e envio são configurados no painel do Mailmarkit.
- `I18N`: textos em inglês e espanhol. O português é o próprio texto do HTML.

## Pendências para o lançamento

- [ ] Formulário de e-mail (Mailmarkit): fazer uma inscrição de teste no site publicado e conferir se o contato chega ao painel.
- [ ] EPK em inglês e espanhol: adicionar `epk/Aiye-EPK-EN.pdf` e `epk/Aiye-EPK-ES.pdf` e remover `data-ready="false"` dos dois botões.
- [ ] EPK em português: comprimir o PDF (hoje com 27 MB).
- [ ] Songkick: conferir o código do widget com o fornecido pelo Tourbox.
- [ ] Conferir vídeo, players e widget funcionando no site publicado.
- [ ] Revisão das traduções em inglês e espanhol, principalmente a bio.

Fotos: Hannah Carvalho.
