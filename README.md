# vscode-claude-publish

Página inicial simples em HTML, usada como base do fluxo de trabalho **VS Code + Claude + Antigravity + GitHub**: editar o projeto com ajuda de IA, versionar no GitHub e publicar.

## O que tem aqui

- `index.html`: página única, sem dependências, com layout responsivo em CSS puro (cartão centralizado, título, texto e botão).

## Como usar

Abra o `index.html` direto no navegador, ou sirva a pasta localmente:

```bash
python3 -m http.server 8000
# depois acesse http://localhost:8000
```

Para publicar, ative o **GitHub Pages** em *Settings → Pages* apontando para a branch `main`.

## Personalização

- Título e texto: edite o conteúdo da tag `<section class="card">`.
- Cores e tamanhos: ajuste as regras no bloco `<style>` do `index.html`.
- Botão: troque o `href="#"` do link `.btn` pelo destino desejado.

## Autor

[Ricardo Lanes](https://github.com/ricardolanes) · [lanes.rio](https://lanes.rio)
