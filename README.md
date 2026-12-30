**Português** · [English](README.en.md)

# Workshop de Web Design Responsivo

Página inicial de um portal de notícias fictício, usada para praticar design responsivo: o menu e o tamanho do texto mudam conforme a largura da tela.

O projeto base é de **Sérgio Lopes** (Caelum). As adaptações para telas diferentes são a minha parte do exercício e estão em `css/exercicios.css` e `js/menu.js`.

## O que foi implementado

| Largura | Comportamento |
| --- | --- |
| Até 600 px | Menu lateral que desliza ao tocar em **Abre Menu** |
| Acima de 600 px | Menu na barra superior |
| A partir de 600 px | Texto maior (18 px de base) |
| A partir de 1000 px | Texto ainda maior (20 px de base) |

Com o menu lateral aberto, o restante da página fica escurecido.

O CSS também prevê uma, duas ou três colunas conforme a largura, mas uma regra `.secao` no fim de `css/exercicios.css` anula esse ajuste, e hoje a página mostra sempre três colunas.

## Tecnologias

HTML5 · CSS3 (media queries, unidades relativas e transições) · JavaScript

## Como executar

Não há nada para instalar. Clone o repositório, abra o `index.html` no navegador e redimensione a janela:

```bash
git clone https://github.com/eubastosdev/workshop_web_design_responsivo.git
```

Os links das notícias são ilustrativos e não levam a páginas reais.

## Estrutura

```text
index.html             Página do portal
css/estilo.css         Estilos base do workshop
css/exercicios.css     Regras responsivas (exercícios)
js/menu.js             Abre e fecha o menu lateral
img/                   Fotos, logotipo e ícones
```

## O que pratiquei

- Breakpoints com `min-width` e `max-width`
- Larguras em porcentagem e tamanhos em `em`
- Menu lateral com `position: fixed` e `transition`
- Mudança de estado com uma classe no elemento `<html>`

## Próximos passos

- [ ] Remover a largura fixa da última regra `.secao`, para as colunas voltarem a se ajustar
- [ ] Adicionar a meta tag `viewport`; sem ela, celulares reais mostram a versão de computador reduzida
- [ ] Carregar `js/menu.js` uma única vez (a chamada no `<head>` gera um erro no console)
- [ ] Trocar os `float` por CSS Grid

## Créditos

Projeto base de **Sérgio Lopes**, da Caelum.

## Autor dos exercícios

**Luiz** · [GitHub](https://github.com/eubastosdev) · [LinkedIn](https://www.linkedin.com/in/luiz-pereira-3803a4335)
