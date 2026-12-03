## webBudget: controle financeiro simples, livre e de código aberto

O webBudget é um sistema livre e de código aberto para você organizar as suas finanças pessoais ou as de um pequeno negócio. Ele reúne as ferramentas essenciais do controle financeiro numa interface simples e direta, que dá a maior visibilidade possível sobre o seu dinheiro.

### Sobre o projeto

O projeto nasceu em 2008 como uma aplicação desktop em Java Swing. Depois evoluiu para uma aplicação web em JSF, e a versão 3 continua num repositório próprio, o [arthurgregorio/web-budget](https://github.com/arthurgregorio/web-budget).

A versão 4 é uma reconstrução completa, que atualiza a arquitetura e abre espaço para recursos novos. Na primeira fase, ela foi desenvolvida em dois repositórios, `back-end` e `front-end`, que hoje estão arquivados. O desenvolvimento agora acontece num único **monorepo**, o [web-budget/monorepo](https://github.com/web-budget/monorepo), com o server e o client lado a lado.

### Tecnologias

Das versões anteriores, que usavam JSF e PrimeFaces e nos serviram bem por muitos anos, ficou a simplicidade. A versão 4 foi reconstruída com uma pilha mais moderna:

- Kotlin e Spring Boot 4
- jOOQ e Liquibase
- Vue 3 e TypeScript
- PostgreSQL 18

### Versões

A versão 4 foi lançada no `v4.0.0`. Cada versão é uma [release do GitHub](https://github.com/web-budget/monorepo/releases), com as imagens Docker `ghcr.io/web-budget/server` e `ghcr.io/web-budget/client` (a `latest` aponta para a última versão lançada), e se instala com o compose do [web-budget/docker](https://github.com/web-budget/docker), seguindo o guia [Instalação com Docker](https://github.com/web-budget/monorepo/wiki/Instalacao-com-Docker). Versões futuras podem ter pré-lançamentos (`-rcN`), publicados como prerelease, para teste. Para rodar a `main` ainda não lançada, veja [Compilar a partir do código-fonte](https://github.com/web-budget/monorepo/wiki/Compilar-do-codigo-fonte).

Para experimentar sem instalar, use a [demonstração](https://demo.webbudget.com.br), com dados de exemplo que voltam ao estado inicial a cada 3 dias.

### Links

- [Site](https://webbudget.com.br/)
- [Demonstração](https://demo.webbudget.com.br)
- [Código da versão 4 (monorepo)](https://github.com/web-budget/monorepo)
- [Documentação (wiki)](https://github.com/web-budget/monorepo/wiki)
- [Instalação com Docker](https://github.com/web-budget/monorepo/wiki/Instalacao-com-Docker)
- [Como compilar a partir do código-fonte](https://github.com/web-budget/monorepo/wiki/Compilar-do-codigo-fonte)
- [Quadro de planejamento da versão 4](https://github.com/orgs/web-budget/projects/7)
- [Versão 3](https://github.com/arthurgregorio/web-budget)

### Quer contribuir?

Adoraríamos ouvir você! Se tem interesse em contribuir com o projeto, escreva para contato@consusoft.com.br e vamos conversar.

### Agradecimento especial

Um grande obrigado à JetBrains por apoiar este projeto com uma licença gratuita do IntelliJ IDEA Ultimate. As ferramentas de vocês tornam o nosso desenvolvimento mais rápido e mais agradável!
