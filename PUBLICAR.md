# Publicar o Loung Barber na Vercel

## Verificar localmente

Na raiz do repositório, com Node.js 24.x e npm, execute os comandos abaixo. No PowerShell, use `npm.cmd` se a execução de scripts estiver restrita.

```sh
npm ci
npm run build
npm test
npm run dev
```

Abra [a vitrine](http://127.0.0.1:3000/) e [o painel](http://127.0.0.1:3000/admin). O servidor recompila ao iniciar e usa SQLite local em `quadro.local.sqlite`. Os testes usam um banco em memória. Nenhum desses comandos exige acesso ao Turso.

## Configurar o projeto

Importe `lafontes/Loung-Barber` ou abra o projeto existente. Em Settings, remova o antigo Root Directory `quadro-barbearia` e confira os valores abaixo. Remova substituições conflitantes no painel.

| Configuração da Vercel | Valor |
| --- | --- |
| Framework Preset | Other |
| Root Directory | `./` (raiz do repositório) |
| Install Command | `npm ci` |
| Build Command | `npm run build` |
| Output Directory | `public` |
| Node.js | `24.x` |

A raiz contém `package.json`, `package-lock.json`, `build.mjs`, `vercel.json` e as pastas da aplicação. A Vercel serve `public/index.html` em `/` e `public/admin.html` em `/admin`. Apenas `/api/*` segue para `api/quadro.js`. O build gera `dist/server/index.js` a partir de `server/` e `public/`. A função importa esse arquivo e o inclui explicitamente com `includeFiles`. Mantenha `dist/` fora do Git.

Em Environment Variables, cadastre `TURSO_DATABASE_URL` e `TURSO_AUTH_TOKEN` do mesmo banco, com permissão de escrita. Preserve as credenciais existentes em Production. Use um banco separado em Preview. Não coloque valores reais em `.env.example` ou em `public/`.

## Validar e publicar

1. Envie uma branch para o GitHub e abra a Preview da Vercel. Confira o log de instalação e build e a presença da função `api/quadro`.
2. Confira `/`, `/admin`, `/style.css`, `/fonts/display.ttf` e `/img/hero.webp`. Sem sessão, `/api/me` deve retornar HTTP 200 com `{"role":null}`. Confira também o catálogo em `/api/store` para validar a leitura do banco.
3. Depois da aprovação, faça merge na branch de produção configurada e confira a publicação. Se alterar variáveis, gere um novo deploy para aplicá-las.

## Inicialização opcional de um banco novo e vazio

Pule esta seção para bancos existentes. Este procedimento aplica migrações de `drizzle/` e cria o primeiro administrador. Execute somente com autorização específica para o banco de destino.

No PowerShell integrado ao VS Code, execute npm ci. Depois, preencha a URL do Turso e use as entradas protegidas do PowerShell para informar token e senha. Troque o e-mail pelo do dono da barbearia.

```powershell
npm ci
$env:TURSO_DATABASE_URL = Read-Host "URL do banco Turso"
$token = Read-Host "Token de escrita do banco" -AsSecureString
$senha = Read-Host "Senha nova do administrador (12 ou mais caracteres)" -AsSecureString
$env:TURSO_AUTH_TOKEN = [System.Net.NetworkCredential]::new('', $token).Password
$env:QUADRO_ADMIN_PASSWORD = [System.Net.NetworkCredential]::new('', $senha).Password
try {
    node scripts/init-vercel.mjs dono@exemplo.com
} finally {
    Remove-Item Env:TURSO_DATABASE_URL, Env:TURSO_AUTH_TOKEN, Env:QUADRO_ADMIN_PASSWORD
}
```

O script informa as migrações aplicadas e confirma a criação do administrador. Se rodar de novo com o mesmo banco e e-mail, ele preserva a senha que já existe. A URL e o token devem apontar para o banco novo do ambiente escolhido.
