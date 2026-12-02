# Validação das ferramentas de build e lint

Base: `9a54e81`. Código verificado: `72731b5`; os commits seguintes alteram só este registro.
Ambiente: macOS/Apple Silicon, Node 22.23.5, pnpm 10.32.1 e Rust/Cargo 1.98.1. O projeto não tem `.nvmrc`; `.node-version` indica 22.23.2. A execução usou o patch 22.23.5 já instalado, dentro de `engines.node`.

## Escopo

- `@tauri-apps/api` 2.11.1 → 2.12.5 e `@tauri-apps/cli` 2.11.4 → 2.12.6, alinhados na minor 2.12 com `tauri` 2.11.5 → 2.12.7, `tauri-build` 2.6.3 → 2.7.6 e `tauri-plugin-dialog` 2.7.3 → 2.8.4 (`Cargo.toml` e `Cargo.lock`).
- `@biomejs/biome` 2.6.8 → 2.6.9 e atualização do `$schema` em `biome.json`.
- `@types/react` 19.3.0 → 19.3.2.

Fora do escopo: `@types/node` 26.6.10 (major direto), além de Tauri 2.13.0 e `@types/react` 19.3.3 (fora das versões-alvo do deps-watch / janela de quarentena). Em `Cargo.lock`, a subida de `tauri` 2.12.7 / `tauri-build` 2.7.6 / `tauri-plugin-dialog` 2.8.4 puxa atualizações transitivas de major exigidas por seus manifests (`alloc-no-stdlib` 2 → 3, `brotli` 8 → 9, `brotli-decompressor` 5 → 6, `cargo_toml` 0 → 1, `ctor` 0 → 1, `dirs` 6 → 7 e `json-patch` 3 → 4).

## Verificações automatizadas

Com Node 22.23.5 e Rust 1.98.1 no PATH, a partir da raiz:

| Comando | Resultado |
|---|---|
| `heavy pnpm check` (`lint`, `typecheck`, `test`) | Passou; `biome check .` (2.6.9) verificou 15 arquivos com 13 avisos `noDescendingSpecificity` em `src/styles.css` (nenhum erro; aumento em relação aos 2 avisos da 2.6.8 decorrente apenas da nova versão do Biome, sem alteração em `src/styles.css`), `tsc --noEmit` limpo e 8 testes passaram sem skips |
| `heavy pnpm build` | Passou; 23 módulos, assets estáticos em `dist/` |
| `heavy pnpm rust:check` | Passou; `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings` e 66 testes Rust sem falhas ou skips |
| `heavy pnpm desktop:build -- --locked` | Passou; conferiu alinhamento dos pacotes Tauri e gerou o executável release em `src-tauri/target/release/gitnotch` |

## Limites

Não houve execução da janela nativa em runtime (abertura da fita e seletor de pastas via `tauri-plugin-dialog`) nem validação em Windows ou Linux. O Wry 0.57.4 removeu a guarda de macOS 10.14 ao configurar `drawsBackground` em janelas transparentes, enquanto o schema padrão do Tauri CLI ainda usa 10.13 como mínimo quando `bundle.macOS.minimumSystemVersion` não está definido; o executável `arm64` exige macOS 11.0+ e o aplicativo usa `NSGlassEffectView` em macOS moderno com fallback sólido.
