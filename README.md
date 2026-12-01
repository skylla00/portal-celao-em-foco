# Portal Celao em Foco — guia de configuração (Vercel + Clerk + Neon + Blob)

Nada aqui foi configurado por mim: serviços externos, chaves e deploy ficam com você.
**Nunca** coloque chaves secretas no código, no README, em commits ou em prints.

## Estrutura do projeto

```
public/            ← site público (a Vercel serve só esta pasta)
  index.html  style.css  script.js  logo.svg
api/               ← rotas serverless da Vercel
  postagens.js     GET (público), POST, PUT e DELETE (só jornalista)
  artes.js         GET (público), POST, PUT e DELETE (só jornalista)
  perfil.js        PUT: o jornalista edita o PRÓPRIO perfil (nome, bio, foto)
  sessao.js        GET: confirma no servidor se a sessão é de jornalista
  config.js        GET: entrega só a chave PÚBLICA do Clerk
lib/               ← código compartilhado da API (não fica público)
  auth.js  db.js  http.js  perfil.js  validar.js
schema.sql         ← tabelas e migrações do Neon (execute antes de implantar mudanças)
package.json  vercel.json  .env.example  .gitignore
```

## 1. Comandos no seu computador

```bash
npm install @clerk/backend @neondatabase/serverless @vercel/blob
```

Isso grava as versões atuais no `package.json`. Não precisa de mais nada (sem build).

Para testar localmente (opcional): `npm i -g vercel`, depois `vercel link`, `vercel env pull .env.local` e `vercel dev`.

## 2. Vercel (projeto e domínio)

1. Suba esta pasta para um repositório no GitHub (o `.gitignore` já protege `.env*`).
2. Na Vercel: **Add New → Project →** importe o repositório. Framework: **Other**. Não precisa de Build Command (o `vercel.json` já aponta `public` como saída).
3. Anote o domínio (`https://SEU-PROJETO.vercel.app`).

## 3. Neon (banco)

1. No projeto da Vercel: **Storage → Create Database → Neon** (Marketplace) e conecte ao projeto. A variável `DATABASE_URL` é criada sozinha.
2. Abra o **SQL Editor** do Neon e rode o conteúdo de `schema.sql`. Ele pode ser rodado de novo
   a qualquer momento (não apaga nada): quando houver atualização do projeto, rode-o **antes** de enviar o código novo.

## 4. Vercel Blob (imagens de resumo)

1. **Storage → Create → Blob**, com acesso **público**, e conecte ao projeto. As variáveis do Blob (`BLOB_READ_WRITE_TOKEN`) são criadas sozinhas.
2. As imagens ficam no Blob; no banco guarda-se só o endereço (URL).

## 5. Clerk (login)

1. Crie um aplicativo no Clerk. Em **User & authentication**, ligue **Username** (e/ou e-mail) e **Password**.
2. Em **Restrictions**, deixe o cadastro **restrito/por convite**, para estranhos não criarem conta.
3. Em **Users → Create user**: crie a conta do jornalista (a senha do Clerk precisa de pelo menos 8 caracteres, então "senha" não serve).
4. Abra esse usuário e, em **Public metadata**, coloque:
   ```json
   { "role": "jornalista" }
   ```
   Sem isso, o servidor responde 403 e a pessoa não consegue publicar.
5. Em **API keys**, copie a chave pública (`pk_...`) e a secreta (`sk_...`).
6. Domínio: uma instância *Development* do Clerk funciona em endereços `.vercel.app`. Uma instância *Production* normalmente exige um domínio próprio. Confira na documentação do Clerk.

## 6. Variáveis de ambiente (Vercel → Settings → Environment Variables)

| Nome | Valor | Onde aparece |
|---|---|---|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | `pk_...` (pública) | servidor entrega ao site via `/api/config` |
| `CLERK_SECRET_KEY` | `sk_...` (secreta) | só no servidor |
| `DATABASE_URL` | criada pela integração do Neon | só no servidor |
| `BLOB_READ_WRITE_TOKEN` | criada pela integração do Blob | só no servidor |
| `CLERK_AUTHORIZED_PARTIES` *(opcional)* | `https://SEU-PROJETO.vercel.app` | reforço extra do Clerk |

Depois de cadastrar ou mudar variáveis: **Deployments → Redeploy**.

## 7. Como entrar na área do jornalista

Digite o endereço completo com `#login` no final: `https://SEU-PROJETO.vercel.app/#login`.
O item "Login" existe no menu, mas fica escondido por CSS. A proteção de verdade está no servidor (sessão do Clerk + papel `jornalista`), não no esconderijo.

## 8. O que testar (nesta ordem)

| Teste | Esperado | Se falhar |
|---|---|---|
| Abrir o site sem `#login` | Menu com 7 abas, sem "Login"; abas vazias dizem "Nenhuma postagem ainda" | Mensagem "Não foi possível carregar as postagens": confira `DATABASE_URL` e se rodou o `schema.sql` |
| `GET /api/postagens` no navegador | `{"postagens":[]}` | 500: variável do Neon ou tabela ausente |
| `/#login` com senha errada | "Usuário ou senha incorretos." | — |
| `/#login` com a conta jornalista | Vai para a página Notícias com a faixa "Área do jornalista" e o botão "Criar nova postagem" no lugar do texto vazio | "Não foi possível iniciar o login": chave `pk_` ausente ou domínio não aceito pelo Clerk. "Sem permissão de jornalista": falta o `role` nos metadados |
| Conta do Clerk **sem** `role` | Recusada com 403, sem ver o botão | — |
| Criar postagem com e sem imagem | Aparece na categoria escolhida, com banner 16:9 | Erro ao publicar com imagem: confira o Blob (token e acesso público) |
| Abrir Artes como jornalista | Botão "Enviar arte"; imagem publicada aparece na galeria | Confira se rodou o `schema.sql` atualizado e se o Blob está configurado |
| Abrir o site em aba anônima | Matéria visível sem login, e nenhum botão de postar | — |
| `POST /api/postagens` sem login (ex.: `curl -X POST`) | 401 | — |
| `/#editor` sem login | Volta para `/#login` | — |

## 9. Observações importantes

- **O que eu não pude testar**: Clerk, Neon e Blob reais. Testei o código com versões simuladas deles. A parte do Clerk no navegador usa `clerk.client.signIn.create`, `setActive` e `session.getToken` do `clerk-js@6`: se aparecer erro nessa etapa, mande a mensagem do console (sem chaves).
- **GitHub Pages**: não executa API nem banco, então login e publicação **não funcionam lá**. O site em si abre, mas sem postagens. O caminho é a Vercel.
- **Mural de avisos**: veja a seção 11.
- Limite de 4,5 MB por requisição na Vercel: a imagem é reduzida no navegador para 1280×720 (JPEG) antes de enviar.

## 10. Área do jornalista (recursos)

- **Perfil**: clique na foto/nome no canto superior direito. O nome de exibição começa igual ao nome de usuário do Clerk e pode ser trocado livremente (maiúsculas, acentos, espaços). O nome de usuário não muda nem aparece no site. A foto fica no Blob. Ao trocar o nome ou a foto, as matérias antigas mostram o novo (o site busca o perfil atual do autor).
- **Anexar arquivo .md**: carrega o texto do arquivo no campo de conteúdo. Se o arquivo começar com `# Título` e o título estiver vazio, essa linha vira o título. Imagens no .md precisam ser links `https://...`.
- **Markdown aceito**: `#`/`##` subtítulo, `###` subtítulo menor, `>` citação, listas (`-` e `1.`), `---`, `**negrito**`, `*itálico*`, `` `código` ``, `[texto](https://link)`, `![descrição](https://imagem)`. HTML escrito no texto aparece como texto (nunca é executado).
- **Imagem do final**: opcional, sem formato fixo (o maior lado é limitado a 1600 px), aparece sempre depois do texto.
- **Editar postagem**: o lápis abaixo da lixeira abre o editor preenchido. Salvar atualiza a matéria existente, sem alterar a data nem sua posição na lista, e sem exibir uma indicação de edição.
- **Excluir**: lixeira no canto superior esquerdo de cada cartão (só para jornalista), com confirmação. Apaga a matéria e as imagens dela do Blob. Qualquer jornalista pode excluir qualquer matéria.
- **Artes**: é uma galeria independente das categorias de matérias; veja a seção 12.

- **Fixar matéria**: botão de alfinete no canto superior direito de cada cartão (só o jornalista vê e clica). A matéria fixada sobe para o topo da aba em que está; havendo várias, a fixada por último vem primeiro. Fixada, o alfinete fica escuro e **todos** o veem (visitantes não conseguem clicar). Rode o `schema.sql` atualizado no Neon antes de enviar o código novo (cria a coluna `fixado_em`); a rota `PATCH /api/postagens?id=...` confere no servidor o papel `jornalista`.

- **Prévia nas redes sociais (Open Graph)**: cada matéria tem um endereço próprio, `https://SEU-PROJETO.vercel.app/p/NÚMERO`, em que o servidor (`api/compartilhar.js`) monta o título, a descrição (começo do texto) e a imagem de capa a partir do banco. Na tela de leitura, clique em **Copiar link** para copiar esse endereço, próprio para compartilhar. Quem abre esse link é levada direto para a matéria no site (`/#post-NÚMERO`). O número aparece no endereço quando você abre uma matéria (`#post-NÚMERO`). Links antigos com `#` continuam abrindo, mas sem prévia própria. Sem capa, a prévia usa o banner do portal. As redes guardam a prévia em cache: para atualizar uma já compartilhada, use o depurador de links do Facebook (developers.facebook.com/tools/debug).

- **Fixar matéria**: botão de alfinete no canto superior direito de cada cartão (só o jornalista vê e clica). A matéria fixada sobe para o topo da aba em que está; havendo várias, a fixada por último vem primeiro. Fixada, o alfinete fica escuro e **todos** o veem (visitantes não conseguem clicar). Rode o `schema.sql` atualizado no Neon antes de enviar o código novo (cria a coluna `fixado_em`); a rota `PATCH /api/postagens?id=...` confere no servidor o papel `jornalista`.

## 11. Mural de Avisos (conta da diretoria)

- **Quem publica**: só quem tem `{ "role": "diretoria" }` no *Public metadata* do usuário no Clerk. Jornalista não publica aviso e diretoria não publica matéria (o servidor confere o papel em cada rota). Os dois papéis podem editar o próprio perfil (nome e foto).
- **Como é**: cartão simples no estilo de mensagem, sem título: foto/nome de quem postou em cima, texto puro (emojis e quebras de linha valem; HTML aparece como texto), imagem opcional sempre no fim, de ponta a ponta do cartão e na proporção original, e a hora no canto inferior direito. Não é clicável. Máximo de 2000 caracteres.
- **Entrar**: `/#login` com a conta da diretoria; cai direto no Mural, onde o formulário "Novo aviso" aparece como primeiro cartão. A lixeira (com confirmação) aparece em cada aviso.
- **Banco**: rode o `schema.sql` atualizado no SQL Editor do Neon (cria a tabela `avisos`). Sem isso o Mural fica vazio/erro 500, mas as matérias continuam funcionando.
- Sem novas variáveis de ambiente e sem novos pacotes.

## 12. Galeria de Artes

- **Quem publica, edita e exclui**: jornalistas autenticados, com a mesma conta usada para publicar matérias.
- **Como é**: botão "Enviar arte" abre uma janela própria com imagem obrigatória e legenda opcional (até 140 caracteres). A legenda aceita links no formato `[texto](https://exemplo.com)`; endereços HTTP/HTTPS válidos aparecem como links clicáveis, abertos em nova aba. O lápis abaixo da lixeira abre a mesma janela preenchida para editar a legenda ou substituir a imagem, sem alterar a data nem a posição na galeria. A imagem mantém sua proporção; o autor e a data aparecem na galeria.
- **Banco e imagens**: rode o `schema.sql` atualizado no Neon antes de implantar o código. Ele cria a tabela `artes` e importa para ela, sem duplicar em execuções futuras, imagens de postagens antigas na categoria Artes. Novas artes ficam na tabela independente e no Blob.
- Artes não são mais uma categoria no editor de matérias; as demais abas e o Mural mantêm seus fluxos atuais.