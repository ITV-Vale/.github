# Guia de uso do GitHub do ITV (ITV-Vale)

A organização oficial do ITV no GitHub é a **ITV-Vale** (github.com/ITV-Vale). Projetos novos de código nascem nela, e os repositórios antigos migram aos poucos. Este guia mostra o que cada pesquisador e colaborador precisa fazer para usá-la.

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
| Repositório novo | Nome do sistema, equipe dona, classificação (Público, Interno ou Restrito), breve descrição |
| Acesso de colaborador externo | Nome, login, instituição, repositório(s), leitura ou escrita, data de término |

Cada área tem uma equipe com código fixo, por exemplo **ds-p01** (Genômica Ambiental) ou **ds-s01-01** (TI do DS). O código não muda quando a área muda de nome. Se não souber o código da sua equipe, pergunte no chamado.

O nome do repositório é o nome do sistema, em minúsculas e com hífen (por exemplo `organpipe` ou `indicadores-glpi`). Repositórios são privados por padrão; um repositório público depende de decisão da área registrada no chamado.

## Primeiros passos no repositório

Todo repositório novo nasce do **modelo da ITV-Vale** e já vem com os arquivos-padrão. Na primeira semana, ajuste estes pontos:

- [ ] **README.md:** troque os textos entre colchetes pelo objetivo do projeto, como instalar, como rodar e de onde vêm os dados.
- [ ] **.github/CODEOWNERS:** confira se aponta para a equipe da sua área (por exemplo `@ITV-Vale/ds-p01`).
- [ ] **.github/dependabot.yml:** descomente o bloco do gerenciador de pacotes que o projeto usa (pip, npm).
- [ ] **.env.example:** liste as variáveis de ambiente que o projeto precisa, sem valores.
- [ ] **CITATION.cff:** preencha em projetos de pesquisa; nos demais, apague o arquivo.

Para substituir o conteúdo inteiro de um arquivo pelo editor do site do GitHub, cole o texto em vez de digitar. Ao digitar, o editor fecha parênteses e aspas sozinho e o arquivo fica diferente do esperado.

## Trabalho do dia a dia

A branch `main` só recebe alterações por **pull request** (PR). Isso garante que alguém da equipe veja a mudança antes de ela virar a versão oficial.

1. Crie uma branch a partir da `main` com um nome curto, por exemplo `corrige-leitura-csv`.
2. Faça commits pequenos, com mensagens que digam o que mudou.
3. Abra um pull request para a `main` e preencha o modelo que aparece (o que muda, por que, como testar).
4. Peça a revisão de alguém da sua equipe.
5. Depois da aprovação, faça o merge e apague a branch.

Para relatar um erro ou sugerir uma melhoria, abra uma **issue** no repositório e escolha o formulário "Erro" ou "Melhoria". Falhas de segurança não vão em issue: siga a [política de segurança](https://github.com/ITV-Vale/.github/blob/main/SECURITY.md).

## Segredos e dados

Senhas, chaves de API, tokens e strings de conexão **nunca** vão para o código nem para arquivos versionados. Esse foi o problema mais grave encontrado nos diagnósticos das organizações antigas.

- Guarde valores sensíveis em variáveis de ambiente (arquivo `.env`, que o `.gitignore` do modelo já bloqueia) ou nos *secrets* do GitHub Actions.
- Não versione dados pessoais, dados de pesquisa com restrição de uso nem arquivos grandes de dados. Use o armazenamento do ITV e descreva no README onde eles ficam.
- Não versione binários de terceiros (`.exe`, `.dll`). Baixe-os no momento da instalação, a partir da fonte oficial.

Se um segredo for enviado por engano, avise a TI **na hora** pelo ticket@pq.itv.org. Apagar o arquivo não resolve, porque o valor continua no histórico do Git: o segredo precisa ser trocado.

## Externos, mudança de área e saída

- **Colaborador externo** (pesquisador de outra instituição, bolsista, parceiro): recebe acesso só aos repositórios pedidos, com leitura ou escrita, até o fim do vínculo ou no máximo 6 meses. Para continuar depois disso, o líder abre um chamado de renovação.
- **Mudança de área:** o líder da nova área abre o chamado. A TI tira você da equipe antiga e coloca na nova.
- **Saída do ITV:** a TI remove o acesso a partir do chamado de desligamento. Antes de sair, deixe o README e a documentação dos seus projetos em dia e combine com a equipe quem assume cada repositório.
- **Revisão semestral:** a TI envia ao líder de cada área a lista da equipe para confirmar quem continua.

Dúvidas: [Central de Solicitações](https://ticket.itv.org/) ou ticket@pq.itv.org.
