# Licenças e contribuição
Versão 0.9 · Ayni Commons, em incubação · 2026-12-04

Um acordo de comunidade, escrito em palavras simples. Ele vai crescer com as pessoas que chegarem.
Esta é uma tradução. Se as versões divergirem, vale o [texto em inglês](../LICENSING-AND-CONTRIBUTING.md).

Este arquivo diz quais licenças os projetos membros usam e como você pode contribuir. Todas as pessoas são bem-vindas. As promessas por trás dele estão no [Contrato Social](SOCIAL-CONTRACT.md).

## 1. Licenças

1. **A versão básica gratuita.** Todo projeto membro oferece pelo menos uma versão básica do seu produto que uma pessoa pode usar de graça. O código-fonte dela é publicado sob uma das licenças abaixo. Um projeto sem uma versão assim não entra.
2. **Licenças aceitas.** A licença deixa qualquer pessoa ler, estudar, modificar e compartilhar o trabalho. São aceitos três tipos:
   - **Permissiva**, como MIT ou Apache-2.0. Preferimos essas para bibliotecas reutilizáveis, porque outros projetos conseguem aproveitá-las com mais facilidade.
   - **Copyleft**, como a GNU GPL, a LGPL ou a AGPL. As versões modificadas que forem compartilhadas continuam sob a mesma licença. A AGPL também considera compartilhamento oferecer o programa pela rede.
   - **Não comercial**, como a PolyForm Noncommercial para software, ou a Creative Commons BY-NC-SA para documentos. Qualquer pessoa pode usar, estudar, modificar e compartilhar o trabalho, mas não pode vendê-lo nem usá-lo comercialmente sem a concordância do dono.
3. **Diga qual tipo.** Uma licença permissiva ou copyleft é uma licença aberta, o que as pessoas costumam chamar de código aberto. Uma licença não comercial não é: a Definição de Código Aberto (Open Source Definition), publicada pela Open Source Initiative, não permite limites ao uso comercial. Por isso, um projeto com licença não comercial diz "Código-fonte publicado, não comercial" no seu cartão, e não chama o produto de "código aberto". O cartão indica um de três tipos de abertura. Veja [Projetos](PROJECTS.md), O cartão do projeto.
4. **Hardware, documentos e dados** seguem os mesmos três tipos. Exemplos: CERN-OHL-P (permissiva) ou CERN-OHL-S e CERN-OHL-W (copyleft) para hardware, e Creative Commons BY ou BY-SA para documentos.
5. Cada projeto diz no seu README qual licença cobre qual parte.
6. Um projeto pode acrescentar regras, mas nunca regras que tirem o que a licença dá.
7. O que foi publicado sob uma dessas licenças não é retirado. Veja [Contrato Social](SOCIAL-CONTRACT.md), O que é aberto continua aberto.
8. Uma licença que só deixa as pessoas lerem o código-fonte, sem modificar nem compartilhar, não é aceita.
9. A licença de cada projeto está no seu repositório. Veja o repositório de cada um para a licença do Reyin, do Giano e do GianOS.
10. Um arquivo de licença fica na raiz do repositório, para que quem visita o encontre em um clique.
11. Um arquivo novo em um repositório ou diz qual é a sua licença ou é coberto pelo arquivo de licença. Arquivos de outras pessoas mantêm o aviso de licença deles.

## 2. Como contribuir

### Sua primeira contribuição

**Você não precisa da permissão de ninguém para enviar uma mudança.**

1. Escolha um projeto. Abra o guia de contribuição dele, `CONTRIBUTING.md`.
2. Procure uma issue com o rótulo `good first issue`, ou pergunte em uma issue o que ajudaria.
3. Faça um fork do repositório: tire a sua própria cópia.
4. Faça a sua mudança.
5. Faça o commit com `git commit -s`.
6. Abra um pull request: uma mensagem que pede ao projeto que incorpore a sua mudança.
7. Um mantenedor responde.

O sign-off acrescenta uma linha ao seu commit: `Signed-off-by: Seu Nome <seu e-mail>`. Ela quer dizer: "Eu escrevi isto, ou tenho o direito de compartilhar sob a licença deste projeto." Use o nome e o e-mail das suas configurações do Git. Um nome pelo qual você é conhecido e um endereço no-reply, como o que o GitHub oferece, servem. Um projeto que precise de mais, por exemplo para uma autorização do contribuidor, diz isso no seu guia de contribuição. A linha é pública e fica no histórico do projeto. Na dúvida, pergunte ao projeto. Esqueceu? Rode `git commit --amend -s` para o último commit. O sign-off é exigido a partir do dia em que um projeto entra, e não para o histórico anterior.

Errar é normal, e quem revisa explica. Uma resposta pode levar dias ou semanas, e não tem problema perguntar de novo.

### As regras

1. **Você mantém os seus direitos autorais.** O Coletivo não pede cessão de direitos autorais.
2. Você contribui sob a licença do próprio projeto. Outras pessoas podem usar a sua mudança sob a mesma licença do resto do projeto, e você continua sendo o autor. A única exceção é uma autorização prevista na seção 3.
3. **Sign-off.** Cada commit tem a linha de sign-off descrita acima. Ela confirma o Developer Certificate of Origin (Certificado de Origem do Desenvolvedor), um texto curto e padrão que diz que você tem o direito de enviar a sua mudança.
4. Um projeto tem um guia de contribuição. Ele diz como configurar, como propor uma mudança, como são as revisões e quem decide. Um modelo está no fim deste arquivo.
5. O Código de Conduta vale. Veja [Código de Conduta](CODE_OF_CONDUCT.md).
6. Pessoas que estão começando são bem-vindas. Um projeto diz quais tarefas são boas para uma primeira mudança.
7. Os contribuidores recebem agradecimentos em público: nas notas de versão, ou numa lista de contribuidores que o projeto mantém.
8. Uma contribuição que não segue o guia não é simplesmente descartada. Quem revisa diz o que mudar e por quê. Um mantenedor pode encerrar três tipos com uma linha e um link para o guia: spam, um envio em massa ou feito por máquina que o autor não explica, e uma mudança já recusada.

### Documentos e dados

1. Guias, READMEs e arquivos de design são documentos. Eles trazem a sua própria linha de licença, para que o leitor saiba o que pode copiar.
2. Um projeto que publica dados, como um conjunto de dados de teste ou um banco de dados de peças, diz quem pode usá-los e como.
3. Imagens em um repositório dizem de onde vieram.
4. Se uma parte de um repositório tem uma licença diferente, o README a lista.

## 3. Licenças comerciais

Alguns projetos querem vender o seu código sob uma licença comercial separada, além da licença do projeto (seção 1). Para isso precisam de uma autorização do contribuidor: uma permissão curta, por escrito, de cada contribuidor, que permite ao dono do projeto vender também a contribuição sob uma licença comercial. Não é uma cessão de direitos autorais.

1. O projeto diz isso no topo do seu guia de contribuição e inclui o link para o texto da autorização.
2. O texto da autorização é publicado antes de o projeto aceitar contribuições de fora. Ele diz em palavras simples o que o projeto pode fazer com uma contribuição.
3. O mesmo texto vale para todo mundo. Ele nunca é mudado para contribuições já feitas.
4. Cada projeto fundador diz no seu próprio guia de contribuição se usa uma. Por enquanto, cada projeto publica o seu próprio texto. Veja [Perguntas em aberto](OPEN-QUESTIONS.md).
5. A licença do projeto (seção 1) continua disponível para todos, em cada versão lançada, inclusive para o trabalho contribuído enquanto o projeto era membro.
6. Isso nunca permite que uma edição paga retenha aquilo de que um indivíduo precisa. Veja [Quem é dono de quê](OWNERSHIP.md), Um projeto pode ganhar dinheiro?

## 4. Partes fechadas

Um projeto membro só pode ter uma parte fechada em três casos:

1. Uma peça feita por outra pessoa, sem substituto aberto. Exemplos: o programa de rádio do fabricante de um chip que o projeto carrega no chip, uma fonte tipográfica.
2. Uma função de uma edição paga que interessa apenas a organizações. Veja [Quem é dono de quê](OWNERSHIP.md), Um projeto pode ganhar dinheiro?
3. O código privado de um serviço hospedado pago, como a cobrança.

O código que o fabricante de um chip fixa dentro do chip ao fabricá-lo não conta como parte fechada se tudo isto for verdade: é código do próprio fabricante; o projeto não o escreve, não o encomenda, não o carrega, não o atualiza nem o distribui no seu próprio programa; e o projeto não pode substituí-lo. Tudo o que o projeto coloca em um chip ou inclui no seu próprio programa é uma parte fechada do caso 1, por exemplo um programa de rádio, um programa de inicialização ou uma biblioteca do fabricante. A linha Partes fechadas do cartão cita cada chip que guarda código fixado dentro dele, e o seu fabricante.

A versão gratuita nunca precisa de uma parte fechada feita pelo projeto, pelo seu dono ou por uma empresa ligada a eles. Código deles de que a versão gratuita precisa nunca é fechado. Cada parte fechada:

1. É **rotulada** no README: o que é, quem a fez, por que é fechada.
2. É nomeada nos passos de compilação, com o lugar onde ela entra. Não fica escondida.
3. É listada, com o que deixa de funcionar sem ela, se o produto precisa dela.

Use rótulos simples, por exemplo "parte fechada: de terceiros" ou "parte fechada: edição paga" ou "parte fechada: operação do serviço pago". Um rótulo diz a verdade em uma linha.

Um projeto que não tem parte fechada diz isso no seu README: "Nenhuma parte fechada."

## 5. Ferramentas de IA

1. Ferramentas de IA são permitidas.
2. Diga isso no pull request quando uma ferramenta de IA escreveu ou mudou mais do que algumas linhas.
3. Entenda o que você envia. Quem revisa pode pedir que você explique.
4. Não envie material cuja origem ou licença você não possa garantir. Se você não sabe dizer de onde veio, deixe de fora.
5. Um projeto pode ser mais rígido e diz isso no seu guia de contribuição.
6. Não dê dados privados, segredos ou dados de usuários a uma ferramenta de IA. Veja [Dados e privacidade](DATA-AND-PRIVACY.md), O que nunca acontece.

## 6. Modelo de guia de contribuição

Copie isto para o `CONTRIBUTING.md` do projeto e preencha.

```
# Como contribuir com <projeto>

Licença: <nome da licença e onde está o texto completo>
Licença comercial: nenhuma  /  sim: <uma frase simples, e um link para o texto da autorização>
Você mantém os seus direitos autorais. Faça o sign-off de cada commit com: git commit -s
(isso confirma o Developer Certificate of Origin).

Como configurar:  <passos, com as versões das ferramentas>
Como propor uma mudança:  <primeiro uma issue? um pull request? como são as revisões>
Quem decide:  <mantenedores, pelo nome no GitHub>
Boas primeiras tarefas:  <rótulo ou link>
Ferramentas de IA: permitidas. Diga isso no pull request. Entenda o que você envia.
Conduta: https://github.com/Ayni-Commons/.github  (Código de Conduta)
Problemas de segurança: veja SECURITY.md. Não abra uma issue pública.
Dúvidas:  <onde perguntar>
```
