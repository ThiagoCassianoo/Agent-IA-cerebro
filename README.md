# Cérebro Artificial

Projeto experimental com a proposta de criar um cérebro artificial. Este
repositório está no início: no momento, contém uma página de apresentação
estática e ainda não implementa um modelo de inteligência artificial.

## Site

A página apresenta a ideia do projeto e pode ser publicada diretamente na
[Vercel](https://vercel.com/). O arquivo `vercel.json` configura a publicação
do `index.html`, sem necessidade de instalar dependências ou executar um build.

## Publicar na Vercel

1. Importe este repositório na Vercel ou faça um novo deploy do projeto existente.
2. Use a raiz do repositório como **Root Directory**.
3. Faça o deploy. Não são necessários comando de instalação ou comando de build.

Se o projeto já estiver conectado à Vercel, faça um novo deploy após enviar estes
arquivos para o GitHub. Confira também se o **Root Directory** está apontando
para a raiz do repositório.

## Executar localmente

Com Python 3 instalado, execute na raiz do repositório:

```bash
python3 -m http.server 8000
```

Abra <http://localhost:8000>.

## Estrutura

- `index.html` — página estática do projeto.
- `vercel.json` — configuração de publicação na Vercel.

## Próximos passos

- Definir o escopo e as funcionalidades do cérebro artificial.
- Escolher a arquitetura e as tecnologias para a aplicação.
- Implementar e documentar as funcionalidades conforme forem desenvolvidas.
