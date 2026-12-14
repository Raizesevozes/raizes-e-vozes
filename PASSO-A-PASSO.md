# Raízes e Vozes: como colocar o site no ar e usar o painel

**Resumo:** o código fica no **GitHub**, o site roda no **Netlify** (grátis) e a equipe atualiza tudo em **seusite/admin**.
Leva uns 30 a 40 minutos na primeira vez. Depois disso, atualizar o site é só preencher campos no painel.

---

## O que tem na pasta

| Arquivo/pasta | Para que serve |
|---|---|
| `index.html` | O site |
| `conteudo/equipe.json`, `series.json`, `agenda.json`, `apresentacao.json` | Os dados que o painel edita. Não precisa abrir. |
| `admin/` | O painel (Decap CMS) |
| `img/` | Logo e, em `img/uploads`, as fotos e capas enviadas pelo painel |
| `video/` | Vídeos de fundo (noite, pôr do sol, orla) |
| `netlify.toml` | Configuração do Netlify. Não mexer. |

---

## Parte 1: GitHub (onde o código fica guardado)

1. Crie uma conta em **github.com** (se ainda não tiver).
   Dica: dá para criar uma conta só do projeto, com um e-mail do Raízes e Vozes.
2. No canto superior direito, clique em **+** e depois em **New repository**.
   - **Repository name:** `raizes-e-vozes`
   - Marque **Public** ou **Private** (os dois funcionam).
   - Clique em **Create repository**.
3. Na página que abrir, clique no link **uploading an existing file**.
4. Descompacte o zip que te mandei. Abra a pasta `raizes-e-vozes-site` e **arraste tudo o que está dentro dela** para a página do GitHub.
   Arraste as pastas `admin`, `conteudo`, `img` e `video`, e os arquivos `index.html`, `netlify.toml` e este guia. Não arraste a pasta de fora.
5. Lá embaixo, clique em **Commit changes**.

## Parte 2: ajustar o nome do repositório no painel

1. No GitHub, abra `admin/config.yml` e clique no lápis (**Edit**).
2. Troque `SEU-USUARIO` pelo seu usuário do GitHub. Por exemplo: `repo: paulovinicius/raizes-e-vozes`.
3. Clique em **Commit changes**.

## Parte 3: Netlify (deixa o site no ar)

1. Entre em **netlify.com** e clique em **Sign up**, depois **Sign up with GitHub**.
2. Clique em **Add new project** (ou *Add new site*), depois **Import an existing project**, depois **GitHub**.
   Autorize e escolha `raizes-e-vozes`.
3. Deixe os campos de build **em branco** e clique em **Deploy**.
4. Em cerca de 1 minuto, o site está no ar, num endereço do tipo `algo-aleatorio.netlify.app`.
   Para mudar esse nome, vá em **Project configuration > Change project name**, por exemplo `raizesevozes`, que vira `raizesevozes.netlify.app`.

## Parte 4: login do painel (feito uma vez só)

O painel usa o login do GitHub, e o Netlify faz a ponte.

1. No GitHub, vá em **foto do perfil > Settings > Developer settings > OAuth Apps > New OAuth App**.
   - **Application name:** `Painel Raízes e Vozes`
   - **Homepage URL:** o endereço do site, por exemplo `https://raizesevozes.netlify.app`
   - **Authorization callback URL:** `https://api.netlify.com/auth/done` (exatamente assim)
   - Clique em **Register application**.
2. Copie o **Client ID**. Depois clique em **Generate a new client secret** e copie o **segredo**.
   Ele só aparece uma vez. Não mande esse segredo para ninguém, nem para mim.
3. No Netlify, vá em **Project configuration > Access & security > OAuth > Install provider**, escolha **GitHub** e cole o Client ID e o segredo.
4. Pronto. Acesse `https://seusite.netlify.app/admin` e clique em **Login with GitHub**.

## Parte 5: formulários (indicações e patrocínio)

1. No Netlify, abra o projeto, vá em **Forms** e clique em **Enable form detection**.
2. Volte em **Deploys** e clique em **Trigger deploy > Deploy project**, para ele enxergar os formulários.
3. Para receber aviso por e-mail, vá em **Project configuration > Notifications > Emails and webhooks > Form submission notifications > Add notification > Email notification**.
   Escolha o formulário `indicacao` ou `patrocinio` e coloque o e-mail do projeto. Faça uma vez para cada formulário.
4. Para ver tudo o que chegou, abra **Forms** no Netlify. Ficam lá nome, WhatsApp, quem foi indicado, a cota e assim por diante.

> O plano gratuito tem um limite mensal de envios de formulário. Confira o número no painel do Netlify, porque eles mudam isso de vez em quando.

## Parte 6: colocar a equipe no painel

Cada pessoa que vai editar precisa de uma conta no GitHub. No repositório, vá em **Settings > Collaborators > Add people** e envie o convite.
Alternativa mais simples: todo mundo usa a mesma conta do projeto.

---

## Usando o painel (o dia a dia)

Acesse **seusite/admin** e entre em **Conteúdo do site**. Lá aparecem quatro itens.

**Vídeo de apresentação** (o vídeo vertical da Joanny, na parte da essência)
- Suba o MP4 vertical 9:16, com até 1 minuto e meio e no máximo 25 MB: ele toca direto no site.
- Ou cole o link do Reel: o quadro vira um botão que abre o Instagram.
- Sem nenhum dos dois, aparece "Em breve".

**Equipe**
- Adicione ou edite cada pessoa: foto, nome, função, grupo (Coordenação, Diretoria, Comunicação, Mídia, Apoio) e descrição curta.
- Arraste para mudar a ordem.
- Foto: quadrada, cerca de 1000 x 1000 px, JPG até 500 KB.
- Para tirar os perfis fictícios, apague o integrante ou desligue a opção "É perfil de exemplo". O aviso "perfis de exemplo" some sozinho quando não sobrar nenhum.

**Séries**
- Capa vertical 4:5 (1080 x 1350 px), nome, descrição e **link do Instagram**.
- Com o link, aparece o botão **Assistir no Instagram**. Sem link, aparece "Em breve".

**Agenda**
- Data, horário, nome do evento ou cobertura, local, descrição e etiqueta.
- O site **coloca em ordem de data e esconde sozinho o que já passou**.
- Sem eventos futuros, aparece "Nova agenda em breve".

Depois de editar, clique em **Publish > Publish now**. O site atualiza em 1 ou 2 minutos.
Se não aparecer, recarregue a página com Ctrl+Shift+R; no celular, feche e abra de novo.

---

## Domínio próprio (depois)

Quando decidirem o domínio com a presidente, compre-o no registro.br. Depois, no Netlify, vá em **Domain management > Add a domain** e siga as instruções de DNS que ele mostrar.
Volte então na OAuth App do GitHub (Parte 4) e troque a **Homepage URL** pelo novo endereço.

## Se der problema

- **O painel abre mas o login dá erro:** confira a callback `https://api.netlify.com/auth/done` e se o `repo:` no `admin/config.yml` está com o usuário certo.
- **Os formulários não chegam:** veja se a detecção de formulários está ligada (Parte 5) e se foi feito um novo deploy depois de ligar.
- **Uma foto não aparece:** confira se é JPG ou PNG e se tem menos de 500 KB.
