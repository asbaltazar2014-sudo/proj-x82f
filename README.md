# Meu Arcade — Hub de Jogos HTML

Site pessoal pra reunir e jogar os jogos HTML que você cria.

## Estrutura

```
site-jogos/
├── index.html        <- página inicial (o hub/catálogo)
├── robots.txt         <- impede que buscadores indexem o site
└── jogos/
    ├── LEIA-ME.md      <- instruções pra adicionar jogos novos
    ├── platformer.html <- (coloque seu jogo aqui com esse nome)
    └── touhou.html      <- (coloque seu jogo aqui com esse nome)
```

## Como colocar no ar (passo a passo)

### 1. Subir pro GitHub
1. Crie uma conta no [github.com](https://github.com) se ainda não tiver
2. Crie um repositório novo — **escolha um nome que não seja óbvio**
   (ex: `projeto-x82f` em vez de `meus-jogos`), já que o nome do repositório
   vira parte da URL final
3. Suba todos os arquivos dessa pasta pro repositório
   (pelo site do GitHub, ou via `git` se preferir usar o Termux)

### 2. Publicar com Vercel (recomendado, grátis)
1. Crie conta em [vercel.com](https://vercel.com) usando login do GitHub
2. Clique em "Add New → Project" e selecione o repositório que você criou
3. Não precisa configurar nada (é HTML puro) — clique em "Deploy"
4. Em **Settings → Domains**, troque o domínio padrão por algo não óbvio,
   tipo `x9f2-arcade.vercel.app`, em vez do nome do projeto

Alternativas com o mesmo processo: **Netlify** (netlify.com) ou
**GitHub Pages** (ativar em Settings → Pages do repositório).

### 3. Manter "invisível" (obscuridade, não é senha real)
Isso está configurado, mas lembre:
- ✅ `robots.txt` e a tag `noindex` já impedem que o Google indexe o site
- ✅ Escolha um nome de domínio/URL difícil de adivinhar
- ⚠️ Isso **não é segurança** — qualquer pessoa com o link consegue entrar
- ⚠️ Não poste o link publicamente em redes sociais, fóruns, etc.
- Se um dia quiser proteção de verdade (senha/login), dá pra migrar
  pra Cloudflare Access sem precisar mudar o site

### 4. Adicionar um jogo novo
Veja `jogos/LEIA-ME.md` — resumindo: solte o arquivo HTML do jogo dentro
da pasta `jogos/`, depois adicione uma entrada no array `jogos` dentro
do `index.html`.
