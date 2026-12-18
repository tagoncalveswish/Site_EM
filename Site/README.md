# Site easy mat

Site de uma só página da **easy mat**, explicações de Matemática no Algarve, presenciais e online.

Foi feito só com HTML, CSS e JavaScript simples, sem frameworks nem passos de compilação. Por isso, funciona diretamente no GitHub Pages: o que estiver nesta pasta é exatamente o que aparece no site.

## Estrutura

| Ficheiro / pasta | Para que serve |
| --- | --- |
| `index.html` | Todo o conteúdo do site: textos, secções, links e contactos. |
| `css/style.css` | Aspeto do site: cores, tipos de letra, espaçamentos e adaptação ao telemóvel. |
| `js/main.js` | Menu "hambúrguer", envio do formulário e ano no rodapé. Não é preciso editar. |
| `img/logo.png` | Logótipo (aparece na entrada do site). |
| `img/sala-aulas-presenciais.jpg` | Fotografia da sala (secção Aulas Presenciais). |
| `img/aulas-online-aluno.jpg` | Fotografia do aluno no vídeo da ilustração das aulas online. |
| `img/simbolo.svg` | Símbolo da pirâmide no menu. |
| `img/nome.svg` | Nome "easy mat" do logótipo, à direita da pirâmide no menu. |
| `img/favicon.svg`, `img/favicon-32.png` | Ícone do separador do browser. |
| `img/apple-touch-icon.png` | Ícone quando o site é adicionado ao ecrã principal do iPhone. |
| `img/og-image.png` | Imagem que aparece quando o link é partilhado no Facebook ou no WhatsApp (1200 × 630 px). |
| `.nojekyll` | Indica ao GitHub Pages que deve publicar os ficheiros tal como estão. Não apagar. |

## Pré-visualizar no computador

1. No VS Code, abrir o separador **Extensões** (Ctrl+Shift+X), procurar **Live Server** (de Ritwick Dey) e instalar.
2. Abrir a pasta do site no VS Code (**Ficheiro → Abrir pasta…**).
3. Clicar com o botão direito no `index.html` e escolher **Open with Live Server**.
4. O site abre no browser e atualiza-se sozinho sempre que um ficheiro é guardado.

Para ver como fica no telemóvel: no browser, carregar em **F12** e depois em **Ctrl+Shift+M** (vista de dispositivo móvel).

Também funciona abrir o `index.html` com duplo clique, mas assim o envio do formulário pode falhar. O formulário só funciona de certeza com o Live Server ou depois de o site estar publicado.

## Editar textos

Todos os textos estão no `index.html`. Os sítios a personalizar estão assinalados com comentários deste tipo:

```html
<!-- EDITAR: ... -->
```

Para os ver todos, carregar em **Ctrl+Shift+F** no VS Code e procurar `EDITAR`.

Cuidados ao editar:

- Mudar só o texto entre as etiquetas, por exemplo em `<p>texto</p>`, sem apagar `<p>` nem `</p>`.
- O título e a descrição que aparecem no Google estão no início do ficheiro, em `<title>` e `<meta name="description">`.
- Depois de mudar, guardar (Ctrl+S) e confirmar o resultado no Live Server.

## Dados a substituir antes de publicar

Os contactos estão em vários sítios da página. Para os trocar todos de uma vez, usar **Procurar e substituir em todos os ficheiros** (Ctrl+Shift+H) no VS Code:

| Procurar | Substituir por |
| --- | --- |
| `351XXXXXXXXX` | Número de telemóvel/WhatsApp com o indicativo 351, sem espaços nem "+". |
| `email@example.com` | Email de contacto. |
| `https://formspree.io/f/SUBSTITUIR` | Endereço do formulário no Formspree (ver abaixo). |

O endereço do site (`https://tagoncalveswish.github.io/Site_EM/`) já está preenchido. Só é preciso trocá-lo se o site passar a ter um domínio próprio.

Os links do Facebook, do Instagram e do YouTube já são os das páginas atuais. Aparecem no cabeçalho (ícones), no rodapé e nos dados estruturados para o Google, no início do `index.html`.

## Trocar imagens

- **Logótipo** (`img/logo.png`): substituir o ficheiro por outro com o mesmo nome. Idealmente, PNG com fundo transparente e cerca de 600 px de largura. Se a proporção do novo logótipo for diferente, atualizar também `width` e `height` dessa imagem no `index.html`.
- **Fotografia da sala** (`img/sala-aulas-presenciais.jpg`): substituir o ficheiro por outro com o mesmo nome, vertical e com a proporção 3 × 4 (por exemplo 1200 × 1600 px). Se a proporção for diferente, atualizar também `width` e `height` dessa imagem no `index.html`.
- **Ilustração das aulas online**: está desenhada diretamente no `index.html` (bloco `<svg>` da secção Aulas Online). Usa duas imagens de `img/`: o logótipo (`img/logo.png`) no vídeo do explicador e a fotografia `img/aulas-online-aluno.jpg` no vídeo do aluno. Para trocar a foto do aluno, substituir esse ficheiro por outro com o mesmo nome e a mesma proporção (608 × 496 px, cara ao centro). A fotografia atual é de Kampus Production, no [Pexels](https://www.pexels.com/photo/6829577/), com licença gratuita. Para pôr uma fotografia no lugar da ilustração toda, seguir as instruções do comentário que está por cima desse bloco.
- **Símbolo e nome do menu e ícones do separador**: substituir `img/simbolo.svg`, `img/nome.svg` (o nome "easy mat", com as mesmas formas do logótipo), `img/favicon.svg`, `img/favicon-32.png` (32 × 32 px) e `img/apple-touch-icon.png` (180 × 180 px, fundo branco).
- **Imagem de partilha** (`img/og-image.png`): manter 1200 × 630 px e o conteúdo importante ao centro, porque o WhatsApp às vezes corta as laterais.
- **Fotografias novas**: guardar em `img/`, reduzir antes para no máximo 1600 px de largura e comprimir, por exemplo em [squoosh.app](https://squoosh.app) (formato WebP ou JPG). Escrever sempre um texto `alt` que descreva a imagem, por exemplo `alt="Aluno a resolver um exercício no quadro"`.

## Formulário de contacto (Formspree)

O formulário envia os pedidos para o seu email através do [Formspree](https://formspree.io), um serviço gratuito que funciona com sites estáticos.

1. Criar uma conta gratuita em formspree.io.
2. Carregar em **New Form**, dar um nome (por exemplo "Site easy mat") e indicar o email onde quer receber os pedidos.
3. Copiar o endereço do formulário, que tem este aspeto: `https://formspree.io/f/abcdwxyz`.
4. No `index.html`, substituir `https://formspree.io/f/SUBSTITUIR` por esse endereço.
5. Depois de publicar o site, fazer um envio de teste. No primeiro envio, o Formspree pode pedir para confirmar o email.

O plano gratuito tem um limite de envios por mês (consultar no site do Formspree). Enquanto o formulário não estiver configurado, o site mostra uma mensagem a sugerir o WhatsApp ou o email.

## Avaliações

As três avaliações são reais e vêm da página de Facebook da easy mat, assinadas só com o primeiro nome e a inicial do apelido. Para acrescentar ou trocar uma avaliação, copiar um bloco `<figure class="testemunho"> … </figure>` inteiro no `index.html` e mudar o texto e a assinatura. Publicar só avaliações com autorização de quem as escreveu (no caso de menores, dos encarregados de educação).

## Cores e tipos de letra

- As cores estão no início do `css/style.css`, em `:root`. São as do guia **Identidade & Marca**. Mudar uma cor aí muda-a em todo o site.
- Os tipos de letra são o **Montserrat** (títulos) e o **Inter** (texto), carregados a partir do Google Fonts no início do `index.html`.

## Publicar no GitHub Pages

O site está no repositório [tagoncalveswish/Site_EM](https://github.com/tagoncalveswish/Site_EM), juntamente com as pastas Identidade & Marca e Mockup pdf do site. O workflow `.github/workflows/deploy-pages.yml` (na raiz do repositório) publica só esta pasta `Site` no GitHub Pages.

Endereço do site: **https://tagoncalveswish.github.io/Site_EM/**

Configuração única no GitHub: no repositório, abrir **Settings → Pages** e, em **Build and deployment → Source**, escolher **GitHub Actions**.

Depois de publicar:

1. Testar a pré-visualização de partilha no [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/).
2. Testar os dados estruturados no [Teste de resultados avançados do Google](https://search.google.com/test/rich-results).

## Atualizar o site depois de publicado

Na pasta Site EM (a raiz do repositório), no terminal do VS Code:

```bash
git add .
git commit -m "Descrever a alteração"
git push
```

Cada envio com alterações na pasta `Site` publica o site de novo. O progresso aparece no separador **Actions** do repositório, e o site atualiza-se um a dois minutos depois. Também é possível publicar à mão: **Actions → Publicar site no GitHub Pages → Run workflow**.

## Privacidade

- O formulário recolhe dados pessoais (nome, email e telefone). Só devem ser usados para responder ao pedido, como diz a caixa de consentimento.
- O site carrega os tipos de letra do Google Fonts, que comunicam com servidores da Google. Antes de divulgar o site, vale a pena acrescentar uma página de política de privacidade.
