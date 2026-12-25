# Portal 1155DOSILICON

Código-fonte do site oficial: **<https://1155dosilicon.github.io/>**

Site estático em HTML puro, sem etapa de build, publicado pelo GitHub Pages a partir da branch `main`. Apresenta as ferramentas open source para agentes de IA e os utilitários nativos para Windows e Linux.

## Páginas

| Arquivo | Página |
| :--- | :--- |
| `index.html` | Início — catálogo de projetos |
| `anvil.html` | [Anvil](https://github.com/1155dosilicon/anvil-win) — toolchain offline de C, C++ e Rust para Windows |
| `siliconflower/` | [Siliconflower](https://github.com/1155dosilicon/siliconflower) — agente de IA no terminal |
| `llm-imprensa.html` | [LLMs vs. Imprensa](https://github.com/1155dosilicon/llm-imprensa-2026) — estudo de 2026 |
| `llms.txt` / `llms-full.txt` | Resumo do site para LLMs |

A página do [AeroTop](https://1155dosilicon.github.io/aerotop/) é publicada à parte, pelo Pages do [repositório aerotop](https://github.com/1155dosilicon/aerotop) (`docs/`).

## Testar localmente

Sem dependências: sirva a pasta e abra no navegador.

```sh
python3 -m http.server 8000
# http://localhost:8000
```

Qualquer push em `main` republica o site automaticamente.
