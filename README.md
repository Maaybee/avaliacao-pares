# avaliacao-pares

Protótipo de interface web para avaliação de pares — o fluxo em que cada
integrante avalia os colegas de equipe ao fim de um projeto.

## Estado

Protótipo de front-end, focado na navegação e no visual das telas. Não há
back-end: o login não valida credenciais e as notas não são persistidas.

## Telas

| Arquivo | Tela |
|---|---|
| `index.html` | Tela inicial, com o formulário de login |
| `telas/avaliaLucas.html` | Tela de avaliação de um colega |

A navegação entre elas está em `scripts/script.js`: o clique em `#btnLogin`
redireciona para a tela de avaliação.

## Stack

HTML, CSS e JavaScript puro, sem dependências nem build. A fonte
[Baloo](./assets/baloo) acompanha o repositório.

## Como rodar

```bash
git clone https://github.com/stemarq/avaliacao-pares.git
cd avaliacao-pares
python -m http.server 8000
# abra http://localhost:8000
```

Abrir o `index.html` direto pelo navegador também funciona.

## Estrutura

```
index.html         → tela inicial / login
telas/             → demais telas
css/style.css      → estilos
scripts/script.js  → navegação entre telas
assets/baloo/      → fonte usada na interface
```
