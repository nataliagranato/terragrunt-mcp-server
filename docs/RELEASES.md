# Releases Automáticas

O projeto publica releases automaticamente pelo workflow `.github/workflows/release.yml`.
Não é necessário configurar Personal Access Token: tudo roda com o `GITHUB_TOKEN` do próprio Actions.

## Como funciona

1. Um push na `main` dispara o workflow (exceto mudanças só em `**.md`, `.github/**` e `docs/**`).
2. O workflow roda testes e build.
3. O [conventional-changelog-action](https://github.com/TriPSs/conventional-changelog-action) calcula a próxima versão a partir dos commits, atualiza `package.json` e `CHANGELOG.md`, cria o commit `chore(release): vX.Y.Z [skip ci]` e a tag `vX.Y.Z`.
4. O `gh release create` publica a release:
   - **título**: igual à tag, ex. `v1.0.30`
   - **descrição**: notas geradas pelo GitHub a partir dos PRs mergeados desde a release anterior
5. O tarball do `dist/` é anexado como asset da release.

Também é possível disparar manualmente em `Actions > Release > Run workflow`; a versão continua sendo calculada pelos commits, não é escolhida à mão.

## Tipos de commit e impacto na versão

| Tipo              | Descrição                        | Impacto na Versão |
| ----------------- | -------------------------------- | ----------------- |
| `feat`            | Nova funcionalidade              | `minor`           |
| `fix`             | Correção de bug                  | `patch`           |
| `docs`            | Mudanças na documentação         | `patch`           |
| `style`           | Formatação, espaços em branco    | `patch`           |
| `refactor`        | Refatoração sem nova feature/fix | `patch`           |
| `perf`            | Melhoria de performance          | `patch`           |
| `test`            | Adição/modificação de testes     | `patch`           |
| `build`           | Mudanças no build system         | `patch`           |
| `ci`              | Mudanças na CI                   | `patch`           |
| `chore`           | Outras mudanças                  | `patch`           |
| `BREAKING CHANGE` | Mudança incompatível             | `major`           |

O `CHANGELOG.md` do repositório lista apenas `feat` e `fix` (comportamento do preset
`conventionalcommits`). As notas da release no GitHub listam todos os PRs mergeados, inclusive
bumps de dependência (`build(deps)`).

## Exemplos de commits

```bash
# Feature (minor bump)
feat(mcp): add new tool for dependency analysis

# Bug fix (patch bump)
fix(parser): handle empty terragrunt.hcl files

# Breaking change (major bump)
feat!: redesign API interface
BREAKING CHANGE: API methods renamed for consistency
```

## Releases manuais por script

```bash
npm run release:patch    # 1.0.0 → 1.0.1
npm run release:minor    # 1.0.0 → 1.1.0
npm run release:major    # 1.0.0 → 2.0.0

./scripts/release.sh patch
```

## Troubleshooting

### Erro: "Resource not accessible by integration"

O workflow precisa de `permissions: contents: write` para criar tag e release. Confira o bloco
`permissions:` em `release.yml`.

### Release não foi criado

- O push mexeu só em `**.md`, `.github/**` ou `docs/**`? O workflow ignora esses caminhos.
- Veja os logs em `Actions > Release`.

### Release criada sem descrição

As notas são geradas a partir dos PRs mergeados. Commits enviados direto na `main`, sem PR,
não aparecem nelas.

## Recursos

- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)
- [GitHub Actions](https://docs.github.com/en/actions)
