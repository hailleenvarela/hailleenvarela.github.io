# Portfólio · Hailleen Varela

Site pessoal feito com [Quarto](https://quarto.org) e publicado no GitHub Pages.

## Estrutura

```
_quarto.yml            configuração do site (menu, rodapé, tema)
styles.scss            cores e estilos (as mesmas do app de exoplanetas)
index.qmd              página inicial
projetos.qmd           lista de projetos (gerada a partir da pasta projetos/)
projetos/<nome>/       uma pasta por projeto: index.qmd + capa.png
curriculo.qmd          currículo
pesquisa.qmd           pesquisa acadêmica e divulgação
imagens/               foto, capa e favicon (veja imagens/LEIA-ME.md)
arquivos/              currículo em PDF para download
```

## Como trabalhar

```bash
quarto preview      # abre o site no navegador e atualiza a cada mudança
quarto render       # gera o site em _site/
quarto publish gh-pages   # publica no GitHub Pages
```

## Novo projeto

Copie a pasta `projetos/exoplanetas-gaia/`, troque o nome, edite o `index.qmd` (título,
descrição, data, categorias) e a `capa.png`. A página Projetos lista o novo projeto sozinha.
Para esconder um projeto ainda não pronto, use `draft: true`.
