# Guia de uso do GitHub do ITV (ITV-Vale)

A organização oficial do ITV no GitHub é a **ITV-Vale** (github.com/ITV-Vale). Usar o GitHub institucional é premissa do ITV: código de projetos do instituto não fica em contas pessoais nem em organizações paralelas. Projetos novos nascem na ITV-Vale; os repositórios antigos migram caso a caso, com apoio da TI. Este guia mostra o que cada pesquisador e colaborador precisa fazer para usá-la.

## Antes de começar

Você usa a sua própria conta do GitHub, com três ajustes que a TI confere antes de liberar o acesso.

1. **Conta:** se ainda não tiver, crie em github.com. Use um nome de exibição que permita saber quem você é (nome e sobrenome).
2. **E-mail institucional:** em *Settings > Emails*, adicione o seu e-mail **@pq.itv.org** e confirme pelo link que o GitHub envia. Pode manter o e-mail pessoal como principal.
3. **Autenticação em dois fatores (2FA):** em *Settings > Password and authentication*, ative o 2FA, de preferência com o app GitHub Mobile ou um app autenticador. Sem 2FA, a organização não deixa você entrar.
4. **Guarde os códigos de recuperação** do 2FA num lugar seguro. Se perder o celular, são eles que devolvem o acesso.

No computador, configure o Git com o seu nome e o e-mail @pq.itv.org, para que os commits fiquem no seu nome:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu.email@pq.itv.org"
```

Faça isso também no HPC e em qualquer máquina compartilhada. Sem essa configuração, o Git usa o nome da máquina e expõe nomes internos da rede do ITV.

## Como pedir acesso ou um repositório

Todo pedido passa pela [Central de Solicitações](https://ticket.itv.org/) (ou ticket@pq.itv.org), aberto ou aprovado pelo **líder da sua área**. A TI só executa pedidos aprovados.

| Pedido | Informe no chamado |
|---|---|
| Entrar na organização | Nome, login do GitHub, equipe da área, papel (membro ou maintainer) |
| Repositório novo | Nome do sistema, equipe dona, classificação (Público, Interno ou Restrito), visibilidade (pública ou privada) com justificativa, pessoas do projeto conforme o plano de projeto, breve descrição |
| Acesso de colaborador externo | Nome, login, instituição, repositório(s), leitura ou escrita, data de término |

Cada área tem uma equipe com código fixo, por exemplo **ds-p01** (Genômica Ambiental) ou **ds-s01-01** (TI do DS). O código não muda quando a área muda de nome. Quando uma área é reorganizada e ganha equipe nova, a equipe antiga é mantida. A quantidade de equipes por área é limitada: uma equipe de projeto só é criada quando o plano de projeto reúne pessoas de mais de uma área, e é encerrada no fim do projeto. Se não souber o código da sua equipe, pergunte no chamado.

O nome do repositório é o nome do sistema, em minúsculas e com hífen (por exemplo `organpipe` ou `indicadores-glpi`). A visibilidade é decidida na abertura do chamado: privado é o padrão; público quando o projeto for de ciência aberta ou tiver outro motivo registrado. A justificativa fica no chamado.

## Primeiros passos no repositório

Todo repositório novo nasce do **modelo da ITV-Vale** e já vem com os arquivos-padrão. Na primeira semana, ajuste estes pontos:

- [ ] **README.md:** preencha todas as seções do modelo, incluindo o **código da equipe** na tabela de informações. O formato do README é fixo e faz parte da verificação de conformidade da TI.
- [ ] **.github/CODEOWNERS:** confira se aponta para a equipe da sua área (por exemplo `@ITV-Vale/ds-p01`).
- [ ] **.github/dependabot.yml:** descomente o bloco do gerenciador de pacotes que o projeto usa (pip, npm).
- [ ] **.env.example:** liste as variáveis de ambiente que o projeto precisa, sem valores.
- [ ] **CITATION.cff:** preencha em projetos de pesquisa; nos demais, apague o arquivo.

Para substituir o conteúdo inteiro de um arquivo pelo editor do site do GitHub, cole o texto em vez de digitar. Ao digitar, o editor fecha parênteses e aspas sozinho e o arquivo fica diferente do esperado.

## Trabalho do dia a dia

Todos os repositórios seguem o mesmo fluxo de branches, baseado no padrão de versionamento do ITV ([VERSIONAMENTO.md](https://github.com/ITV-Vale/.github/blob/main/VERSIONAMENTO.md)):

| Branch | Para que serve |
|---|---|
| `main` | Versão em produção, marcada com tags de versão |
| `develop` | Branch de trabalho, base para as demais |
| `feature/nome-curto` | Desenvolvimento de uma funcionalidade, criada a partir da `develop` |
| `hotfix/nome-curto` | Correção urgente na `main` |

`main` e `develop` são fixas: não recebem commit direto, só pull request (PR). No plano gratuito do GitHub essa regra não é bloqueada pela plataforma em repositórios privados; ela é verificada pela auditoria da TI.

1. Crie uma branch a partir da `develop`, por exemplo `feature/corrige-leitura-csv`.
2. Faça commits pequenos, sempre que terminar uma função, com mensagens que digam o que mudou.
3. Abra um pull request para a `develop` e preencha o modelo (o que muda, por que, como testar).
4. Peça a revisão de alguém da sua equipe. Bolsistas pedem a revisão ao responsável técnico do projeto.
5. Depois da aprovação, faça o merge e apague a branch.

Para publicar uma versão, abra um pull request da `develop` para a `main` e, depois do merge, crie a tag no padrão do VERSIONAMENTO.md (por exemplo `ba.1.0.0`).

Para relatar um erro ou sugerir uma melhoria, abra uma **issue** no repositório e escolha o formulário "Erro" ou "Melhoria". Falhas de segurança não vão em issue: siga a [política de segurança](https://github.com/ITV-Vale/.github/blob/main/SECURITY.md).

## Segredos e dados

Segredo é tudo que dá acesso a um sistema: senha, chave de API, token, string de conexão. Ele **nunca** fica no código nem em arquivos do repositório. Quando o sistema precisa do segredo, o valor fica fora do código, em um destes lugares:

- **Na máquina onde o sistema roda:** em variáveis de ambiente, normalmente num arquivo `.env`, que o `.gitignore` do modelo já bloqueia. No repositório fica só o `.env.example`, com os nomes das variáveis e sem valores.
- **No GitHub Actions, quando uma automação do repositório precisa dele:** nos *secrets* do repositório (*Settings > Secrets and variables > Actions*). O GitHub guarda esses valores criptografados e não os mostra a ninguém depois de salvos.

Sobre dados:

- Dados de pesquisa ficam no datalake ou no armazenamento oficial do ITV. No Git ficam o código e, no máximo, pequenos arquivos de exemplo. O GitHub recusa arquivos acima de 100 MB.
- Não versione dados pessoais nem dados com restrição de uso. Descreva no README onde os dados ficam.
- Não versione binários de terceiros (`.exe`, `.dll`). Baixe-os no momento da instalação, a partir da fonte oficial.

Se um segredo ou dado sensível for enviado por engano, avise a TI **na hora** pelo ticket@pq.itv.org. Apagar o arquivo não resolve, porque ele continua no histórico do Git: o segredo precisa ser trocado e, quando necessário, a TI limpa o histórico do repositório. Não tente reescrever o histórico sozinho.

## Externos, mudança de área e saída

- **Colaborador externo** (pesquisador de outra instituição, bolsista, parceiro): recebe acesso só aos repositórios pedidos, com leitura ou escrita, até o fim do vínculo ou no máximo 6 meses. Para continuar depois disso, o líder abre um chamado de renovação.
- **Mudança de área:** o líder da nova área abre o chamado. A TI tira você da equipe antiga e coloca na nova.
- **Saída do ITV:** a TI remove o acesso a partir do chamado de desligamento. Antes de sair, deixe o README e a documentação dos seus projetos em dia e combine com a equipe quem assume cada repositório.
- **Revisão anual:** uma vez por ano, quando os projetos mudam, a TI envia ao líder de cada área a lista da equipe para confirmar quem continua. Colaboradores externos seguem o prazo máximo de 6 meses.

Dúvidas: [Central de Solicitações](https://ticket.itv.org/) ou ticket@pq.itv.org.
