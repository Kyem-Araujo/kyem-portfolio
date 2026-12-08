# Kyem Ferreiro — portfólio

Site-portfólio com área administrativa e gerador de PDF da trajetória.
Next.js (App Router) + TypeScript + Tailwind CSS + Supabase, pronto para a Vercel (plano gratuito).

- **`/`**: portfólio público com filtro por eixo de atuação, busca, tags de habilidade, detalhe de cada feito e últimas atualizações.
- **`/eixos/{slug}`**: página de cada eixo com a linha do tempo de atualizações e os feitos do eixo.
- **`/publicacoes`** e **`/publicacoes/{slug}`**: todas as publicações (filtráveis por eixo) e a página de cada uma.
- **`/login`**: entrada com e-mail e senha (Supabase Auth).
- **`/admin`**: publicações, feitos, eixos, perfil e formação, mais o **Exportar PDF**.
- **`/admin/pdf-preview`**: versão A4 para imprimir / salvar como PDF.

Sem o Supabase configurado o site funciona do mesmo jeito: usa `src/data/seed.ts`, e o `/admin` abre em **modo demonstração** (salva só no navegador).

---

## 1. Rodar no computador (opcional)

Precisa do [Node.js](https://nodejs.org) 20 ou mais novo.

```bash
npm install
cp .env.example .env.local   # preencha depois do passo 2 (ou deixe vazio para usar o seed)
npm run dev                  # abre em http://localhost:3000
```

## 2. Criar o banco no Supabase

1. Crie uma conta em [supabase.com](https://supabase.com) e clique em **New project** (plano Free). Região sugerida: *South America (São Paulo)*.
2. No menu lateral, abra **SQL Editor → New query**, cole todo o conteúdo de [`supabase/schema.sql`](supabase/schema.sql) e clique em **Run**.
   Isso cria as tabelas `perfil`, `eixos`, `feitos`, `formacao` e `posts`, as regras de segurança (RLS) e o bucket público `imagens` para as fotos.
3. **Crie o seu usuário administrador:** *Authentication → Users → Add user → Create new user*. Informe o seu e-mail e uma senha e marque **Auto Confirm User**.
4. **Feche o cadastro público:** *Authentication → Sign In / Providers* e desligue **Allow new users to sign up**.
   As regras do banco liberam escrita para qualquer usuário logado, então este passo garante que só a conta criada no item 3 consegue editar.
5. Copie as chaves em *Project Settings → API* (ou **Connect**):
   - **Project URL** → `NEXT_PUBLIC_SUPABASE_URL`
   - **anon / publishable key** → `NEXT_PUBLIC_SUPABASE_ANON_KEY`

   Use a chave *anon/publishable*, nunca a *service_role/secret*.

## 3. Subir o código para o GitHub

```bash
git init
git add .
git commit -m "Portfólio Kyem Ferreiro"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/kyem-portfolio.git
git push -u origin main
```

(Ou crie o repositório em github.com → *New repository* e envie os arquivos pelo botão *Add file → Upload files*.)

## 4. Publicar na Vercel

1. Em [vercel.com](https://vercel.com), entre com a conta do GitHub e clique em **Add New → Project**.
2. Escolha o repositório `kyem-portfolio`. A Vercel detecta o Next.js sozinha.
3. Em **Environment Variables**, adicione:

   | Nome | Valor |
   | --- | --- |
   | `NEXT_PUBLIC_SUPABASE_URL` | Project URL do Supabase |
   | `NEXT_PUBLIC_SUPABASE_ANON_KEY` | chave anon/publishable |
   | `NEXT_PUBLIC_SUPABASE_BUCKET` | `imagens` (opcional) |
   | `NEXT_PUBLIC_SITE_URL` | `https://seu-dominio.com` (opcional, para o preview em redes sociais) |

4. Clique em **Deploy**. Cada `git push` na branch `main` gera um novo deploy automático.

> Se você adicionar ou mudar variáveis depois do primeiro deploy, faça **Redeploy** em *Deployments* para elas valerem.

## 5. Primeiro acesso ao painel

1. Abra `https://seu-site.vercel.app/admin` e entre com o usuário criado no passo 2.3.
2. Clique em **Importar dados iniciais para o Supabase**. Isso copia o conteúdo de `seed.ts` para o banco.
3. A partir daí, tudo é editado pelo painel. As alterações aparecem no site público na hora.

As fotos iniciais ficam em `public/seed/` (extraídas do portfólio em PDF). Fotos novas enviadas pelo painel vão para o Supabase Storage. Também é possível colar a URL de uma imagem externa.

---

## Publicações (atualizando os eixos)

Em **/admin → Publicações → + Nova publicação**, ou direto em **Eixos de atuação → + Publicar atualização**:

1. Escolha **quais eixos** a publicação atualiza. Se quiser, escolha também um **feito/projeto** (ex.: Marcha Transmasculina).
2. Escreva o título, a data e o texto. A barra do editor tem:
   - **+ Foto no texto** (envia e encaixa a foto onde está o cursor; várias fotos ficam lado a lado);
   - subtítulo, negrito, itálico, link, citação e lista.
3. Adicione uma **foto de capa** e, se quiser, uma **galeria** (pode enviar várias de uma vez). Fotos do celular são reduzidas automaticamente antes do envio.
4. Clique em **Publicar agora**, ou em **Salvar rascunho** para terminar depois. Rascunhos não aparecem no site.

Uma publicação feita aparece:
- na página do eixo (`/eixos/...`), no topo da linha do tempo;
- no card do eixo na página inicial (“Atualizado em …”);
- na seção “Atualizações” da página inicial e em `/publicacoes`;
- no detalhe do feito escolhido, em “Atualizações deste projeto”.

> Já rodou o `schema.sql` antes desta versão? Rode de novo: ele só acrescenta a tabela `posts`, sem apagar nada.

## Gerador de PDF

Em **/admin → Exportar PDF**:

- marque e desmarque os feitos, ou use **Selecionar todos**, **Padrão** (os feitos marcados como “Entra no PDF padrão”), **Limpar** e **Selecionar por eixo**;
- reordene com ↑ ↓;
- escreva o **subtítulo / foco** (ex.: *Trajetória em Justiça Energética & Pesquisa*);
- ligue ou desligue Bio, Citação, Formação, Contato, Imagens e Relato completo, e escolha fundo creme ou branco;
- salve combinações como **versões** para reaproveitar depois;
- clique em **Gerar / baixar PDF**. Abre a versão A4 e a janela de impressão: escolha **Salvar como PDF**.

O layout usa `@page { size: A4 }` e `break-inside: avoid`, então nenhum feito é cortado entre páginas. O cabeçalho e o rodapé se repetem em todas as páginas. O nome do arquivo sugerido é *“KYEM FERREIRO — {subtítulo}”*.
Para o fundo creme sair no PDF, deixe **Gráficos de fundo** ativado nas opções da impressão. No Chrome isso costuma vir ligado.

---

## Estrutura

```
supabase/schema.sql          tabelas, RLS e bucket de imagens
public/seed/                 fotos iniciais
src/
  proxy.ts                   protege /admin (redireciona para /login sem sessão)
  data/seed.ts               dados iniciais (fallback e importação)
  lib/
    types.ts                 tipos de Perfil, Eixo, Feito, Formacao, PDF
    data.ts                  leitura pública (Supabase → fallback seed)
    repo.ts                  gravação no /admin (Supabase ou modo demonstração)
    supabase/                clientes browser/servidor
  app/
    page.tsx                 portfólio público
    eixos/[slug]/            página de cada eixo
    publicacoes/             lista e página de cada publicação
    login/                   tela de login
    admin/                   painel + pdf-preview
    api/revalidate/          atualiza a página pública após salvar
  components/
    site/                    hero, eixos, feitos, publicações, galeria, formação, contato
    RichText.tsx             formatação do texto das publicações
    admin/                   abas do painel e formulários
    pdf/PdfDocument.tsx      layout A4 do PDF
```

### Personalizar o visual

Cores e fontes ficam no topo de `src/app/globals.css` (bloco `@theme`): `sand` (fundo), `paper`, `ink`, `muted` e `rust` (acento). As fontes são Archivo, Inter e JetBrains Mono, servidas pelo próprio projeto (`@fontsource`).

### Observações do plano gratuito

- **Vercel Hobby:** suficiente para este site (páginas, login, rotas de API). É voltado a uso pessoal e não comercial.
- **Supabase Free:** 500 MB de banco e 1 GB de Storage. Projetos gratuitos podem ser **pausados após um período sem atividade**. Se acontecer, o site continua no ar mostrando os dados do `seed.ts`; basta reativar o projeto no painel do Supabase.
