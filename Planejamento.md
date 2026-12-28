# Planejamento

Contrato do projeto: decisões de escopo, stack, estrutura e convenções. Mudou a decisão, muda este arquivo.

## Domínio

Site-currículo de Samuel Zanatta, desenvolvedor back-end .NET vindo do suporte técnico N3, que cria ferramentas para problemas vividos no suporte.

**Público:** recrutadores e líderes técnicos.

## Stack

- HTML e CSS puros: sem framework, sem build, sem dependências.
- O site funciona sem JavaScript.
- Hospedagem: GitHub Pages, a partir da branch `main`, em <https://zanatta97.github.io/>.

## Arquitetura

Site estático, sem camadas. Estrutura **prevista, ainda não criada**:

```text
index.html            página em pt-BR
en/index.html         página em inglês
404.html              página de erro
assets/css/style.css  estilo único, compartilhado pelos dois idiomas
assets/img/           imagens
```

## Bilíngue

- Um endereço por idioma: `/` (pt-BR) e `/en/` (en).
- Link de troca de idioma nas duas páginas.
- `lang`, `hreflang` e `canonical` corretos em cada página.
- Todo texto alterado num idioma deve ser alterado no outro, na mesma tarefa.

## Seções

1. Topo
2. Projetos em destaque: Fullset e Controle Financeiro
3. Outros projetos
4. Trajetória em linha do tempo: trabalho e formação
5. Habilidades
6. Contato

Os projetos em destaque são contados como um chamado: **problema, diagnóstico, solução, resultado**.

## Visual e acessibilidade

- Fundo claro e uma única cor de destaque, azul-petróleo.
- Tema escuro via `prefers-color-scheme`.
- Responsivo.
- CSS de impressão que gera o currículo em PDF pelo navegador.
- Sem animação de abertura; respeitar `prefers-reduced-motion`.
- Contraste AA, foco visível e HTML semântico.

## Conteúdo

- Não inventar dado nem métrica.
- Dado ausente fica marcado como pendente, e o site não é publicado com pendência.
- Nunca publicar telefone, endereço ou data de nascimento.
- Contato por e-mail, LinkedIn e GitHub.
- Projeto privado só entra com autorização de quem é dono dele. Este arquivo é público: não citar nome nem detalhe de projeto privado aqui.

## Convenções

- Identificadores (classes, ids, arquivos) em inglês.
- Comentários em português.

## Fora do escopo

Domínio próprio, blog, formulário e analytics.
