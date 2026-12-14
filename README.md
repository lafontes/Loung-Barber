# Loung Barber

Projeto da Loung Tech. A aplicação fica diretamente na raiz do repositório.

- `public/` contém index.html, admin.html, scripts, estilos, imagens e fontes.
- `api/quadro.js` recebe as chamadas da Vercel e usa o adaptador Turso em `server/libsql.mjs`.
- `build.mjs` reúne o catálogo, os arquivos públicos e a lógica de `server/` em `dist/server/index.js` e copia a configuração de `.openai/`.
- `scripts/` contém ferramentas locais, `drizzle/` guarda as migrações e `tests/` contém a suíte de operação.

## Desenvolvimento

Na raiz do repositório, com Node.js 24.x e npm, execute os comandos abaixo. No PowerShell, use `npm.cmd` se a execução de scripts estiver restrita.

```sh
npm ci
npm run build
npm test
npm run dev
```

Abra [a vitrine](http://127.0.0.1:3000/) e [o painel](http://127.0.0.1:3000/admin). O servidor recompila ao iniciar e usa SQLite local em `quadro.local.sqlite`. Os testes usam um banco em memória. Nenhum desses comandos exige acesso ao Turso.

## Publicação

| Configuração da Vercel | Valor |
| --- | --- |
| Framework Preset | Other |
| Root Directory | `./` (raiz do repositório) |
| Install Command | `npm ci` |
| Build Command | `npm run build` |
| Output Directory | `public` |
| Node.js | `24.x` |

Configure `TURSO_DATABASE_URL` e `TURSO_AUTH_TOKEN` no ambiente da função, conforme [.env.example](.env.example). Importe o repositório na Vercel, valide uma Preview com banco de testes e siga o [procedimento de publicação](PUBLICAR.md) antes de promover a versão.
