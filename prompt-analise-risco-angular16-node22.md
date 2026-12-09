# Análise de risco: projeto Angular 16 com Node.js 22+

Você é um engenheiro sênior de frontend fazendo uma análise de risco **somente deste repositório** (o diretório atual). O objetivo é decidir se o projeto pode ir para produção sendo **buildado com Node.js 22 (>= 22.12)**, embora o Angular 16 só suporte oficialmente Node 16 e 18.

O relatório será comparado com os de outros projetos, então siga exatamente o catálogo de riscos, a escala de severidade e o modelo de relatório abaixo.

---

## Regras de execução

1. **Não altere código, configuração nem dependências do projeto.** Não faça commit, não crie branch e não rode `npm install <pacote>`, `npm update`, `ng update` ou `npm audit fix`.
   - Permitido: ler arquivos, rodar `npm ci`, `ng build`, testes, `npm ls`, `npm audit` e `node -v`.
   - Permitido gerar: `node_modules/`, `dist/` e os arquivos de relatório descritos no fim.
2. **Toda conclusão precisa de evidência.** Cite o arquivo e a linha (`package.json:23`), o comando e um trecho da saída. Não deduza.
3. **Quando não conseguir verificar algo**, marque como `NÃO VERIFICADO` e diga o motivo. Isso vale, por exemplo, para comando sem rede, CI não versionado ou Node 22 indisponível. Nunca marque como "OK" o que não foi verificado.
4. Se um comando demorar ou falhar por motivo do ambiente (rede, permissão), registre isso e siga para o próximo passo.
5. Escreva o relatório em português.

---

## Contexto fixo (não precisa pesquisar de novo)

Data de referência: dezembro de 2026.

| Fato | Valor | Fonte |
|---|---|---|
| Node suportado pelo Angular 16.x | `^16.14.0 \|\| ^18.10.0` | https://angular.dev/reference/versions |
| Primeiro Angular com Node 22 | 18.x (`^22.0.0`) | https://angular.dev/reference/versions |
| Node exigido pelo Angular 20+ | `^20.19.0 \|\| ^22.12.0 \|\| ^24.0.0` (22.0–22.10 removidos) | https://angular.dev/reference/versions |
| Angular 17.x | só Node 18 e 20 | https://angular.dev/reference/versions |
| Fim do suporte de segurança do Angular 16 | 08/11/2024 | https://endoflife.date/angular, https://angular.dev/reference/releases |
| Fim de vida do Node 18 / 20 / 22 / 24 | 30/04/2025 / 30/04/2026 / 30/04/2027 / 30/04/2028 | https://github.com/nodejs/release#release-schedule |
| `require(esm)` habilitado por padrão | Node 22.12.0 | https://nodejs.org/en/blog/release/v22.12.0 |
| Stream highWaterMark 16→64 KiB; WebSocket global | Node 22.0.0 | https://nodejs.org/en/blog/announcements/v22-release-announce |
| `engines` é só aviso, a menos que `engine-strict=true` | npm | https://docs.npmjs.com/cli/v10/configuring-npm/package-json#engines |
| `node-sass` descontinuado, sem binários para Node 22 | Sass | https://sass-lang.com/blog/node-sass-is-end-of-life/ |
| `@nguniversal` (SSR do Angular 16) arquivado | 22/11/2024 | https://github.com/angular/universal |

**Premissa da equipe:** os projetos **não usam SSR**. Verifique a premissa no passo 3. Se encontrar SSR, o risco R04 vira **Alto** e isso deve aparecer em destaque no resumo.

---

## Escala de severidade

- **Grave:** impede ir para produção ou expõe usuários a risco sério e imediato. Exemplos: build falha, artefato quebrado, SSR rodando em runtime sem suporte, vulnerabilidade crítica explorável no código que vai para o navegador.
- **Alto:** risco relevante e provável. Exige mitigação ou aceite formal antes do go-live.
- **Médio:** risco real, mas controlável com processo ou configuração. Precisa estar no plano de ação.
- **Baixo:** impacto pequeno ou improvável. Basta registrar.
- **N/A:** não se aplica a este projeto. Justifique com evidência.

---

## Passos

### Passo 1. Inventário
Leia, quando existirem:
- `package.json` e `package-lock.json` (ou `yarn.lock` / `pnpm-lock.yaml`)
- `angular.json`, `.nvmrc`, `.node-version`, `.tool-versions`, `.npmrc`, `.browserslistrc`
- `Dockerfile*`, `docker-compose*`
- Pipelines de CI: `.github/workflows/*`, `.gitlab-ci.yml`, `azure-pipelines*.yml`, `Jenkinsfile`, `bitbucket-pipelines.yml`

Registre:
- versões exatas de `@angular/core`, `@angular/cli`, `@angular-devkit/build-angular`, `typescript`, `rxjs` e `zone.js` (do lockfile, não do range);
- builder usado em `angular.json` (`browser`, `browser-esbuild`, `application`, `@angular-builders/*` ou outro customizado);
- gerenciador de pacotes e versão do lockfile.

### Passo 2. Versão do Node em cada ambiente
Liste a versão de Node declarada em cada lugar: `.nvmrc`, `engines`, Dockerfile (`FROM node:...`) e CI (`node-version`, imagens). Também rode `node -v` localmente.
Compare tudo e aponte:
- divergências entre ambientes;
- versões abaixo de 22.12;
- versões ímpares (23, 25);
- versões em fim de vida (18, 20);
- ranges abertos como `lts/*`, `latest`, `node:22` sem minor, ou `>=`.

### Passo 3. Confirmar ausência de SSR
Procure:
- `@nguniversal/*` e `@angular/platform-server` no `package.json`;
- arquivos `server.ts` ou `main.server.ts`;
- targets `server`, `prerender` ou `app-shell` em `angular.json`;
- scripts `serve:ssr`, `build:ssr` ou `prerender`.

Conclua se há SSR, prerender ou app-shell. Prerender e app-shell também executam Node no build, então registre-os mesmo que não haja servidor SSR.

### Passo 4. Dependências nativas e descontinuadas
- `npm ls node-sass` e busca por `node-sass` no lockfile.
- No `package-lock.json` (v2/v3), liste os pacotes com `"hasInstallScript": true`. Sinalize os que compilam código nativo (`node-gyp`, `node-pre-gyp`, `prebuild-install`, `binding.gyp`).
- Procure pacotes notoriamente descontinuados no build e nos testes: `node-sass`, `protractor`, `tslint`, `codelyzer` e `karma` (descontinuado, mas funcional; só registre).

### Passo 5. Saúde da árvore de dependências
- `npm ls --all 2>&1 | grep -Ei "invalid|missing|ERESOLVE|peer"` e resuma os problemas.
- Liste bibliotecas de terceiros do ecossistema Angular (Material, PrimeNG, NgRx, ngx-*, Kendo etc.) e a versão de cada uma. Sinalize as que também estão sem suporte.
- `npm audit --json`, se houver rede: totais por severidade e as vulnerabilidades **high/critical** em pacotes que vão para o bundle do navegador (`dependencies`), separadas das que só afetam o build (`devDependencies`).

### Passo 6. Build e testes com Node 22 (se disponível)
Se `node -v` for >= 22.12, execute em sequência e guarde a saída de cada comando:
1. `npm ci` (registre avisos `EBADENGINE` e falhas de scripts de instalação)
2. `npx ng version` (registre o aviso "not supported by Angular", se houver)
3. `npx ng build --configuration production` (sucesso ou falha, tempo, avisos novos, tamanho do bundle principal)
4. `npx ng test --watch=false --browsers=ChromeHeadless`, se houver testes unitários configurados e um navegador disponível
5. Testes e2e, se houver configuração e for viável rodar

Se o Node 22.12+ não estiver disponível, marque o passo inteiro como `NÃO VERIFICADO` e diga qual versão estava presente.

### Passo 7. Pontos sensíveis a `require(esm)` (Node 22.12+)
Procure configurações de build e teste carregadas pelo Node que possam depender do fallback `ERR_REQUIRE_ESM`:
- `jest.config.*` e versão de `jest-preset-angular`;
- `karma.conf.*`;
- configs de webpack customizado (`@angular-builders/custom-webpack`, `extra-webpack.config.*`);
- `proxy.conf.js`, `postcss.config.*`, `tailwind.config.*`;
- scripts em `scripts/` ou `tools/` que usam `require`.

Liste o que encontrou e diga se o build e os testes do passo 6 cobriram esses arquivos.

### Passo 8. Classificar os riscos
Preencha **todos** os riscos do catálogo abaixo, sem inventar outros IDs. Se encontrar algo fora do catálogo, use `R99-x`.

| ID | Risco | Severidade padrão (sem SSR) | Quando subir | Quando descer / N/A |
|---|---|---|---|---|
| R01 | Angular 16 sem patches de segurança | Alto | Grave se o `npm audit` mostrar high/critical em `@angular/*` ou em dependências do bundle | Nunca abaixo de Alto |
| R02 | Fim de vida do Node 22 (30/04/2027) no build | Baixo–Médio | Alto se o build roda em Node 18/20 hoje | — |
| R03 | `node-sass` ou dependências nativas | Médio se existirem | Grave se o `npm ci` ou o build falhar no Node 22 | N/A se não houver nenhuma |
| R04 | SSR / prerender / app-shell executando no Node | N/A | Alto se houver SSR; Médio se houver só prerender ou app-shell | — |
| R05 | Mudança de `require(esm)` no Node 22.12+ | Baixo | Médio se houver configs customizadas (passo 7) não cobertas pelo passo 6 | — |
| R06 | Combinação fora da matriz oficial do Angular | Baixo–Médio | Médio se o passo 6 não pôde ser executado | Baixo se build e testes passaram no Node 22.12+ |
| R07 | Divergência de versão de Node entre dev, CI e Docker | Médio | Alto se o artefato de produção é gerado em Node diferente do testado | Baixo se tudo está fixado na mesma versão exata |
| R08 | Caminho de upgrade (17 exige Node 18/20; 20+ exige 22.12+) | Médio | Alto se o Node fixado for 22.0–22.11 | — |
| R09 | `engines` / `engine-strict` ausentes | Baixo | Médio se não houver nenhuma declaração de versão de Node no repositório | — |
| R10 | Ferramentas de teste descontinuadas (Protractor, TSLint, Karma) | Baixo | Médio se os testes falharem no Node 22 | N/A se não houver |
| R11 | Bibliotecas de terceiros sem suporte ou com peer deps quebradas | Baixo–Médio | Alto se alguma bloquear a migração do Angular ou tiver vulnerabilidade high/critical | — |
| R12 | Versão ímpar ou não-LTS de Node (23, 25) em algum ambiente | N/A | Alto se encontrada | — |

### Passo 9. Veredito
Use exatamente uma das opções:
- **APTO:** nenhum risco Grave ou Alto além do R01, build e testes verificados no Node 22.12+.
- **APTO COM RESSALVAS:** nenhum risco Grave, mas há riscos Altos além do R01 ou itens importantes `NÃO VERIFICADO`. Liste as ressalvas.
- **NÃO APTO:** existe pelo menos um risco Grave. Diga o que precisa ser resolvido.

O R01 está presente em todos os projetos Angular 16 e não impede, sozinho, o veredito APTO. Ele exige aceite formal de risco com prazo de migração.

---

## Saída

Crie dois arquivos na raiz do repositório:

### 1. `RISCO-NODE22-<nome-do-projeto>.md`

```markdown
# Análise de risco Node 22: <nome do projeto>

**Data:** <data> · **Repositório:** <caminho/URL> · **Commit analisado:** <hash curto>
**Veredito:** APTO | APTO COM RESSALVAS | NÃO APTO

## 1. Resumo executivo
<3 a 6 frases: veredito, principais riscos, o que precisa ser feito antes do go-live.>

## 2. Inventário
| Item | Valor | Evidência |
|---|---|---|
| @angular/core | | |
| @angular/cli | | |
| Builder | | |
| TypeScript | | |
| Gerenciador de pacotes / lockfile | | |
| SSR / prerender / app-shell | Sim/Não | |
| Node em .nvmrc / engines / Docker / CI / local | | |

## 3. Matriz de riscos
| ID | Risco | Severidade | Evidência | Mitigação recomendada |
|---|---|---|---|---|
| R01 | ... | ... | ... | ... |
(todos de R01 a R12, mais R99-x se houver)

## 4. Verificações executadas
| Passo | Comando / ação | Resultado | Observações |
|---|---|---|---|

## 5. Itens não verificados
<lista com o motivo de cada um>

## 6. Plano de ação
| Prioridade | Ação | Risco tratado | Esforço estimado (P/M/G) |
|---|---|---|---|

## 7. Dependências relevantes para a migração do Angular
<bibliotecas de terceiros e a versão mínima de cada uma compatível com Angular 18+/atual, se souber; senão, "verificar">

## 8. Fontes
<links do contexto fixo usados no relatório>
```

### 2. `risco-node22.json`
Resumo em formato fixo, para consolidar vários projetos depois:

```json
{
  "projeto": "",
  "data": "",
  "commit": "",
  "veredito": "APTO | APTO COM RESSALVAS | NÃO APTO",
  "angular_core": "",
  "angular_cli": "",
  "builder": "",
  "ssr": false,
  "prerender_ou_app_shell": false,
  "node": { "nvmrc": null, "engines": null, "docker": null, "ci": null, "local": null },
  "build_node22": "SUCESSO | FALHA | NAO_VERIFICADO",
  "testes_node22": "SUCESSO | FALHA | NAO_VERIFICADO | SEM_TESTES",
  "audit": { "critical": null, "high": null, "moderate": null, "low": null },
  "riscos": {
    "R01": "", "R02": "", "R03": "", "R04": "", "R05": "", "R06": "",
    "R07": "", "R08": "", "R09": "", "R10": "", "R11": "", "R12": ""
  },
  "nao_verificados": [],
  "acoes_prioritarias": []
}
```

Valores de severidade em `riscos`: `"Grave"`, `"Alto"`, `"Médio"`, `"Baixo"` ou `"N/A"`.

Ao terminar, mostre no chat apenas o veredito, a matriz de riscos resumida (ID e severidade) e o caminho dos dois arquivos gerados.
