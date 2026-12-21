# Padrão de versionamento do ITV

Adaptado do padrão de versionamento do time de IAM (antiga CID), já usado na organização ITV-DS. Vale para todos os repositórios da ITV-Vale.

## Quando criar uma tag de versão

- A cada release para os usuários.
- Na `main`, antes de unir uma branch que altere o núcleo do sistema.
- Quando o software sair de desenvolvimento (categoria `z`).

## Semantic Versioning

Três números que crescem: MAJOR.MINOR.PATCH, por exemplo `2.8.34` ([semver.org](https://semver.org/)).

- **MAJOR:** mudança que quebra a compatibilidade.
- **MINOR:** funcionalidade nova que mantém a compatibilidade.
- **PATCH:** correção de erro que mantém a compatibilidade.

## Formato da tag

Categoria da entrega + categoria de teste + `.` + versão semântica.

| Categoria da entrega | | Categoria de teste | |
|---|---|---|---|
| `a` | POC | `a` | alpha: testes acompanhados pela equipe do projeto e pelo ponto focal da área interessada |
| `b` | protótipo | `b` | beta: aberto para o ITV |
| `c` | piloto | `g` | gamma: aberto para grupos externos de interesse |
| `d` | produto | `s` | estável: sem testes em andamento, só reporte de erros |
| `z` | descontinuado | `z` | descontinuado |

Exemplos: `ba.2.8.34` (protótipo em alpha), `ds.1.0.0` (produto estável).

## Versão para o usuário

Quando o usuário precisa de um número simples (1.0, 1.1, 2.0), mantenha na raiz do projeto o arquivo `USER_RELEASES.md` ligando cada versão a uma tag. Exemplo: `1.2 -> bb.1.5.78`.

## Branches

| Branch | Uso |
|---|---|
| `main` | Versões em produção, sempre com tag |
| `develop` | Branch de trabalho |
| `feature/...` | Funcionalidades, criadas a partir da `develop` |
| `hotfix/...` | Correções urgentes na `main` |
| `rc/...` | Opcional: release candidate criada da `develop` para homologação antes de ir para a `main` |

`main` e `develop` não recebem commit direto, só pull request.
