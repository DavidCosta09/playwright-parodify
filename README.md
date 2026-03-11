## Parodify Playwright

Suite de testes end‑to‑end (E2E) para a aplicação **Parodify** (`https://parodify.vercel.app`) usando o **Playwright Test**.

Os testes acessam diretamente o ambiente hospedado em produção/staging, conforme definido no `playwright.config.ts` (`baseURL: https://parodify.vercel.app`).

---

### Requisitos

- **Node.js** 18 ou superior
- **npm** (ou outro gerenciador compatível)

---

### Instalação

No diretório do projeto:

```bash
npm install
```

Caso ainda não tenha os navegadores do Playwright instalados globalmente, você pode rodar:

```bash
npx playwright install
```

---

### Estrutura do projeto

- **`tests/`**: arquivos de teste E2E (por exemplo, `player.spec.ts`).
- **`playwright.config.ts`**: configuração do Playwright (diretório de testes, `baseURL`, browsers, vídeo, trace, etc.).

Os testes atualmente estão configurados para rodar:

- No diretório `./tests`
- Em paralelo (quando não está em CI)
- Usando o navegador **Chromium** (perfil `Desktop Chrome`)
- Com:
  - vídeo habilitado (`video: 'on'`)
  - trace na primeira tentativa de retry (`trace: 'on-first-retry'`)

---

### Executando os testes

Rodar toda a suíte:

```bash
npx playwright test
```

Rodar um arquivo de teste específico:

```bash
npx playwright test tests/player.spec.ts
```

Rodar em modo UI (explorando testes visualmente):

```bash
npx playwright test --ui
```

---

### Relatório de testes

Após uma execução de testes, para abrir o relatório HTML:

```bash
npx playwright show-report
```

Por padrão, o Playwright gera o relatório na pasta `playwright-report/`.

---

### Configuração do Playwright

As principais opções estão em `playwright.config.ts`:

- **`testDir`**: `./tests`
- **`baseURL`**: `https://parodify.vercel.app`
- **`reporter`**: `html`
- **`fullyParallel`**: `true`
- **`retries`**: `2` em CI, `0` local
- **`workers`**: `1` em CI, `auto` local

Você pode ajustar essas opções conforme o ambiente (por exemplo, apontar `baseURL` para um ambiente de homologação ou local).

---

### Scripts úteis (opcional)

Se quiser, você pode adicionar no `package.json` alguns scripts para facilitar o uso:

```json
"scripts": {
  "test": "npx playwright test",
  "test:ui": "npx playwright test --ui",
  "test:report": "npx playwright show-report"
}
```

Assim, os comandos ficariam:

```bash
npm test
npm run test:ui
npm run test:report
```

