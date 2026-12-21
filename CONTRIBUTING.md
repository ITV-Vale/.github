# Como contribuir

Estas regras valem para todos os repositórios da organização ITV-Vale. Um repositório pode ter regras adicionais no próprio README.

## Antes de começar

- Todo membro da organização usa autenticação em dois fatores (2FA).
- O acesso a um repositório vem da equipe da área. Para pedir acesso, abra um chamado na [Central de Solicitações](https://ticket.itv.org/).
- Repositórios novos são criados pela TI, a partir do repositório modelo. Peça pela Central de Solicitações informando a área dona e a classificação da informação (Público, Interno ou Restrito).

## Fluxo de trabalho

Todos os repositórios seguem o padrão de branches e tags do [VERSIONAMENTO.md](https://github.com/ITV-Vale/.github/blob/main/VERSIONAMENTO.md).

1. Crie uma branch a partir da `develop` com um nome curto que explique a mudança, por exemplo `feature/adiciona-relatorio-mensal` ou `hotfix/corrige-leitura-csv` (hotfix sai da `main`).
2. Faça commits pequenos, com mensagens que digam o que mudou e por quê.
3. Abra um pull request para a `develop` (ou para a `main`, no caso de hotfix) e preencha o modelo.
4. Peça a revisão de alguém da equipe dona do repositório.
5. Depois da aprovação, faça o merge e apague a branch.

`main` e `develop` só recebem alterações por pull request. Não faça push direto nelas.

## Segredos e dados sensíveis

- Nunca coloque senhas, chaves de API, tokens ou strings de conexão no código nem em arquivos do repositório. O valor fica fora do código: em variáveis de ambiente na máquina onde o sistema roda ou, se uma automação do GitHub Actions precisar dele, nos *secrets* do repositório, que o GitHub guarda criptografados. No repositório fica só um arquivo de exemplo sem valores (`.env.example`).
- Não versione dados pessoais nem dados de pesquisa com restrição de uso.
- Se um segredo for enviado por engano, avise a TI na hora pelo ticket@pq.itv.org. Apagar o arquivo não basta: o segredo precisa ser revogado.

## Identidade nos commits

Use seu nome e seu e-mail institucional (ou o e-mail *noreply* do GitHub) na configuração do Git. Não use a configuração padrão de máquinas do HPC ou de estações de trabalho, porque ela expõe nomes internos da rede.

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu.email@pq.itv.org"
```

## Dúvidas

Abra um chamado na [Central de Solicitações](https://ticket.itv.org/) ou escreva para ticket@pq.itv.org.
