# Validação das ferramentas de build e lint

Base: `9a54e81`. Código verificado: `dd7e790`; os commits seguintes alteram só este registro.
Ambiente: macOS/Apple Silicon, Node 24.22.3 (`/opt/homebrew/opt/node@24/bin/node`), pnpm 10.32.1 e Rust/Cargo 1.98.1. `.node-version` indica 22.23.2 e `package.json` declara `engines.node >=22.12.0 <23` (Node 22 não está instalado localmente; a CI executa sob `.node-version`, e o ambiente local emitiu aviso de engine sob Node 24).

## Escopo

- `@tauri-apps/api` 2.11.1 → 2.13.0 e `@tauri-apps/cli` 2.11.4 → 2.13.0, alinhados na minor 2.13 com `tauri` 2.11.5 → 2.13.0, `tauri-build` 2.6.3 → 2.8.0 e `tauri-plugin-dialog` 2.7.3 → 2.9.0 (`Cargo.toml` e `Cargo.lock`; `tauri-plugin-dialog` precisou subir para `2.9.0` porque `2.8.4` exige `rfd ^0.17` / `gtk-sys ^0.18`, conflitando em `links = "gtk-3"` com `gtk-sys ^0.19` de `tauri` 2.13.0).
- `vite` 8.3.8 → 8.4.1 e `@vitejs/plugin-react` 6.3.0 → 6.3.1.
- `@biomejs/biome` 2.6.8 → 2.6.9 e atualização do `$schema` em `biome.json`.
- `@types/react` 19.3.0 → 19.3.3.

Fora do escopo: `@types/node` 26.6.11 (major direto), além de `vite` 8.4.2 e `@biomejs/biome` 2.6.10 (fora dos alvos desta proposta). Em `Cargo.lock`, a subida de `tauri` 2.13.0 / `tauri-build` 2.8.0 / `tauri-plugin-dialog` 2.9.0 puxa atualizações transitivas de major exigidas por seus manifests (`alloc-no-stdlib` 2 → 3, `brotli` 8 → 9, `brotli-decompressor` 5 → 6, `cargo_toml` 0 → 1, `ctor` 0 → 1, `dirs` 6 → 7, `javascriptcore-rs` 1 → 2, `javascriptcore-rs-sys` 1 → 2, `json-patch` 3 → 5, `system-deps` 6 → 7/9, `webkit2gtk` 2 → 3 e `webkit2gtk-sys` 2 → 3).

## Verificações automatizadas

Com Node 24.22.3, pnpm 10.32.1 e Rust 1.98.1 no PATH, a partir da raiz:

| Comando | Resultado |
|---|---|
| `heavy pnpm install --frozen-lockfile` | Passou; lockfile consistente e sem alterações pendentes |
| `heavy pnpm check` (`lint`, `typecheck`, `test`) | Passou; `biome check .` (2.6.9) verificou 15 arquivos com 13 avisos `noDescendingSpecificity` em `src/styles.css` (nenhum erro; aumento em relação aos 2 avisos da 2.6.8 decorrente apenas da nova versão do Biome, sem alteração em `src/styles.css`), `tsc --noEmit` limpo e 8 testes passaram sem skips |
| `heavy pnpm build` | Passou; 23 módulos, assets estáticos em `dist/` |
| `heavy pnpm rust:check` | Passou; `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings` e 66 testes Rust sem falhas ou skips |
| `heavy pnpm desktop:build -- --locked` | Passou; conferiu alinhamento dos pacotes Tauri e gerou o executável release em `src-tauri/target/release/gitnotch` |

## Limites

Não houve execução da janela nativa em runtime (abrir o `.app` no macOS com pasta sintética, expandir a fita e testar seleção e cancelamento no seletor de pastas via `tauri-plugin-dialog`), execução local sob Node 22.23.2 nem validação em Windows ou Linux (incluindo `webkit2gtk` 3.1.0 / `gtk` 0.19.0 no ambiente Linux da CI).
