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

Site estático, sem camadas. Estrutura:

```text
index.html            página em pt-BR
en/index.html         página em inglês
404.html              página de erro
assets/css/style.css  estilo único, compartilhado pelos dois idiomas
assets/fonts/         fonte National Park (woff2) e a licença OFL
assets/img/           favicon e imagens de compartilhamento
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

Conceito: **prancha técnica**. O software é apresentado como desenho de projeto, com moldura, cotas, carimbo e vistas.

- Paleta única, sem tema claro e escuro: fundo `#0c3d4b`, malha `#165161` (16px) e `#1f6476` (80px), traço `#a9dbe5`, texto `#f1fafb` e `#d5edf2`.
- Amarelo `#f2c14e` só para cotas, ligações e estados interativos.
- Fundo sólido atrás de texto, para a malha não atrapalhar a leitura. Cantos retos.
- Fonte National Park (licença OFL), servida de `assets/fonts/`.
- Desenhos em SVG dentro do HTML. Um diagrama próprio por projeto em destaque, com `title` e `desc` no idioma da página.
- Não inventar número de prancha, escala, revisão ou medida nos desenhos.
- Movimento só em CSS, ligado à rolagem, ao hover e ao foco. O estado padrão é sempre completo e visível. Sem animação de abertura; tudo desligado em `prefers-reduced-motion`.
- Responsivo a partir de 320px, com texto de diagrama nunca abaixo de 12px.
- Impressão em papel branco, sem malha nem desenhos, em até 2 páginas A4.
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
