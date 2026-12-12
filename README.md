# BIOLOGIA MASTER IA — Dicionário Digital de Biologia

Plataforma educativa em **Português de Angola (pt-AO)** para pesquisar, compreender e treinar conceitos de Biologia, do nível básico ao universitário.

> **Nota de transparência:** esta versão é uma aplicação React totalmente funcional no cliente. O dicionário, a pesquisa inteligente, o áudio, os exercícios, o Professor IA (motor local) e o painel administrativo estão implementados. A ligação a Supabase/Cloudflare e a um fornecedor externo de IA **não** está activa porque não foram fornecidas credenciais. Nenhuma chave secreta está no código.

## Funcionalidades implementadas

- **Dicionário A–Z** com 45+ conceitos revistos, organizados em 24 categorias, com definição científica, explicação simples, exemplo, importância, características, pronúncia, termos relacionados, curiosidade e referências.
- **Pesquisa inteligente local:** nome, sinónimos, palavras-chave, definições, categoria, palavras incompletas e tolerância a pequenos erros ortográficos. Sugestões instantâneas e atalho para o Professor IA.
- **Páginas de termo** com áudio (Web Speech API), velocidade de leitura, favoritos, partilha, impressão/PDF, estruturas a identificar e legenda das imagens.
- **Professor de Biologia IA (demonstração local):** respostas estruturadas, tabelas comparativas, exemplos, dicas, fontes, criação de miniexercícios e histórico de conversa. Identificado claramente como conteúdo gerado por IA.
- **Exercícios:** escolha múltipla e verdadeiro/falso, filtros por área e nível, modo contrarrelógio, correção imediata, explicação científica, revisão final e histórico de desempenho.
- **Comparações científicas:** DNA vs RNA, célula animal vs vegetal, mitose vs meiose, fotossíntese vs respiração celular.
- **Biblioteca pessoal:** favoritos, histórico de consultas e progresso guardados em `localStorage`.
- **Painel administrativo local:** acesso de demonstração, criação e arquivo de termos, estatísticas, fila de moderação de respostas IA e guia de configuração de produção.
- **Design responsivo** (Android, tablet e desktop), modo claro/escuro, imagens educativas originais e acessibilidade básica.

## Desenvolvimento

```bash
npm install
npm run dev      # ambiente local
npm run build    # gera dist/index.html
npm run preview  # pré-visualiza o build
```

Stack: **React 19 + TypeScript + Vite + Tailwind CSS 4**.

## Estrutura principal

```text
src/
  assets/                 imagens educativas originais (comprimidas)
  components/             Header, Footer, SearchField, TermCard, UI, Toasts
  hooks/                  síntese de voz, armazenamento local
  lib/
    categories.ts         24 categorias e mapa de imagens
    terms/                conteúdo do dicionário por área
    search.ts             pesquisa inteligente e índice alfabético
    study.ts              exercícios e comparações
    professor.ts          motor do Professor IA (demonstração local)
    store.tsx             estado global, favoritos, histórico, progresso
    router.ts             navegação por hash
  pages/                  Home, Dicionário, Categorias, Termo, Professor,
                          Exercícios, Comparar, Biblioteca, Admin, Sobre
```

## Painel administrativo

Abrir `/#/admin` e usar o código de demonstração **`BIOLOGIA2026`**. Os dados são guardados no `localStorage` desse navegador. Em produção, substituir por Supabase Auth + RLS.

## Supabase (produção) — modelo sugerido

Nunca colocar a **Service Role Key** no frontend. Apenas `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY` podem ser públicas, protegidas por RLS.

Tabelas previstas: `profiles`, `categories`, `biological_terms`, `term_images`, `related_terms`, `scientific_references`, `examples`, `exercises`, `exercise_options`, `student_progress`, `favorites`, `search_history`, `ai_conversations`.

Exemplo de políticas RLS:

```sql
alter table public.biological_terms enable row level security;

-- Leitura pública apenas de conteúdo publicado/revisado
create policy "termos publicados são públicos"
on public.biological_terms for select
using (status = 'published');

-- Apenas administradores escrevem
create policy "apenas administradores escrevem termos"
on public.biological_terms for insert
with check (
  exists (select 1 from public.profiles p
          where p.id = auth.uid() and p.role = 'admin')
);

alter table public.favorites enable row level security;

create policy "o utilizador lê os seus favoritos"
on public.favorites for select using (auth.uid() = user_id);

create policy "o utilizador cria os seus favoritos"
on public.favorites for insert with check (auth.uid() = user_id);

create policy "o utilizador remove os seus favoritos"
on public.favorites for delete using (auth.uid() = user_id);
```

Separar sempre **conteúdo oficial do dicionário** de **respostas geradas por IA** (por exemplo, com estado de revisão e etiquetas de origem).

## Integração segura de IA

1. Criar um **Cloudflare Worker** (ou função de servidor) com a chave do fornecedor de IA em variável secreta.
2. O frontend envia `POST /api/professor` com a pergunta, nível e sessão autenticada.
3. O Worker valida autenticação, aplica limites de pedidos, filtra temas sensíveis, anexa contexto do dicionário e registra o pedido para moderação.
4. A resposta é devolvida com identificação clara de conteúdo gerado por IA e fontes sugeridas.

```env
# servidor (Worker) — nunca no frontend
AI_PROVIDER_API_KEY=<segredo>
# frontend público
VITE_SUPABASE_URL=https://<project>.supabase.co
VITE_SUPABASE_ANON_KEY=<anon-key>
```

## Publicação no Cloudflare Pages

- Ligar o repositório GitHub ao Cloudflare Pages.
- Build command: `npm run build`
- Build output directory: `dist`
- Configurar as variáveis de ambiente públicas.
- Confirmar HTTPS, domínio e políticas de segurança (CSP, referrer policy).

**Não foi publicado nenhum endereço público neste exercício** — não declaramos links de produção sem confirmação.

## Qualidade e limitações

- Conteúdo científico baseado em fontes abertas reconhecidas (OpenStax, NHGRI, NCBI, Britannica, Nature Education, OMS), com ligações por termo.
- Imagens são ilustrações educativas originais, legendadas; não são microrgrafias nem diagramas científicos anotados.
- O dicionário não é exaustivo; algumas categorias estão sinalizadas como em preparação.
- O áudio depende das vozes de síntese instaladas no navegador.
- O Professor IA desta versão não consulta a Internet em tempo real; não substitui docentes, manuais ou aconselhamento clínico.
- Favoritos e progresso não sincronizam entre dispositivos nesta versão.
