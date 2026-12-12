# Passo a passo na página «Create a Pages project»

Estás em:
`dash.cloudflare.com/.../pages/new/provider/github`

## Antes de continuar

O Cloudflare vai **compilar o código que estiver no GitHub**. Por isso, o repositório
tem de conter o projecto completo (com `package.json`, `src/`, `index.html`) — não
apenas a pasta `dist`.

Se ainda não enviaste o código:

```bash
git init
git add .
git commit -m "Biologia Master IA"
git branch -M main
git remote add origin https://github.com/alexandre33-dotcom/biologia-master-ia.git
git push -u origin main
```

## Na página da Cloudflare

1. **Install & Authorize** a aplicação «Cloudflare Pages» no GitHub.
2. Escolhe **Only select repositories** → `biologia-master-ia` → **Install & Authorize**.
3. Seleciona o repositório na lista → **Begin setup**.
4. Preenche:

| Campo | Valor |
| --- | --- |
| Project name | `biologia-master-ia` |
| Production branch | `main` |
| Framework preset | **Vite** |
| Build command | `npm run build` |
| Build output directory | `dist` |
| Root directory | deixar vazio |

5. **Environment variables** (opcional nesta versão):

```
VITE_SUPABASE_URL=<url pública>
VITE_SUPABASE_ANON_KEY=<chave pública anon>
```

Nunca colocar `SUPABASE_SERVICE_ROLE_KEY` nem chaves de IA. Essas ficam em
Workers/Secrets no servidor.

6. **Save and Deploy**.
7. Aguarda a mensagem «Success». O link permanente aparece em:

```
https://biologia-master-ia.pages.dev
```

## Se a lista de repositórios estiver vazia

- O GitHub App ainda não está autorizado nesse repositório; repete o passo 2.
- Ou o repositório ainda não foi criado/enviado.
- Alternativa sem GitHub: `Workers & Pages → Create → Pages → Upload assets` e
  carregar a pasta `dist` gerada por `npm run build`.

## Se o build falhar

1. Confirma que `package.json` e `index.html` estão na raiz do repositório.
2. Confirma `npm run build` e `dist`.
3. Confirma Node 22 (o projecto inclui `.node-version`).
4. Copia a mensagem de erro do log da Cloudflare para diagnóstico.

## Depois de publicado

Testar: página inicial, pesquisa, abre um termo, áudio, exercícios, `/#/professor`,
`/#/admin` (código `BIOLOGIA2026`) e consola do navegador sem erros.
