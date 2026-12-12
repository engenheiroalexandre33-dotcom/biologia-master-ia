# Publicação — Biologia Master IA

## O que é uma «Claim URL»

A **Claim URL** é gerada pela própria Cloudflare no momento de um deploy feito por
uma integração/terceiro. É:

- de **uso único**;
- **temporária** (expira ao fim de alguns dias);
- usada para **reclamar um projecto** para uma conta Cloudflare.

Ela **não é** um link público permanente do aplicativo. O link permanente só existe
depois de o projecto estar reclamado, o build concluído e o domínio `*.pages.dev`
atribuído.

Nenhuma Claim URL pode ser emitida a partir deste ambiente: não há sessão
autenticada na Cloudflare nem credenciais de deploy. Qualquer URL inventada aqui
seria inválida.

## Caminho recomendado — GitHub + Cloudflare Pages (link permanente)

1. No GitHub (`alexandre33-dotcom`), criar um repositório vazio chamado
   `biologia-master-ia`.
2. Enviar o código:

```bash
git init
git add .
git commit -m "Biologia Master IA"
git branch -M main
git remote add origin https://github.com/alexandre33-dotcom/biologia-master-ia.git
git push -u origin main
```

3. Cloudflare Dashboard → **Workers & Pages → Create → Pages → Connect to Git**.
4. Autorizar o GitHub e escolher o repositório.
5. Configuração:
   - Framework preset: **Vite**
   - Build command: `npm run build`
   - Build output directory: `dist`
6. (Opcional) Variables and Secrets:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
   - Nunca colocar `SUPABASE_SERVICE_ROLE_KEY` no frontend.
7. **Save and Deploy**. O endereço permanente aparece no painel, no formato:

```
https://biologia-master-ia.pages.dev
```

Só é válido se o build tiver sido concluído com sucesso.

## Alternativa — Wrangler (upload directo)

```bash
npm run build
npx wrangler login
npx wrangler pages deploy dist --project-name biologia-master-ia
```

Se a integração devolver uma **Claim URL**, abre-a imediatamente no navegador
autenticado na conta `c4430fcba2abbbd734fa62f6f45bfe44` para reclamar o projecto.
Depois confirma o domínio em **Workers & Pages → biologia-master-ia → Deployments**.

## Verificação pós-publicação

- [ ] `https://<projecto>.pages.dev` abre a página inicial.
- [ ] Pesquisa devolve resultados e abre termos.
- [ ] Áudio funciona no dispositivo de teste.
- [ ] Exercícios revelam correção e gravam progresso.
- [ ] Rotas `/#/termo/...`, `/#/professor`, `/#/admin` funcionam.
- [ ] Sem erros na consola do navegador.
- [ ] Variáveis configuradas apenas com chaves públicas.

## Domínio próprio

1. Comprar/possuir o domínio.
2. Cloudflare Pages → projecto → **Custom domains → Set up a domain**.
3. Criar os registos DNS indicados.
4. Aguardar a emissão do certificado HTTPS.

## IA com chave segura

Criar um Cloudflare Worker com segredo `AI_PROVIDER_API_KEY` e expor apenas:

```
POST /api/professor
```

O frontend nunca deve conter a chave do fornecedor de IA. Sem esse Worker, o
Professor IA desta versão funciona com o motor local incluído no dicionário.
