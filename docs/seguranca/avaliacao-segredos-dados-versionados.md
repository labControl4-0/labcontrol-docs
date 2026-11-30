# LabControl 4.0 - Avaliação de Segredos e Dados Versionados (SEC-01)

**Identificador da Entrega:** `[S4][SEC-01]`
**Repositório analisado:** `labControl4-0/labcontrol-api` (componente `api`)
**Repositório do artefato:** `labControl4-0/labcontrol-docs`
**Caminho do Artefato:** `docs/seguranca/avaliacao-segredos-dados-versionados.md`
**Disciplina / Área:** Cibersegurança
**Responsável:** Victor Geroto (@victorgeroto)
**Issue de Referência:** [#18](https://github.com/labControl4-0/labcontrol-docs/issues/18)

> **Nota metodológica:** conforme exigido pelo critério de aceite ("achados são classificados sem
> reproduzir valores"), nenhum valor de segredo real é transcrito neste documento. Toda classificação
> abaixo foi feita por metadados (nome de chave, comprimento do valor, tipo de dado, contagem de
> linhas/registros) ou por leitura do código-fonte que processa esses valores — nunca pela reprodução do
> conteúdo sensível em si.

---

## 1. Escopo e Método

Foram inventariados os arquivos sinalizados no issue (`.env`, `dump.sql`) e, por extensão do item
"dados versionados", os arquivos de configuração (`appsettings*.json`) do componente `labcontrol-api`,
checando (a) se estão rastreados pelo Git, (b) desde quando, e (c) que tipo de dado/segredo cada um
carrega — sem nunca imprimir o valor literal.

## 2. Achados

### 2.1 `.env` — rastreado no Git (committed)
- **Status:** arquivo `.env` está **versionado** no repositório `labcontrol-api` e presente no `HEAD`
  atual da branch `main`. Passou a ser rastreado no commit `af29877` ("feat: implemented chatbot",
  2026-06-18) e nunca foi removido do histórico depois disso.
- **Conteúdo:** 1 linha, 1 chave (`GEMINI_API_KEY`).
- **Classificação do valor (sem reproduzi-lo):** 14 caracteres. Uma chave real da API Google
  Gemini tem tipicamente ~39 caracteres (prefixo `AIzaSy...`); o valor encontrado é muito mais curto
  que esse padrão, o que é consistente com um valor de teste/placeholder — mas, como o arquivo já foi
  publicado no histórico do repositório, **não é seguro assumir isso sem confirmação dos mantenedores**.
- **Risco:** Médio/Alto (depende de o valor ser ou não uma chave real ativa) — CWE-798 (uso de
  credenciais embutidas / versionadas).
- **Observação sobre o README:** o próprio README do workspace instrui o uso de
  `echo "GEMINI_API_KEY=<sua-chave>" > .env`, i.e., a intenção original era que `.env` fosse **local e
  não versionado** — o `.gitignore` do repositório, porém, não possui nenhuma regra para `.env`.

### 2.2 `dump.sql` — rastreado no Git (committed), e é um dump binário, não SQL texto
- **Status:** versionado desde o commit `33995c8` ("chore: add dump.sql", 2026-06-08), presente no
  `HEAD` atual.
- **Formato real:** apesar da extensão `.sql`, o arquivo é um **dump binário do PostgreSQL em formato
  custom** (`pg_dump -Fc`, assinatura `PGDMP`), banco de origem `labcontroldb`, gerado a partir de um
  Postgres 15.17 com `pg_dump` 17.5. Isso por si só já reduz o risco de exposição acidental por
  visualização direta do arquivo (não abre como texto em um editor comum), mas não reduz o risco de
  exposição via restauração (`pg_restore`).
- **Conteúdo estrutural (schema, sem dados):** tabelas `Users`, `Plants`, `Sectors`, `Machines`,
  `MachineMetrics`, `MachineEvents` e `__EFMigrationsHistory`.
- **Volume de dados (contagem apenas, sem reproduzir valores):** `Users`=5, `Plants`=3, `Sectors`=1,
  `Machines`=1, `MachineMetrics`=0, `MachineEvents`=0 — volume pequeno, compatível com uma massa de dados
  de desenvolvimento/demonstração, **não** com uma base de produção.
- **Indícios sobre a natureza dos dados (consultas de contagem apenas, sem extrair valores):**
  - 2 dos 5 usuários têm e-mail em domínios obviamente fictícios (`example.com`/`test.com`-like).
  - 1 dos 5 usuários usa um domínio de provedor pessoal genérico (gmail/outlook/hotmail/yahoo) — **não é
    possível confirmar, sem abrir o valor, se é um endereço fictício ou real**; recomenda-se que o
    responsável pelo seed confirme e, se for um e-mail real de alguém, remova/substitua por um
    sintético antes de manter este dump como dado de demonstração.
  - Nenhum nome bate com os integrantes do grupo listados no relatório de pentest (SEC-07).
  - `PasswordHash` tem comprimento uniforme de 44 caracteres em todas as 5 linhas — ver achado 2.4 abaixo
    (hashes de senha fracos), que foi descoberto justamente ao investigar este dado.
- **Conclusão sobre "dump sintético é permitido":** o volume e os indícios acima sugerem fortemente que
  é dado de desenvolvimento/seed, não produção real — mas a 1 conta com domínio de e-mail pessoal
  genérico impede uma confirmação de 100%, então o achado é reportado como **não totalmente
  descartado**, não como "confirmado inofensivo".

### 2.3 `appsettings.json` — segredo real hardcoded e versionado (achado adicional, mesmo componente)
Embora o issue cite nominalmente apenas `.env`/`dump.sql`, a varredura de "segredos e dados versionados"
no componente `api` encontrou um achado mais grave no mesmo arquivo de configuração versionado:

- **`Jwt:Key`** (chave simétrica usada para **assinar e validar todos os tokens JWT** da aplicação, em
  `Program.cs`): valor de **32 caracteres**, alfanumérico, hardcoded em `appsettings.json` e versionado
  no Git desde a criação do arquivo. **O valor não é reproduzido neste relatório.**
  - **Risco: Alto.** Qualquer pessoa com acesso ao repositório (atual ou histórico) tem a chave completa
    necessária para **forjar tokens JWT válidos para qualquer usuário**, incluindo papéis privilegiados,
    sem precisar de nenhuma senha. CWE-798.
- **`ConnectionStrings:DefaultConnection`**: string de conexão PostgreSQL completa (76 caracteres),
  também hardcoded e versionada. Observação: este valor é **diferente** da credencial usada pelo
  `docker-compose.yml` (que usa `admin`/`admin` via variável de ambiente) — ou seja, o valor fixo no
  `appsettings.json` parece ser de um outro ambiente (ex.: homologação ou uma máquina de
  desenvolvimento pessoal), reforçando que pode não ser um valor "de brincadeira".
- **`appsettings.Development.json` → `Gemini:ApiKey`**: verificado e está **vazio** (0 caracteres) —
  não é um achado, apenas confirmando que não há duplicidade de segredo real neste arquivo específico.

### 2.4 Achado de código correlato: hashing de senha fraco (SHA-256 sem salt) no fluxo realmente usado
Ao investigar por que todos os `PasswordHash` do `dump.sql` têm exatamente 44 caracteres (tamanho de
SHA-256 bruto codificado em base64, e **não** o formato do BCrypt, que começa com `$2a$`/`$2b$`/`$2y$` e
tem comprimento variável maior), a leitura do código-fonte confirmou:

- `Controllers/AuthController.cs` (rotas **reais e ativas** `POST /api/Auth/register` e
  `POST /api/Auth/login` — as mesmas documentadas no README do projeto para o primeiro cadastro) possui
  seu próprio método `HashPassword` que usa `SHA256.Create()` sobre os bytes UTF-8 da senha, **sem
  nenhum salt**, e compara hashes com `!=` (comparação de string não constante no tempo).
- Existe também `Services/AuthService.cs`, que implementa `BCrypt.Net.BCrypt.HashPassword`/`.Verify`
  corretamente — porém **não é esse o código efetivamente exercitado pelas rotas ativas do
  `AuthController`**, conforme confirmado tanto pela leitura do roteamento quanto pelo comprimento
  uniforme dos hashes no dump de dados reais da aplicação.
- **Risco: Alto.** SHA-256 sem sal é rápido de atacar por força bruta/rainbow table e não oferece a
  resistência que BCrypt oferece. Isso não é "um segredo vazado", mas é um achado de dados/segredos
  versionados no sentido amplo (como as senhas dos usuários acabam protegidas na prática), por isso
  incluído aqui. CWE-759 / CWE-916.

### 2.5 Lacuna no `.gitignore`
O `.gitignore` do `labcontrol-api` não ignora `.env`, `*.sql` nem variantes de `appsettings.*.json` —
nada impede que os mesmos problemas se repitam em commits futuros.

---

## 3. Classificação Consolidada

| # | Achado | Local | Rastreado no Git? | Severidade |
| :---: | :--- | :--- | :---: | :---: |
| 1 | `GEMINI_API_KEY` versionado | `.env` | Sim, desde `af29877` | Médio/Alto |
| 2 | Dump de BD versionado (schema+dados pequenos) | `dump.sql` | Sim, desde `33995c8` | Médio |
| 3 | Chave de assinatura JWT hardcoded | `appsettings.json` → `Jwt:Key` | Sim | **Alto** |
| 4 | Connection string com credencial hardcoded | `appsettings.json` → `ConnectionStrings` | Sim | Alto |
| 5 | Hash de senha fraco (SHA-256 sem sal) no fluxo ativo | `Controllers/AuthController.cs` | — (código-fonte) | Alto |
| 6 | `.gitignore` não cobre `.env`/`*.sql` | `.gitignore` | — | Baixo (causa raiz) |

---

## 4. Remediação

> Conforme o critério de aceite, **a remoção dos arquivos do rastreamento do Git não é tratada como
> revogação**. Os passos abaixo foram aplicados nesta entrega (preparados em branch, aguardando
> aprovação para push/PR) e os que exigem ação fora do repositório estão marcados como pendentes.

- [x] Criado `.env.example` em `labcontrol-api`, documentando a chave necessária (`GEMINI_API_KEY`) com
  um placeholder, sem nenhum valor real.
- [x] Atualizado `.gitignore` do `labcontrol-api` para passar a ignorar `.env` e `*.sql`.
- [ ] **Pendente (ação da equipe, fora do escopo de um commit de documentação):** girar/rotacionar a
  chave `Jwt:Key` e mover seu valor para variável de ambiente/user-secrets, invalidando (por design) todas
  as sessões JWT emitidas com a chave antiga.
- [ ] **Pendente:** girar a credencial do `ConnectionStrings:DefaultConnection` e movê-la para variável de
  ambiente (como o `docker-compose.yml` já faz) em vez de hardcoded no `appsettings.json`.
- [ ] **Pendente:** confirmar junto à equipe se o `GEMINI_API_KEY` do histórico é um valor de teste
  (conforme indicam o comprimento) ou uma chave real esquecida; se real, revogar no Google AI Studio e
  gerar uma nova, fora do repositório.
- [ ] **Pendente:** unificar o fluxo de autenticação em um único serviço usando BCrypt
  (`AuthService`/`UsersController`) e **aposentar** o `HashPassword`/SHA-256 de `AuthController`,
  reemitindo hashes (ex.: forçar reset de senha) para as contas já existentes.
- [ ] **Pendente (opcional, de maior impacto):** reescrever o histórico do Git (`git filter-repo`/BFG)
  para remover `.env`/`dump.sql`/segredos do `appsettings.json` de commits antigos. Isso **não foi
  executado aqui** por ser uma operação destrutiva e compartilhada (exige force-push e re-clone de todos
  os 5 integrantes do grupo) — decisão explicitamente deixada para a equipe, e só tem efeito real se vier
  **depois** da rotação dos segredos acima (reescrever histórico sem rotacionar a chave não revoga nada).

## 5. Referências
1. CWE-798 — Use of Hard-coded Credentials.
2. CWE-759 / CWE-916 — Use of a One-Way Hash without a Salt / Insufficient Computational Effort.
3. OWASP Top 10:2021 — A02:2021 Cryptographic Failures.
4. GitHub Docs — Removing sensitive data from a repository.
