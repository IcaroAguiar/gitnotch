# Validação das ferramentas de build e lint

Base: `9a54e81`. Código verificado no incremento inicial: `dd7e790`; atualizações complementares de dependências JS em 2026-12-16 e 2026-12-23 sem alterações em `src-tauri/`.
Ambiente de 2026-12-23: macOS/Apple Silicon, Node 24.24.0 (`/opt/homebrew/opt/node@24/bin/node`), pnpm 10.32.1 (toolchain Rust/Cargo indisponível nesta máquina; última execução de `rust:check` e `desktop:build` registrada sobre `dd7e790` com Rust/Cargo 1.98.1). `.node-version` indica 22.23.2 e `package.json` declara `engines.node >=22.12.0 <23` (Node 22 não está instalado localmente; a CI executa sob `.node-version`, e o ambiente local emitiu aviso de engine sob Node 24).

## Escopo

- `@tauri-apps/api` 2.11.1 → 2.13.0 e `@tauri-apps/cli` 2.11.4 → 2.13.1, alinhados na minor 2.13 com `tauri` 2.11.5 → 2.13.0, `tauri-build` 2.6.3 → 2.8.0 e `tauri-plugin-dialog` 2.7.3 → 2.9.0 (`Cargo.toml` e `Cargo.lock`; `tauri-plugin-dialog` precisou subir para `2.9.0` porque `2.8.4` exige `rfd ^0.17` / `gtk-sys ^0.18`, conflitando em `links = "gtk-3"` com `gtk-sys ^0.19` de `tauri` 2.13.0).
- `vite` 8.3.8 → 8.4.4 (`8.4.5` bloqueado por `minimumReleaseAge` no pnpm) e `@vitejs/plugin-react` 6.3.0 → 6.3.1 (`6.4.0` bloqueado por `minimumReleaseAge`).
- `@biomejs/biome` 2.6.8 → 2.6.11 (`2.6.12` bloqueado por `minimumReleaseAge`) e atualização do `$schema` em `biome.json`.
- `@types/react` 19.3.0 → 19.3.4.

Fora do escopo: `@types/node` 26.6.12 (major direto); `vite` 8.4.5, `@biomejs/biome` 2.6.12 e `@vitejs/plugin-react` 6.4.0 (bloqueados por `minimumReleaseAge` no pnpm); `tauri` 2.13.1 e `tauri-build` 2.8.1 (mantidos em 2.13.0 / 2.8.0 por ausência de `cargo`/`rustc` nesta máquina para atualizar `Cargo.lock` e rodar `rust:check`/`desktop:build`). Em `Cargo.lock`, a subida de `tauri` 2.13.0 / `tauri-build` 2.8.0 / `tauri-plugin-dialog` 2.9.0 puxa atualizações transitivas de major exigidas por seus manifests (`alloc-no-stdlib` 2 → 3, `brotli` 8 → 9, `brotli-decompressor` 5 → 6, `cargo_toml` 0 → 1, `ctor` 0 → 1, `dirs` 6 → 7, `javascriptcore-rs` 1 → 2, `javascriptcore-rs-sys` 1 → 2, `json-patch` 3 → 5, `system-deps` 6 → 7/9, `webkit2gtk` 2 → 3 e `webkit2gtk-sys` 2 → 3).

## Verificações automatizadas

Com Node 24.24.0 e pnpm 10.32.1 no PATH, a partir da raiz (2026-12-23):

| Comando | Resultado |
|---|---|
| `heavy pnpm install --frozen-lockfile` | Passou; lockfile consistente |
| `heavy pnpm lint` | Passou; `biome check .` (2.6.11) verificou 15 arquivos com 13 avisos `noDescendingSpecificity` em `src/styles.css` (nenhum erro) |
| `heavy pnpm typecheck` | Passou; `tsc --noEmit` limpo |
| `heavy pnpm test` | Passou; 8 testes passaram sem skips |
| `heavy pnpm build` | Passou; `vite v8.4.4`, 23 módulos, assets estáticos em `dist/` |
| `heavy pnpm audit --prod` | Passou; sem vulnerabilidades conhecidas |
| `heavy pnpm rust:check` | Não executado nesta rodada: `cargo`/`rustc` ausentes no ambiente atual (última execução passou em `dd7e790` com Rust 1.98.1; nenhum arquivo em `src-tauri/` foi alterado depois) |
| `heavy pnpm desktop:build -- --locked` | Não executado nesta rodada: `cargo`/`rustc` ausentes no ambiente atual (última execução passou em `dd7e790` gerando `src-tauri/target/release/gitnotch`) |

## Limites

Não houve execução da janela nativa em runtime (abrir o `.app` no macOS com pasta sintética, expandir a fita e testar seleção e cancelamento no seletor de pastas via `tauri-plugin-dialog`), reexecução local de `rust:check`/`desktop:build` após as atualizações de dependências JS (sem toolchain Rust nesta máquina), execução local sob Node 22.23.2 nem validação em Windows ou Linux (incluindo `webkit2gtk` 3.1.0 / `gtk` 0.19.0 no ambiente Linux da CI).
