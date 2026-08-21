# Frontmatter

```
---
---
```


É usado para declarar variáveis para serem usadas no componente. Sempre que for pegar algum dado do Frontmatter pra colocar no HTML <strong>TEM</strong> que usar JSX Expression (`{}`).
Dentro de links usa-se template string com expression language para buscar a variavel do Frontmatter. 

Exemplo: ``<a href={`https://www.${platform}.com/`}>{plataform}</a>``.

# Props

```
---
const { platform, username } = Astro.props;
---
<a href={`https://www.${platform}.com/${username}`}>{username}</a>
```
