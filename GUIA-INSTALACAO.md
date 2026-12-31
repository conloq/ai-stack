# Guia de instalação das ferramentas de IA

Passo a passo para quem quiser usar as ferramentas recomendadas pela equipe. **É recomendação, não obrigação:** quem já trabalha bem com outro editor ou outra IA pode continuar. O que vale para todos é o [fluxo do time](https://github.com/conloq/.github/blob/main/FLUXO.md): issue, branch, PR e CI verde.

**Passos conferidos na documentação oficial em:** 31/12/2026. A equipe ainda não testou esta instalação de ponta a ponta; se um passo falhar, avise para corrigirmos o guia.

## O que cada pessoa instala

| Quem | Programa recomendado | Seções |
|---|---|---|
| Backend, frontend e design | **Orca**, com uma IA de terminal dentro dele | 1, 2, 3 e 4 |
| Artigo | **Oleafly**, com IA opcional | Git da 1, depois a 5 (e a 2, se quiser IA) |

O **Orca** é um ADE: um programa que abre o projeto, roda a IA e cria uma pasta separada para cada tarefa. Ele não é uma IA e não inclui uma: usa a conta que você já tem. O **Oleafly** faz esse papel para texto em LaTeX. Os dois são gratuitos e de código aberto.

O trabalho em equipe continua pelo GitHub: cada um no seu computador, na sua branch.

Os comandos abaixo são para Windows, no PowerShell. Para macOS e Linux, siga o link oficial de cada item.

## 1. Preparar o computador

Quem vai usar só o Oleafly precisa apenas do Git: rode a primeira linha abaixo, abra outra janela e vá para a seção 5. Para usar o Codex no Oleafly, instale também o Node.js (terceira linha).

```powershell
winget install --id Git.Git -e --source winget
winget install --id GitHub.cli --source winget
winget install --id OpenJS.NodeJS.LTS -e --source winget
```

Feche o PowerShell e abra outra janela. Depois, entre na sua conta do GitHub:

```powershell
gh auth login --web
gh auth status
```

O Orca usa esse login para ler issues e abrir PRs. Se a lista do board não aparecer nele, libere também o acesso aos Projects:

```powershell
gh auth refresh -s project
```

Páginas oficiais: [Git](https://git-scm.com/install/windows), [GitHub CLI](https://github.com/cli/cli#installation) e [Node.js](https://nodejs.org/en/download).

## 2. Escolher e instalar uma IA

Instale só uma, de acordo com a conta que você tem:

| Sua conta | IA | Limite |
|---|---|---|
| Claude paga (Pro ou superior) | Claude Code | a conta gratuita do Claude [não inclui o Claude Code](https://code.claude.com/docs/en/setup) |
| ChatGPT | Codex | a conta gratuita [tem uso limitado](https://learn.chatgpt.com/docs/pricing) |
| Nenhuma das duas | GitHub Copilot CLI, com o Copilot Student | grátis para estudante verificado, com cota de uso e [modelo escolhido automaticamente](https://docs.github.com/en/copilot/get-started/plans) |

Quem já usa OMP ou OpenCode pode continuar: o Orca [aceita os dois](https://www.orca.dev/docs/agents/supported).

### Claude Code

```powershell
irm https://claude.ai/install.ps1 | iex
```

Abra outra janela, rode `claude` e faça o login pelo navegador. [Página oficial](https://code.claude.com/docs/en/setup).

### Codex

```powershell
npm install -g @openai/codex
```

Rode `codex` e escolha "Sign in with ChatGPT". [Página oficial](https://github.com/openai/codex).

### GitHub Copilot CLI

1. Peça o benefício de estudante em [GitHub Education](https://github.com/settings/education/benefits), com um comprovante de matrícula. A aprovação pode demorar.
2. Depois de aprovado, ative o Copilot Student na mesma página. Se aparecer uma tela de pagamento, não pague: [espere alguns dias](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-students).
3. Instale e entre na conta:

```powershell
winget install GitHub.Copilot
copilot login
```

[Página oficial](https://docs.github.com/en/copilot/how-tos/set-up/install-copilot-cli).

### Commits e PRs sem assinatura automática

Regra do projeto: commit e PR não levam linha `Co-Authored-By` nem "Generated with". Algumas IAs acrescentam isso sozinhas. Para desligar:

- **Claude Code:** no arquivo `%USERPROFILE%\.claude\settings.json`, acrescente a chave abaixo. Se o arquivo já existir, mantenha o resto ([referência](https://code.claude.com/docs/en/settings-reference#attribution)).

  ```json
  {
    "attribution": {
      "commit": "",
      "pr": "",
      "sessionUrl": false
    }
  }
  ```

- **Copilot CLI:** dentro do `copilot`, rode `/settings includeCoAuthoredBy false` ([referência](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference)).
- **Codex:** não achamos essa opção na [referência atual](https://learn.chatgpt.com/docs/config-file/config-reference). Leia a mensagem do commit antes de enviar.

## 3. Instalar e configurar o Orca

1. Baixe em [orca.dev/download](https://orca.dev/download) e rode o instalador ([instruções](https://www.orca.dev/docs/install)).
2. Abra **Settings → Agents** e clique em **Refresh**. A IA da seção 2 deve aparecer; escolha-a como padrão.
3. Em **Settings → Agents → Permissions**, escolha **Ask for approval**. O padrão do Orca [libera a IA para agir sem perguntar](https://www.orca.dev/docs/agents/supported), e a pasta separada de cada tarefa não protege o resto do computador.
4. Se não quiser enviar dados de uso, desligue **Share anonymous usage data** em **Settings → Privacy & security** ([o que é enviado](https://www.orca.dev/docs/telemetry)).

Se a lista mostrar "Claude" e "Claude Agent Teams", use **Claude**. O Agent Teams põe várias IAs para dividir a mesma tarefa, gasta mais da sua cota e não serve para chamar colegas.

### Abrir o projeto

Baixe o repositório em que você trabalha. Exemplo com o frontend:

```powershell
mkdir C:\Projetos
cd C:\Projetos
git clone https://github.com/conloq/frontend.git
```

No Orca, clique em **Add project** e selecione a pasta. As regras do projeto já estão no `AGENTS.md` do Back-End e do frontend, e a IA as lê sozinha. Não é preciso instalar skill nem MCP para começar.

Para rodar o sistema na sua máquina, siga o README do [Back-End](https://github.com/conloq/Back-End#readme) e do [frontend](https://github.com/conloq/frontend#readme).

## 4. Usar o Orca numa tarefa

1. Escolha uma issue `Ready` que tenha a linha `Validada em ...` no texto.
2. No Orca, crie a tarefa (worktree) a partir dessa issue e escolha a IA. O nome da branch segue `<tipo>/<N>-<descricao-curta>`.
3. A pasta da tarefa é nova: rode `npm install` nela e copie o seu `.env`, porque ele não vai para o GitHub. Exemplo no Back-End: `Copy-Item C:\Projetos\Back-End\.env .env`.
4. Peça: "Leia o AGENTS.md e implemente a issue #N". Leia o que a IA mudou antes de aceitar.
5. Faça o commit e o push pelo painel **Source Control** e crie o PR. Confira se a descrição segue o [modelo da organização](https://github.com/conloq/.github/blob/main/.github/pull_request_template.md): a documentação do Orca não diz se ele o carrega sozinho.

Rode um frontend e uma API por vez: eles usam sempre as portas 4000 e 8080.

### Para o design: apontar o problema na tela

1. Com o frontend rodando, abra `http://localhost:4000` no navegador de dentro do Orca.
2. Clique em **Annotate, grab or draw**, na barra do navegador.
3. Clique no elemento, escreva o que deve mudar e envie para a IA.

A IA recebe o elemento certo do código, e não só um print ([instruções](https://www.orca.dev/docs/browser/design-mode)). O design aprovado no Figma continua sendo a referência.

## 5. Oleafly, para o artigo

1. Baixe o instalador para Windows na [página oficial](https://oleafly.com/docs/install/) e siga as telas. Não precisa criar conta nem instalar LaTeX. Se o Windows mostrar um aviso de reputação, confirme antes que o arquivo veio do site oficial.
2. Em **Settings → Integrations → Git**, entre com a sua conta do GitHub.
3. Na importação de projeto, escolha **Git repository** e selecione `conloq/documentation`. O Oleafly cria uma cópia no seu computador.
4. Clique com o botão direito no arquivo principal e escolha **Set as main document**. Para os artefatos do PI, é `artefatos/artefatos.tex`.
5. Compile com **Ctrl+Enter** antes de editar, para confirmar que está tudo certo.

**Pendente para o artigo:** o repositório tem hoje só o [PDF do artigo](https://github.com/conloq/documentation/tree/main/artigo). Os arquivos `.tex`, `.bib` e as imagens precisam entrar na pasta `artigo/`, por PR, para o passo 4 valer também para ele. Até lá, dá para importar o `.zip` do projeto LaTeX para escrever e compilar, mas essa cópia não fica ligada ao repositório: **Commit & Push** não envia nada para `conloq/documentation`. Para enviar, copie os arquivos alterados para o projeto importado pelo Git.

### Enviar uma alteração

1. Em **Source Control**, clique no nome da branch e crie uma nova, como `docs/<N>-<descricao-curta>`. A `main` não recebe commit direto.
2. Selecione os arquivos alterados, escreva a mensagem e use **Commit & Push**. Não inclua a pasta `.oleafly/build/`, que é gerada a cada compilação.
3. Abra o PR pelo site do GitHub.

### IA no Oleafly (opcional)

1. Instale uma IA da seção 2.
2. Em **Settings → AI Assistant → CLI agents**, clique em **Check installed agents** e depois em **Test** ([instruções](https://oleafly.com/docs/cli-agents/)).
3. Confira toda referência na fonte original. A IA não inventa referência nem gera resultado experimental.

A edição ao vivo por várias pessoas existe, mas [precisa de um servidor da própria equipe](https://oleafly.com/docs/collaboration/). Por enquanto, usamos branch e PR.

Desde a versão 0.6.0, o Oleafly [conta instalações e uso de recursos experimentais](https://github.com/Oleafly/Oleafly/releases/tag/v0.6.0). Segundo o projeto, o texto não é enviado.

## 6. Alternativa: Delta

Se fizer falta conversar várias pessoas com a mesma IA, ao vivo, teste o [Delta](https://delta.dev/docs/installation). Ele está em beta.

| | Orca | Delta |
|---|---|---|
| Várias pessoas na mesma conversa | não contamos com isso hoje | [sim, por convite](https://delta.dev/docs/collaboration/collaborate-thread) |
| Apontar um elemento da tela | sim | não encontramos; dá para colar print |
| IAs externas | Claude, Codex, Copilot, OMP, OpenCode e outras | [Claude e Codex](https://delta.dev/docs/agents/claude-agent) |
| Conta extra | não | conta Zed, com [plano gratuito](https://delta.dev/pricing) |

Cada um paga o uso de IA das mensagens que enviar.

## 7. Segurança

- Nunca cole senha, token ou o conteúdo do `.env` na conversa com a IA.
- Cada pessoa usa a própria conta. Não compartilhe login nem chave.
- Leia o código e o texto gerados antes do commit. Quem envia responde pelo resultado.

## 8. Problemas comuns

| Problema | O que fazer |
|---|---|
| O Orca não encontra a IA | rode a IA uma vez no PowerShell, faça login e clique em **Refresh** em **Settings → Agents** |
| O Orca não mostra issues ou não cria PR | rode `gh auth status`; se falhar, `gh auth login`. Depois feche e abra o Orca |
| O Orca trava ao abrir no Windows | atualize para a versão mais recente: [um travamento relatado](https://github.com/stablyai/orca/issues/62518) foi dado como corrigido em dezembro de 2026 |
| `winget`, `gh` ou a IA "não é reconhecido" | abra uma janela nova do PowerShell |
| O Oleafly não encontra a IA | veja o motivo em **Files Oleafly skipped**, na mesma tela, e confira se o login foi feito |
| Falta o `.env` ou uma dependência na tarefa nova | a pasta da tarefa é nova: repita o passo 3 da seção 4 |
