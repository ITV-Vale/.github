# Como contribuir

Estas regras valem para todos os repositórios da organização ITV-Vale. Um repositório pode ter regras adicionais no próprio README.

## Antes de começar

- Todo membro da organização usa autenticação em dois fatores (2FA).
- O acesso a um repositório vem da equipe da área. Para pedir acesso, abra um chamado na [Central de Solicitações](https://ticket.itv.org/).
- Repositórios novos são criados pela TI, a partir do repositório modelo. Peça pela Central de Solicitações informando a área dona e a classificação da informação (Público, Interno ou Restrito).

## Fluxo de trabalho

1. Crie uma branch a partir da `main` com um nome curto que explique a mudança, por exemplo `corrige-leitura-csv` ou `adiciona-relatorio-mensal`.
2. Faça commits pequenos, com mensagens que digam o que mudou e por quê.
3. Abra um pull request para a `main` e preencha o modelo.
4. Peça a revisão de alguém da equipe dona do repositório.
5. Depois da aprovação, faça o merge e apague a branch.

A `main` só recebe alterações por pull request. Não faça push direto nela.

## Segredos e dados sensíveis

- Nunca coloque senhas, chaves de API, tokens ou strings de conexão no código, nem em arquivos de configuração versionados. Use variáveis de ambiente ou os *secrets* do GitHub Actions, e deixe no repositório só um arquivo de exemplo sem valores (por exemplo, `.env.example`).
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
