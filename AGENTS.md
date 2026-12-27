# Castagna Smooth: regras de trabalho

## Escopo e segurança

- Preserve `main` como espelho do upstream `fursonek/smooth`; faça o trabalho Castagna em `castagna` e branches de tarefa derivados dela.
- Não faça push, publique releases, altere proteções do GitHub, instale programas nem configure credenciais sem autorização explícita do usuário.
- Nunca armazene tokens, senhas, chaves privadas ou URLs privadas com credenciais neste repositório.
- Integrações futuras com o homelab devem usar Tailscale e endpoints de menor privilégio. Não exponha serviços administrativos à internet.
- Nenhum release Castagna pode usar o atualizador interno do upstream. Builds Castagna precisam habilitar `smooth-shell/castagna`; esse recurso compila o atualizador como desativado.
- Toda mudança em fluxos de release deve manter build/teste separado de publicação. Publicação e instalação exigem ação humana e ambiente GitHub protegido.

## Organização

- Coloque lógica portátil e testável em `crates/castagna-core`.
- Coloque adaptadores de sistema em `crates/castagna-platform`; mantenha `unsafe` mínimo e encapsulado.
- Mantenha mudanças nos crates upstream pequenas e focadas em pontos de integração.
- Não adicione widgets ou chamadas de rede de integrações até haver uma tarefa aprovada para isso.
- Use dependências novas somente com justificativa documentada.

## Atualização do upstream

- `upstream` deve apontar para `https://github.com/fursonek/smooth.git`.
- Sincronize `main` por Pull Request. Não force push e não faça merge automático.
- Integre atualizações de `main` em `castagna` por PR, resolvendo conflitos de forma explícita.
- Antes de aceitar uma atualização, execute a CI Windows e revise mudanças incompatíveis, workflows e o atualizador interno.

## Verificações locais

Com Rust e componentes `rustfmt` e `clippy` já instalados, execute:

```powershell
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
cargo build --release --locked -p smooth-shell --features castagna
```

Use `--try` para validar mudanças visuais ou de shell. Não use `--install` durante desenvolvimento.

## GitHub

- CI de PR deve ter apenas permissão de leitura.
- PRs devem exigir aprovação humana por proteção de branch configurada no GitHub.
- O job de publicação deve usar o ambiente `castagna-release` com revisores obrigatórios configurados no GitHub.
- Proteções de branch e revisores de ambiente são configurações remotas: documente e confirme-as antes de habilitar releases.
- Não presuma que a existência de uma configuração YAML já aplicou essas proteções no GitHub.
