# Projetos
Versão 0.9 · Ayni Commons, em incubação · 2026-12-04

Um acordo de comunidade, escrito em palavras simples. Ele vai crescer com as pessoas que chegarem.
Esta é uma tradução. Se as versões divergirem, vale o [texto em inglês](../PROJECTS.md).

**Entrar é uma promessa pública, não um selo. Leia isto antes de propor.** Os usuários vão ler o seu cartão e confiar nele. Qualquer pessoa pode conferir, e um projeto que deixa de cumprir é retirado da lista de projetos membros.

| Você pode | Você não pode |
|---|---|
| Vender edições pagas com funções de que só organizações precisam, além de hospedagem e suporte | Vender como exclusivo da versão paga algo de que um indivíduo precise, nem passar uma função gratuita para uma edição paga |
| Manter fechado, com um rótulo: peças de terceiros sem substituto aberto, funções de edição paga voltadas só a organizações e o código privado de um serviço hospedado pago | Manter fechado qualquer coisa de que a versão gratuita precise |
| Pedir uma conta em um serviço hospedado opcional | Pedir cadastro, e-mail ou formulário antes de downloads, atualizações ou documentação |
| Coletar dados, pedindo o consentimento antes | Ligar a análise de uso por padrão, ou repassar dados a uma empresa de publicidade ou de análise |
| Usar uma licença permissiva, copyleft ou não comercial, e dizer qual | Usar uma licença que só deixa as pessoas lerem o código-fonte |
| Vender uma edição ou serviço pago ao lado do gratuito | Entrar sem uma versão básica gratuita para indivíduos |
| Mudar o dono do projeto, ou vendê-lo, desde que anuncie isso antes em público | Deixar que os dados pessoais dos usuários passem para um novo dono sem o consentimento deles |
| Dizer que é um projeto membro enquanto estiver na lista de projetos membros | Dizer "aprovado", "certificado" ou "testado por", ou dizer que é um projeto membro sem estar na lista de projetos membros |

**O que você recebe:** um lugar na organização, ou um link a partir da lista, e uma linha na lista de projetos membros. Quando você entra, a página de Novidades do site conta isso. Você recebe modelos para o cartão e os outros documentos, e o fundador lê o seu cartão com você antes de ele entrar na lista. Você também entra em uma comunidade jovem que pode ajudar a moldar. Não tem certeza de que o seu projeto se encaixa? Abra antes uma issue com o título "Pergunta: meu projeto se encaixa?". Perguntar não custa nada, e teremos prazer em ajudar.

Para enviar uma mudança a um projeto, você não precisa de nada disso. Veja [Licenças e contribuição](LICENSING-AND-CONTRIBUTING.md), Como contribuir. Este arquivo é para quem propõe ou conduz um projeto. As regras por trás da tabela estão em [Quem é dono de quê](OWNERSHIP.md), Um projeto pode ganhar dinheiro?; em [Dados e privacidade](DATA-AND-PRIVACY.md); e em [Licenças e contribuição](LICENSING-AND-CONTRIBUTING.md), Licenças e Partes fechadas. As palavras estão no [Glossário](GLOSSARY.md). As promessas estão no [Contrato Social](SOCIAL-CONTRACT.md).

## 1. Entrada

1. Qualquer pessoa pode propor um projeto, ou sugerir que um entre. A proposta nomeia o dono do projeto: a pessoa ou o grupo de mantenedores que lidera o projeto. Um projeto não entra sem a concordância do seu dono. Os primeiros projetos são Reyin, Giano e GianOS; veja o repositório de cada um para a licença e os planos.
2. Abra uma issue no repositório `.github` da organização, usando o modelo da seção 6.
3. A proposta fica aberta a comentários públicos por 14 dias. Se o projeto opera um serviço que coleta dados pessoais, ponha a nota de dados dele na proposta. Veja [Dados e privacidade](DATA-AND-PRIVACY.md), Antes de um serviço que coleta dados começar.
4. Depois, o fundador decide, em público, com motivos, em até 14 dias após o fim dos comentários. Se o fundador perder esse prazo, ele publica o motivo e uma nova data na mesma issue. Essa data pode mudar uma vez, com motivo. Veja [Governança](GOVERNANCE.md), Como as decisões são tomadas. Antes de pôr o projeto na lista, o fundador lê cada item da lista de requisitos e o seu link; isso não é um teste nem uma auditoria do produto. Uma recusa cita o item da lista de requisitos ou a promessa em questão. Um projeto que cumpre a lista de requisitos é admitido, exceto durante a espera da seção 5. A visibilidade, sozinha, não é motivo para admitir um projeto; cumprir a lista de requisitos é.
5. Os projetos do próprio fundador são projetos fundadores. São projetos membros como quaisquer outros: mesma lista de requisitos, mesmo teste prático, mesmos avisos. A lista declara o interesse do fundador. Veja [Governança](GOVERNANCE.md), Interesses.
6. Concorrer com um projeto do fundador, ou com a edição ou o serviço pago dele, nunca é motivo para recusar, advertir ou remover um projeto. Quando um projeto de fato concorre, o fundador diz isso na decisão.
7. Um projeto pode entrar sem transferir o seu repositório. Ele fica na conta do seu dono, e o Coletivo põe na lista um link para ele. Um projeto que não quer depender do fundador entra assim. Se um projeto for transferido para a organização, o dono do projeto mantém acesso de administrador a ele.
8. As regras podem ficar mais rígidas com o tempo. Um novo dever passa a valer para o seu projeto 90 dias depois de decidido, e você pode sair a qualquer momento (seção 5).

## 2. A lista de requisitos

Um projeto membro cumpre todos estes. **Os itens 1, 3, 4, 5, 7, 8 e 9 valem já no dia em que o projeto entra.** "Ainda não, até tal data" só é permitido para a profundidade da documentação e dos guias. Isso quer dizer os itens 2 e 6, a camada 3 em [Dispositivos abertos](OPEN-DEVICES.md) e a camada 2 até o dispositivo ser vendido ou enviado.

1. **Uma versão básica gratuita para indivíduos, com o código-fonte publicado** sob uma licença permissiva, copyleft ou não comercial. Uma licença que só deixa as pessoas lerem o código-fonte não conta. Veja [Licenças e contribuição](LICENSING-AND-CONTRIBUTING.md), Licenças.
2. **Um README** que diz o que o produto faz e o que nunca faz.
3. **Uma nota de dados, e nada que conste da lista do que nunca acontece.** Nenhuma venda nem compartilhamento de dados pessoais. Análise de uso e telemetria ficam desligadas por padrão. Veja [Dados e privacidade](DATA-AND-PRIVACY.md), O que nunca acontece e A nota de dados.
4. **Serviços essenciais não pedem conta**, nem e-mail, nem formulário. Veja [Dados e privacidade](DATA-AND-PRIVACY.md), Serviços essenciais.
5. **Completo para indivíduos.** A versão gratuita faz tudo de que um indivíduo precisa; só as funções que interessam apenas a organizações ficam exclusivas da versão paga, e a versão gratuita nunca encolhe. Veja [Quem é dono de quê](OWNERSHIP.md), Um projeto pode ganhar dinheiro?
6. **Um guia de contribuição.** Veja [Licenças e contribuição](LICENSING-AND-CONTRIBUTING.md), Como contribuir.
7. **O Código de Conduta.** Veja [Código de Conduta](CODE_OF_CONDUCT.md).
8. **Um jeito de relatar problemas de segurança.** Veja [Segurança](SECURITY.md).
9. **Rótulos honestos, e partes fechadas de apenas três tipos:** peças de terceiros sem substituto aberto, funções de edição paga voltadas só a organizações e o código privado de um serviço hospedado pago. Nenhuma delas é necessária para a versão gratuita. Veja [Licenças e contribuição](LICENSING-AND-CONTRIBUTING.md), Partes fechadas.

### O cartão do projeto

Todo projeto membro tem um cartão: uma declaração curta que uma pessoa não técnica consegue ler. O cartão completo fica em um arquivo chamado `AYNI-COMMONS.md` no topo do repositório. Abaixo dele vêm os nove itens da lista de requisitos, cada um com um link, como a evidência por trás do cartão. O README tem uma seção chamada "Ayni Commons" com o cartão resumido, em poucas linhas que levam ao cartão completo. Para um "ainda não", o item diz o que falta e até quando. Mudar essa data, em público, não é por si só uma violação, mas uma data pode mudar no máximo duas vezes; uma terceira mudança é um problema no sentido da seção 4. Uma lacuna sem data e sem plano é um problema no sentido da seção 4.

```
**Cartão Ayni Commons: <nome do projeto>.** <O que é, em uma frase.> Membro desde <mês e ano>.

- **Dono:** <quem é dono deste projeto>
- **Estado:** <Em desenvolvimento / Versão de teste / Lançado>. <Uma frase.>
- **Abertura:** <Código aberto / Open core / Código-fonte publicado, não comercial>. <Uma frase.>
- **Licença:** <tipo · identificador>. <Que parte cada licença cobre.>
- **Versão gratuita:** <o que ela inclui>
- **Partes pagas:** <Nenhuma / Nenhuma hoje / Só, depois as partes>. <O que é, pelo nome.> <Em planejamento: as partes (um nome).>
- **Só na versão paga:** <cada função pelo nome, ou "Nada.">
- **Partes fechadas:** <Nenhuma / Nenhuma hoje / Só, depois as partes>. <O que é.> <Em planejamento: as partes (um nome).> <Quem fez cada parte e por que é fechada; para uma peça de outro fabricante de que uma parte paga ou um extra opcional precisa, o que deixa de funcionar sem ela.> <Não conta: código que o fabricante fixou dentro de cada chip, com o chip e o seu fabricante.>
- **Coleta seus dados:** <Nada / Nada hoje / Só dados de conexão / Só, depois as partes>. <O que é guardado e para quê, com um link para a nota de dados.> <Em planejamento: as partes (um nome).>
- **Dispositivo ou programa:** <Um dispositivo / Um programa>. <Para um dispositivo, um link para o que ele faz e o que nunca faz.>
- **Como contribuir:** <Como enviar uma mudança; qualquer acordo; qualquer licença comercial.>
- **Relatar um problema:** <Onde; e onde, para problemas de segurança.>

Todo projeto membro promete uma versão gratuita, completa para indivíduos, com o código-fonte publicado. Este cartão mostra o que difere entre os projetos.

Este cartão é uma promessa pública do próprio projeto. Não é um certificado: o Ayni Commons não testa nem audita os projetos. Um projeto só é membro enquanto está na lista de projetos membros. [Confira a lista de projetos membros](<link>).
```

O parágrafo no README:

```
**Projeto membro do Ayni Commons.** Estado: <estado>. Dono: <dono>.
Abertura: <tipo>. Os outros dois tipos: <os outros dois>. Licença: <tipo · identificador>.

- Partes pagas: <começo> (<o que é>). <Em planejamento: as partes (um nome).>
- Partes fechadas: <começo> (<o que é>). <Em planejamento: as partes (um nome).>
- Coleta seus dados: <começo> (<o que é>). <Em planejamento: as partes (um nome).>

[Ver o cartão completo](AYNI-COMMONS.md). Promessa pública do próprio projeto, não um certificado.
```

**Abertura.** O projeto escolhe o seu tipo de abertura, e as suas respostas, pelas regras abaixo. Um tipo ou uma resposta errados tornam o cartão errado, o que é um problema no sentido da seção 4. São três tipos. Fique com o primeiro que for verdadeiro:

1. O código-fonte da versão gratuita (o programa, ou os arquivos de design de um dispositivo) está sob uma licença não comercial, no todo ou em parte: **Código-fonte publicado, não comercial**, ou, de forma curta, "Só uso não comercial". O código-fonte é publicado. Qualquer pessoa pode usar, estudar, modificar e compartilhar, mas não pode vendê-lo nem usá-lo comercialmente sem a concordância do dono. Não é código aberto.
2. O projeto tem, ou já anunciou, uma parte fechada própria, ou uma função paga de que só organizações precisam: **Open core**. A versão para indivíduos é de código aberto e completa. Algumas partes do próprio projeto são, ou serão, pagas ou fechadas, dentro dos limites de [Licenças e contribuição](LICENSING-AND-CONTRIBUTING.md), Partes fechadas. Se todas elas só foram anunciadas, o cartão diz "Open core · partes para organizações em planejamento".
3. Nos demais casos: **Código aberto**. Tudo o que o projeto faz é publicado sob licenças abertas: código aberto para o software, hardware aberto para um dispositivo. Nada do próprio projeto é fechado.

Uma parte fechada feita por terceiros (não pelo dono do projeto nem por uma empresa ligada a ele), um serviço pago que só opera a versão gratuita e uma licença comercial vendida ao lado da licença do projeto não mudam o tipo. As linhas do cartão mostram esses casos. Os três tipos não são notas: cada um diz de que maneira um projeto é aberto.

**Respostas.** Partes pagas, Partes fechadas e Coleta seus dados respondem, cada uma, em até três linhas curtas, mais a nota "Não conta:" quando ela se aplica (o cartão completo pode acrescentar quem fez a parte e por quê, e o que deixa de funcionar sem ela):

1. **O começo**, em negrito, da lista fixa abaixo: a palavra para nenhuma, ou "Só" e as partes que são verdade, na ordem da tabela, unidas por "e" (para dados, por "ou").
2. **O que é**, nas palavras do próprio projeto, em 60 caracteres ou menos. Para dados: o que é guardado, e para quê. Pode ficar de fora quando o começo não precisa de nome, como "Nenhuma".
3. **Em planejamento:** quando algo foi anunciado e ainda não existe, as partes anunciadas e um nome curto entre parênteses. Ao lado de algo que já existe hoje, começa com "Também em planejamento:".

| Linha | Nenhuma, e nada anunciado | Nenhuma hoje, algo anunciado | Partes, depois de "Só" |
|---|---|---|---|
| Partes pagas | Nenhuma | Nenhuma hoje | o próprio dispositivo; extras opcionais; uma licença comercial; partes para organizações |
| Partes fechadas | Nenhuma | Nenhuma hoje | uma peça de outro fabricante; código das partes pagas |
| Coleta seus dados | Nada | Nada hoje | se você ativar; com uma conta; quando você compra. Ou, sozinho: "Só dados de conexão" |

Os casos citados abaixo são os de [Licenças e contribuição](LICENSING-AND-CONTRIBUTING.md), Partes fechadas.

- **O próprio dispositivo**: o projeto vende o dispositivo, pronto ou como kit. Os arquivos de design continuam gratuitos.
- **Extras opcionais**: algo que uma pessoa pode querer e de que nunca precisa, como o projeto operar, hospedar ou dar suporte à versão gratuita mediante pagamento.
- **Uma licença comercial**: o código também é vendido sob uma licença comercial, e a linha da licença a cita.
- **Partes para organizações**: uma edição, função, ferramenta ou serviço pago de que só organizações precisam.
- **Uma peça de outro fabricante**: uma parte fechada do caso 1, feita por outra pessoa, que o projeto distribui ou carrega. Se uma parte paga ou um extra opcional precisa dela, o cartão completo diz o que deixa de funcionar sem ela.
- **Código das partes pagas**: código fechado do próprio projeto, do caso 2 ou 3.
- **Dados de conexão**: a única coisa guardada são dados técnicos de conexão. Veja [Dados e privacidade](DATA-AND-PRIVACY.md), O que nunca acontece.
- **Se você ativar**: uma função opcional, ou a telemetria, envia dados. Fica desligada até a pessoa ativá-la, e pergunta antes.
- **Com uma conta**: um serviço hospedado opcional guarda dados sobre as pessoas que se cadastram.
- **Quando você compra**: o registro de uma venda.

O começo e o que é falam de hoje. Basta um para excluir "Nenhuma" ou "Nada": uma única coisa à venda ou oferecida; uma única parte sem código-fonte publicado que o projeto distribui ou carrega, inclusive de terceiros, exceto o código dentro de um chip (abaixo); ou qualquer dado guardado sobre uma pessoa em qualquer parte do projeto. O que foi anunciado nunca fica de fora: um começo com "hoje" sempre tem a sua linha "Em planejamento", e uma parte anunciada nunca é "Nenhuma". "Nenhuma" em Partes fechadas fica sozinha só quando nenhum chip do produto guarda código fixado dentro dele pelo fabricante; caso contrário, "Não conta:" cita cada um desses chips e o seu fabricante. "Nada" quer dizer que a nota de dados diz "Este projeto não coleta nada." "Só" é verdade porque as regras para ser membro não permitem mais nada; um projeto que não pode dizer "só" com verdade tem um problema no sentido da seção 4. Em texto corrido, o começo fica em minúscula e o que é fica entre parênteses: "Partes fechadas: só uma peça de outro fabricante (o programa de rádio, do fabricante do chip)."

**Em construção.** Um projeto cujo estado não é Lançado pode escrever "Em construção" no lugar de uma resposta, ou de parte dela, que ainda não sabe. Um projeto que conhece uma resposta a dá. O que foi anunciado continua com a sua linha Em planejamento. Antes de o estado passar a Lançado, o projeto troca isso pela resposta.

**Licença.** Uma linha: o tipo de licença em uma palavra, depois o nome da licença com a versão. Exemplos: "Permissiva · MIT ou Apache-2.0", "Copyleft · AGPL-3.0-or-later e CERN-OHL-S-2.0". Uma licença comercial vendida ao lado dela aparece no fim: "; também uma licença comercial".

**Código dentro de um chip.** O código que o fabricante de um chip fixa dentro do chip não conta como parte fechada quando todas as condições de [Licenças e contribuição](LICENSING-AND-CONTRIBUTING.md), Partes fechadas, são verdade. O cartão então cita cada um desses chips e o seu fabricante, depois de "Não conta:".

**Formas mais curtas.** Uma forma mais curta do cartão, como o parágrafo no README, mantém o dono, o tipo de abertura com os outros dois tipos, a linha da licença, as três respostas (o começo, o que é e qualquer linha Em planejamento) e a linha sobre a promessa pública. Ela leva ao cartão completo e nunca diz nada que o cartão completo não diga.

Um exemplo fictício do parágrafo, para o Vereda, um aplicativo de caminhadas:

```
**Projeto membro do Ayni Commons.** Estado: lançado. Dono: Vereda, uma empresa de cinco pessoas.
Abertura: código-fonte publicado, não comercial. Os outros dois tipos: código aberto, open core. Licença: Não comercial · PolyForm-Noncommercial-1.0.0; também uma licença comercial.

- Partes pagas: só uma licença comercial e partes para organizações (Vereda Clubs: rotas e listas de sócios para clubes de caminhada).
- Partes fechadas: só código das partes pagas (o código do Vereda Clubs e o seu código de pagamento).
- Coleta seus dados: só com uma conta ou quando você compra (e-mail e caminhadas, para o backup gratuito; pedidos).

[Ver o cartão completo](AYNI-COMMONS.md). Promessa pública do próprio projeto, não um certificado.
```

Um cartão diz apenas o que é verdade hoje. Um cartão errado é um problema no sentido da seção 4. Um projeto membro pode mostrar o logo do Ayni Commons ao lado do seu cartão, com um link para a sua linha em [Canais oficiais](OFFICIAL.md), Projetos membros. O logo diz apenas que o projeto está nessa lista, e sai em até 30 dias depois que o projeto deixa a lista. Só projetos membros podem usar o cartão, nos termos da [permissão de uso da marca](../BRAND-USE.md).

Ser membro é um compromisso público que pode ser conferido e encerrado. Não é um certificado. O Coletivo não testa nem audita nada.

Um projeto que faz um dispositivo também preenche a autoavaliação de [Dispositivos abertos](OPEN-DEVICES.md), Autoavaliação.

## 3. O que um projeto recebe

- Um lugar na organização no GitHub, ou um registro na lista com link para o seu próprio repositório (seção 1).
- Uma linha na lista pública de projetos membros. Veja [Canais oficiais](OFFICIAL.md), Projetos membros. Ela repete os principais fatos do cartão do projeto.
- Uma publicação na página de Novidades do site quando o projeto entra.
- Modelos para o cartão, a nota de dados, a política de segurança e o guia de contribuição. O fundador lê o cartão com o projeto antes de ele entrar na lista.
- Documentos compartilhados e uma comunidade que está começando e que você pode ajudar a moldar.

O projeto mantém seu código, seu próprio nome, sua renda e suas decisões. O Coletivo não leva nenhuma parte. Veja [Quem é dono de quê](OWNERSHIP.md), Quem é dono de quê.

## 4. Quando há um problema

Qualquer pessoa pode apontar que um projeto não cumpre a lista de requisitos. Qualquer pessoa também pode rodar o teste prático em um projeto membro e publicar o resultado. Veja [Quem é dono de quê](OWNERSHIP.md), O teste prático. Os passos são estes.

1. **Conversar primeiro.** Levante o assunto em público no repositório do projeto, ou escreva para hello@ayni-cmns.org. O dono do projeto e quem levantou o assunto tentam resolver. Isso dura no máximo 14 dias.
2. **Aviso público por escrito.** Se a conversa não resolveu, o fundador lê a reclamação. Se uma regra não está sendo cumprida, o fundador publica um aviso em público. Ele cita o item da lista de requisitos ou a promessa em questão e diz por quê. Declara qualquer interesse que o fundador tenha, como concorrer com os projetos do próprio fundador. O projeto tem 30 dias para corrigir. Ele continua listado, e a lista tem um link para o aviso. O projeto pode responder em público, e o fundador responde antes de decidir se foi corrigido. Se nenhuma regra foi quebrada, o fundador encerra a reclamação em público, com motivos. Uma reclamação que repete uma já decidida é encerrada com um link.
3. **Saída.** Se o problema continuar depois de 30 dias, o projeto deixa o Coletivo (seção 5).

**Dano urgente aos usuários.** O fundador pode retirar o projeto da lista de projetos membros na hora e explicar o motivo em público. Exemplos: dados pessoais sendo vendidos ou vazados, uma atualização que impede os usuários de acessar o produto, um produto vendido como projeto membro que não é o projeto que entrou. O fundador nomeia o dano e quem está em risco. A retirada dura no máximo 30 dias. Até lá, o fundador publica o aviso comum ou devolve o projeto à lista de projetos membros. A retirada nunca afeta o repositório, o acesso a ele ou o seu conteúdo.

**Mudança de dono.** Uma mudança de dono do projeto, inclusive a venda da empresa que é dona do projeto, é anunciada em público antes de acontecer, e sempre antes que qualquer dado pessoal mude de mãos. O novo dono confirma a lista de requisitos em público em até 30 dias. Até lá, a lista marca o projeto como "troca de dono em andamento". Quanto aos dados, o comprador é uma parte externa. Veja [Dados e privacidade](DATA-AND-PRIVACY.md), Seus dados: exportação e exclusão.

Os limites ao poder do fundador são: o aviso é público, os motivos são públicos, e o projeto pode sair com seu código e seu nome. Veja [Governança](GOVERNANCE.md), O fundador como guardião. Como recorrer de uma decisão ainda está em aberto. Se o problema está num projeto do próprio fundador, o aviso diz isso e o fundador pede comentários públicos antes de agir. Uma reprovação no teste prático continua valendo até que o problema seja corrigido. [Perguntas em aberto](OPEN-QUESTIONS.md) lista o que ainda está em aberto.

## 5. Saída

**Por escolha.** Um projeto pode sair a qualquer momento.

1. O dono do projeto tira o repositório da organização. Um projeto que nunca foi transferido para a organização é simplesmente retirado da lista. A pedido, o fundador transfere o repositório para a conta do próprio dono. O fundador nunca o apaga, nunca fica com ele e nunca o retém.
2. A lista registra que o projeto saiu, com a data, e tem um link para os motivos. Um projeto que saiu deixa de dizer que é um projeto membro. É na lista que os leitores devem confiar.
3. Os usuários de qualquer serviço recebem aviso com 90 dias de antecedência e um jeito de exportar e excluir seus dados. Veja [Dados e privacidade](DATA-AND-PRIVACY.md), Seus dados: exportação e exclusão.
4. As promessas já feitas sobre os dados que o projeto guarda ficam com esses dados. Se a nota de dados dizia "nunca vendidos", continua assim depois que o projeto sai.

**Por aviso, ou quando é convidado a sair.** Um projeto que não corrigiu um problema (seção 4) sai do mesmo modo. Ele mantém seu código, seu nome e sua renda. Só sai da lista. Um projeto que saiu depois de um aviso, ou enquanto um aviso estava aberto, pode propor de novo seis meses depois do dia em que saiu da lista, e a nova proposta traz um link para o aviso. O fundador não toma o repositório, o nome nem a renda de um projeto, e não remove um projeto em segredo.

O que foi publicado sob uma licença aceita continua sob essa licença. Não é retirado. Veja [Contrato Social](SOCIAL-CONTRACT.md), O que é aberto continua aberto.

Se um projeto sai, a lista diz isso, com a data. O registro da decisão continua público.

## 6. Modelo de proposta

Copie isto para uma nova issue. Respostas curtas servem.

```
Nome do projeto:
O que ele faz (3 linhas):
O que ele nunca faz:
O cartão (seção 2), preenchido como rascunho: o que é, dono, estado,
abertura, licença, versão gratuita, partes pagas, só na versão paga,
partes fechadas, coleta seus dados, dispositivo ou programa, como
contribuir, onde relatar um problema.
Link do repositório. Ele vai ficar onde está, ou vai para a organização?
Qualquer interesse pessoal que o fundador ou outras pessoas devam conhecer:
Lista de requisitos (seção 2): marque cada item, ou diga o que falta e até quando.

Seis perguntas. Um "sim" para 1, 3, 4, 5 ou 6 não é permitido: corrija primeiro (veja a tabela).
1. Uma edição ou serviço pago tem uma função de que um indivíduo precisa, ou que antes era gratuita?
2. Alguma parte é fechada? Se sim: quem a escreveu, o que faz, por que é fechada, e o que deixa de funcionar sem ela.
3. Downloads, atualizações ou documentação exigem conta, e-mail ou formulário?
4. Análise de uso, telemetria ou relatórios de falha ficam ligados antes de o usuário dizer sim?
5. Alguma empresa externa recebe dados dos usuários e os usa para os próprios fins?
6. Falta uma versão básica gratuita para indivíduos, ou a licença só deixa as pessoas lerem o código-fonte?
```
