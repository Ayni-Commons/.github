# Dispositivos abertos
Versão 0.9 · Ayni Commons, em incubação · 2026-12-04

Um acordo de comunidade, escrito em palavras simples. Ele vai crescer com as pessoas que chegarem.
Esta é uma tradução. Se as versões divergirem, vale o [texto em inglês](../OPEN-DEVICES.md).

Este arquivo é para projetos membros que fazem um dispositivo e para o software que roda nele. Ele também diz o que esperar de um dispositivo assim. A promessa por trás dele está no [Contrato Social](SOCIAL-CONTRACT.md). Os termos são explicados no [Glossário](GLOSSARY.md).

## 1. A ideia

1. Todo mundo é livre para entender como funcionam os dispositivos que usa todos os dias, na profundidade que escolher.
2. Entender está sempre ao seu alcance. Uma pessoa pode ler cada camada que estiver escrita, sem conta, sem pagamento e sem nada para aceitar.
3. Um dispositivo é claro desde o primeiro dia. Uma pessoa consegue configurar, usar, pedir ajuda e deixar de usar o dispositivo lendo apenas a primeira camada da seção 2 e o guia do usuário que ela indica. Cada camada mais profunda é um convite para aprender mais, no ritmo do leitor.
4. Isso é um dever do projeto, e qualquer pessoa pode conferir. Se um recurso exige que o leitor estude os arquivos de design ou o código-fonte, o projeto não cumpriu o dever.
5. Onde a camada 2 ou 3 ainda não foi escrita, o projeto diz isso e dá uma data. Ele não deixa uma lacuna em silêncio. A camada 2 fica pronta até o primeiro dia em que o dispositivo é vendido ou enviado, e a camada 4 não admite "ainda não" (seção 2).

## 2. Camadas de documentação

As camadas vão do curto ao profundo. Uma pessoa lê até onde quiser e para.

Um dispositivo tem quatro camadas. Cada uma tem um link no README do projeto.

| Camada | Nome | O que contém |
|---|---|---|
| 1 | O que este dispositivo faz | Uma página, em palavras simples |
| 2 | Guia do usuário | Configuração, uso diário, atualização, redefinição e recuperação |
| 3 | Guia de montagem e reparo | Como funciona, como abrir, consertar e remontar |
| 4 | Arquivos de design e código-fonte | Esquemas elétricos, layout da placa, arquivos mecânicos, lista de materiais, código-fonte, passos de compilação |

**A camada 1 é um arquivo chamado `WHAT-IT-DOES.md`.** Ele cabe numa página. Ele diz:

1. O que o dispositivo faz.
2. O que ele nunca faz. Por exemplo: nunca precisa de conta, nunca envia dados sem que você autorize, não pode ser desligado à distância.
3. O que ele precisa da rede e o que deixa de funcionar offline.
4. Quais partes são fechadas, usando os rótulos de [Licenças e contribuição](LICENSING-AND-CONTRIBUTING.md), Partes fechadas.
5. Como parar de usá-lo e levar os seus dados com você.
6. Até quando o projeto dá suporte a ele (seção 4).
7. Se você pode instalar a sua própria versão compilada no dispositivo que tem, e como. Se não, por quê.

**O produto é totalmente utilizável só com a camada 1 e o guia do usuário.** As camadas 3 e 4 são para quem quer profundidade.

Regras para todas as camadas:

- As camadas são de leitura gratuita. Nenhuma exige login, pagamento ou formulário.
- Cada camada diz a qual versão do dispositivo e do firmware ela se refere. Um documento que deixou de corresponder é marcado.
- A camada 4 é publicada até o dia em que o dispositivo é vendido ou enviado. Para um dispositivo, "ainda não" nunca vale para ela.
- A camada 2 é publicada até o primeiro dia em que o dispositivo é vendido ou enviado. Antes desse dia, pode ser marcada como "planejada", com uma data.
- A camada 3 pode ser marcada como "planejada", com uma lista do que falta e uma data.
- Uma imagem ou diagrama tem uma descrição em texto.
- O README tem uma pequena tabela: uma linha para cada camada, "presente", "parcial" ou "planejada".

## 3. O que um dispositivo nunca faz

O dispositivo de um projeto membro cumpre estas regras.

1. **Funciona offline.** A função principal dele funciona sem rede e sem conta. A função principal é tudo o que a camada 1, o README ou as páginas de venda dizem que o dispositivo faz, exceto o que por natureza precisa do servidor de outra pessoa. Se algo precisa de uma rede, a camada 1 diz exatamente para quê. O dispositivo continua ligando, e as funções offline continuam funcionando, quando esse serviço deixa de existir.
2. **Nenhuma conta obrigatória.** Pode existir uma conta para um serviço pago opcional. Ela nunca é necessária para configurar ou usar a função principal.
3. **Nenhum desligamento remoto.** O projeto não cria um jeito de desligar, bloquear ou deixar mais lento, à distância, um dispositivo que vendeu, deu, emprestou ou alugou. Também não usa um.
4. **Não para quando um serviço acaba.** Se um servidor, um serviço ou uma assinatura acaba, o dispositivo continua funcionando.
5. **As atualizações são suas.** Uma atualização nunca é instalada sem uma ação do dono. O dispositivo continua funcionando se você disser não. O projeto diz como instalar uma atualização e como se recuperar de uma que falhou.
6. **Nenhuma remoção em silêncio.** Um recurso de um dispositivo assim não é removido sem uma nota no changelog e um jeito de manter a versão anterior. Uma correção de segurança que remove um recurso inseguro é permitida, com uma explicação.
7. **Sua placa é sua.** Em uma placa de desenvolvimento, o dono pode instalar as próprias chaves ou desligar verificações. O projeto explica como. Ele nunca pede ao dono que grave uma configuração de uso único ou de bloqueio. Para qualquer outro dispositivo, a camada 1 diz com clareza se o dono pode instalar a sua própria versão compilada e, se não, por quê.
8. **Dados.** Quais dados saem do dispositivo, e por quê, estão na nota de dados. Veja [Dados e privacidade](DATA-AND-PRIVACY.md), A nota de dados.

## 4. Reparo e fim do suporte

Um dispositivo que não pode ser consertado nem entendido é um dispositivo que o dono não possui por inteiro. Estas regras o mantêm seu.

1. O projeto publica uma lista de peças, esquemas elétricos e notas sobre como abrir o dispositivo.
2. Ele diz onde cada peça substituível pode ser comprada.
3. Ele não impede o reparo pelo design do produto ou por software, a menos que a segurança física ou digital o exija. Nesse caso, explica por quê na camada 3.
4. Abrir ou consertar o dispositivo não encerra, por si só, nenhuma ajuda que o projeto ofereça.
5. O projeto consegue recompilar a partir do código-fonte: publica os passos de compilação, com as versões das ferramentas, para que uma pessoa os siga numa máquina limpa. Partes que não podem ser recompiladas, como o firmware fechado do fabricante de um chip, são rotuladas.
6. Cada versão lançada tem uma lista de peças, e de componentes de software, que uma pessoa pode ler.
7. **Fim do suporte.** O projeto anuncia, no repositório, na camada 1 e onde o dispositivo é vendido, a data até a qual dá correções de segurança. Quando essa data passa, os arquivos de design, o código-fonte e os guias continuam abertos, para que outras pessoas possam seguir em frente.
8. Se o projeto parar, ele diz isso em público e indica o repositório.
9. Correções e avisos de segurança continuam gratuitos enquanto durar o suporte. Veja [Segurança](SECURITY.md).

## 5. Autoavaliação

Um projeto que faz um dispositivo marca estes itens no seu README. Cada item marcado precisa de um link, ou de uma frase curta e simples.

- [ ] A camada 1, `WHAT-IT-DOES.md`, existe e cabe numa página.
- [ ] Uma pessoa consegue configurar e usar o dispositivo só com a camada 1 e o guia do usuário.
- [ ] A camada 4 está publicada e sob uma licença aceita. Veja [Licenças e contribuição](LICENSING-AND-CONTRIBUTING.md), Licenças.
- [ ] A tabela do README mostra o estado de cada camada, e as datas das planejadas.
- [ ] A função principal funciona sem rede e sem conta.
- [ ] Tudo o que precisa de rede está nomeado na camada 1.
- [ ] Não existe desligamento, bloqueio nem redução de velocidade remotos.
- [ ] A camada 1 diz se o dono pode instalar a sua própria versão compilada e, se não, por quê.
- [ ] As atualizações são opcionais, e o jeito de se recuperar está escrito.
- [ ] Os passos de compilação funcionam numa máquina limpa.
- [ ] Lista de peças, esquemas elétricos, instruções para abrir o dispositivo e lugares para comprar peças estão publicados.
- [ ] A data de fim do suporte está anunciada.

O resto da lista de requisitos (licença, partes fechadas, nota de dados) está em [Projetos](PROJECTS.md), A lista de requisitos. Marcar um item que não é verdade é um problema. Veja [Projetos](PROJECTS.md), Quando há um problema. Para a camada 3, e para a camada 2 até o dispositivo ser vendido ou enviado, um "ainda não" honesto, com data, não é um problema. Nunca é permitido para a camada 4, nem para a camada 2 depois que o dispositivo é vendido ou enviado.
