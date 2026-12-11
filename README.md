# Rito no Windows: relato de teste local

Relato de um teste local do [Rito](https://github.com/matheusmongarde/rito) feito no Windows 11, com passo a passo reproduzível e as verificações que fiz antes de rodar o código.

> **Isto não é atestado nem auditoria de segurança.** É um relato de teste com escopo limitado (seção 6), válido só para o commit indicado. Cada atualização do Rito traz código novo, que precisa ser conferido de novo.

- **Commit testado:** `c95a63269f8c793caaddeccbd60367c5c0d90605` (11/12/2026)
- **Ambiente:** Windows 11 Pro, Node.js 24.18.0, Git 2.56, PowerShell 5.1
- **Dados:** somente fictícios
- **Autor:** Alvaro Sergio de Souza Junior ([@alvarodorio](https://github.com/alvarodorio)). Relato pessoal, sem vínculo com nenhuma instituição.

## 1. Resultado

| Item | Resultado |
|---|---|
| Origem das dependências | Todas do registry oficial do npm, com hash de integridade no lockfile |
| `npm audit` | 0 vulnerabilidades (API e painel) |
| Testes do projeto (`npm test`) | 291 de 299 passaram. As 7 falhas são de PDF/peticionamento, por causa das opcionais omitidas de propósito (seção 4) |
| Exposição de rede | Banco (5433), API (3000) e painel (5173) escutam só em `127.0.0.1` |
| Rito Coletor (certificado digital) | Controles importantes presentes (seção 5) |

## 2. Passo a passo no Windows (PowerShell)

O `INSTALAR.md` do projeto cobre só Linux. No Windows, o modo de teste local funciona sem Postgres e sem Docker.

Pré-requisitos: Node.js 24 ou superior e Git. **Não faça o teste dentro do OneDrive**, porque o `node_modules` tem milhares de arquivos e fica sincronizando sem necessidade.

```powershell
mkdir C:\rito-teste; cd C:\rito-teste
git clone https://github.com/matheusmongarde/rito.git
cd rito
git checkout c95a63269f8c793caaddeccbd60367c5c0d90605   # fixa a versão testada

# API: instalação mínima, sem opcionais (WhatsApp não oficial, PDF) e sem scripts de instalação
cd api
npm ci --omit=optional --ignore-scripts
npm audit --omit=optional
copy .env.example .env
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"   # copie para RITO_CHAVE_SEGREDOS
```

No `api\.env`:

```
DATABASE_URL=postgres://postgres@127.0.0.1:5433/postgres?sslmode=disable
DB_PAPEL=rito_app
PG_MAX_CONEXOES=1
RITO_CHAVE_SEGREDOS=<valor gerado acima>
```

Use três janelas de PowerShell:

```powershell
cd C:\rito-teste\rito\api;    npm run banco-local                     # 1: banco local em arquivo
cd C:\rito-teste\rito\api;    npm start                               # 2: API -> http://127.0.0.1:3000
cd C:\rito-teste\rito\painel; npm ci; npm audit; npm run dev          # 3: painel -> http://127.0.0.1:5173
```

Para conferir que nada ficou exposto na rede:

```powershell
Get-NetTCPConnection -State Listen -LocalPort 3000,5173,5433 | Select LocalAddress,LocalPort
# esperado: 127.0.0.1 nas três
```

Para rodar os testes (com o banco ligado): `cd C:\rito-teste\rito\api; npm test`

## 3. Verificação da cadeia de dependências

Rode na raiz do repositório:

```powershell
node -e "for(const f of ['api/package-lock.json','painel/package-lock.json']){const j=require('./'+f);const p=Object.entries(j.packages).filter(([k])=>k);console.log(f,p.length,'pacotes | installScripts:',p.filter(([k,v])=>v.hasInstallScript).map(([k])=>k).join(', '),'| fora do npmjs:',p.filter(([k,v])=>v.resolved&&!v.resolved.startsWith('https://registry.npmjs.org/')).length,'| sem integrity:',p.filter(([k,v])=>v.resolved&&!v.integrity).length)}"
```

Resultado no commit testado:

- API: 126 pacotes no lockfile (22 instalados no modo mínimo). Scripts de instalação só em `baileys` e `protobufjs`, ambos opcionais e não instalados.
- Painel: 160 pacotes. Scripts em `esbuild` (o npm 11 bloqueou por padrão e o painel funcionou mesmo assim) e `fsevents` (só macOS).
- Nenhum pacote fora do npmjs e nenhum sem `integrity`.

## 4. Testes automatizados

299 testes, 291 passaram, 7 falharam e 1 foi pulado. As falhas são todas de leitura de PDF (acervo, "perguntar aos autos", worker de PDF) e de peticionamento. Elas dependem de `pdfjs-dist` e `node-forge`, que são opcionais e foram omitidas. Para testá-las, instale com `npm ci --ignore-scripts`, sem `--omit=optional`.

## 5. Revisão direcionada do código

**Para onde o sistema manda dados** (hosts encontrados no código):

- CNJ: DataJud (só com chave) e DJEN.
- Tribunais: endpoints MNI `*.jus.br`.
- IA em nuvem, só se ligada: Anthropic, OpenAI e Google. O padrão é Ollama local.
- WhatsApp/Meta, só se ligado: Graph API, Z-API, UAZAPI, Evolution e WAHA. O padrão é o simulador, que não envia nada.
- GitHub: só no `npm run legislacao`.
- Não encontrei telemetria.

**Execução de comandos:** usa `execFile` (sem shell) no backup e `spawn` para o CLI do Claude Code (opção experimental). Não há `eval` nem `new Function` na API.

**Rito Coletor** (`api/coletor/rito-coletor.cmd`), controles conferidos no código:

- Só aceita endpoint `https` em host `.jus.br`.
- Não segue redirecionamento.
- Só executa `consultarProcesso` e valida o envelope SOAP. Recusa peticionar ou dar ciência, mesmo que o servidor peça.
- Lê XML sem DTD (proteção contra XXE).
- Guarda o pareamento cifrado com DPAPI.

Pontos de projeto que o usuário precisa conhecer:

- O coletor roda com `-ExecutionPolicy Bypass`. Confira o SHA-256 que o próprio Rito mostra (`Get-FileHash`) antes de abrir.
- Quem administra o servidor Rito escolhe quais processos são consultados com o seu certificado, e a consulta fica registrada no tribunal em seu nome.
- Prefira token A3 a A1 em arquivo.

## 6. Limites

- Revisão direcionada: dependências, rede, execução de comandos e coletor. Não cobriu as migrações, o isolamento RLS entre escritórios nem a autenticação.
- Não testei WhatsApp, IA, DataJud com chave, MNI real nem o coletor com certificado.
- Pontos de segurança que mereçam correção foram reportados em privado ao mantenedor, conforme o `SECURITY.md` do projeto.

## Licença

Texto sob [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt_BR).
