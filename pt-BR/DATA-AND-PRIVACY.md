# Dados e privacidade
Versão 0.9 · Ayni Commons, em incubação · 2026-12-04

Um acordo de comunidade, escrito em palavras simples. Ele vai crescer com as pessoas que chegarem.
Esta é uma tradução. Se as versões divergirem, vale o [texto em inglês](../DATA-AND-PRIVACY.md).

Este arquivo vale para todo projeto membro e todo serviço do Coletivo. Ele conta o que acontece com os seus dados e o que um projeto precisa fazer. As promessas por trás dele estão no [Contrato Social](SOCIAL-CONTRACT.md). Os termos são explicados no [Glossário](GLOSSARY.md).

## 1. Serviços essenciais

1. Todo mundo pode usar serviços essenciais de graça. Eles não pedem conta nem dados pessoais.
2. Essencial é aquilo de que uma pessoa precisa para usar, entender, consertar, proteger ou deixar de usar um produto:
   - código-fonte e documentação;
   - downloads;
   - atualizações e avisos de segurança;
   - exportação dos seus próprios dados.
3. Um serviço essencial nunca é pago, nunca exige login e nunca depende de consentimento para outra coisa.
4. Um projeto pode guardar dados técnicos de conexão, como diz a seção 2, e nada além disso.
5. Um teste: se uma pessoa não conseguir usar, entender, consertar, proteger ou deixar de usar o produto sem ele, ele é essencial.
6. Um serviço hospedado que o projeto opera, e que não é essencial, pode pedir uma conta. O produto em si, rodando a partir do repositório aberto, nunca precisa de uma.

## 2. O que nunca acontece

Em qualquer serviço, gratuito ou pago, um projeto membro nunca faz o seguinte.

1. Vender dados pessoais.
2. Compartilhar dados pessoais.
3. Montar publicidade ou perfis a partir dos dados dos usuários.
4. Treinar modelos com os dados dos usuários sem um consentimento separado.
5. Fazer do consentimento uma condição para um serviço essencial.

Dados gerados a partir dos dados dos usuários, como um perfil, uma pontuação, uma lista ou um modelo treinado, seguem as mesmas regras.

### Quatro palavras

- **Dados pessoais**: qualquer informação sobre uma pessoa ou o dispositivo dela que possa ser ligada a ela. Isso inclui nomes de conta, dados de contato, identificadores de dispositivo, endereços de rede e registros de uso.
- **Compartilhamento**: deixar que alguém que não seja o dono do projeto tenha ou use dados pessoais, por dinheiro, por um favor ou de graça. Uma empresa-mãe, uma empresa irmã ou uma empresa compradora é de fora.
- **Ajudante**: um fornecedor que trabalha com os dados apenas por instrução do projeto e para o projeto. Ele não pode usar os dados para nada próprio. Um provedor de hospedagem ou um serviço de envio de e-mails, trabalhando sob contrato e por instrução do projeto, pode ser um. Entregar dados a um ajudante não é compartilhamento. A nota de dados nomeia cada ajudante (seção 7). Uma empresa ligada ao dono do projeto nunca é um ajudante. Uma ferramenta que usa os dados para os próprios fins não é um ajudante, seja qual for o nome que tenha. Uma ferramenta de análise de uso, de publicidade ou de relatório de falhas pode ser uma dessas ferramentas. O mesmo teste vale para um provedor de pagamentos: ele só é um ajudante se não usar os dados para nada próprio, e nesse caso a nota de dados o nomeia. Isso vale também para o site de um projeto.
- **Telemetria**: qualquer dado que um produto envia sobre o seu uso ou o seu dispositivo sem que a pessoa tenha pedido isso naquele momento.

**Dados de conexão.** O endereço de onde vem uma requisição, e dados técnicos parecidos, são guardados por 30 dias ou menos, a menos que a nota de dados indique um prazo maior e o motivo.

## 3. Consentimento

Um serviço que não é essencial só pode coletar dados pessoais com consentimento. O consentimento é:

1. **Pedido antes**, não depois.
2. **Para uma única finalidade.** Cada finalidade tem a sua própria pergunta.
3. **Em palavras simples.** Diz quais dados, por quê, por quanto tempo e quem ajuda a processá-los.
4. **Desligado por padrão.** Nada vem pré-marcado.
5. **Fácil de retirar.** Retirar é tão fácil quanto dar. Não exige mais passos.
6. **Pedido uma vez.** Uma recusa é respeitada. A mesma pergunta não é repetida toda vez que o programa é aberto.

Recusar o consentimento nunca bloqueia um serviço essencial. Quem recusa continua podendo usar, entender, consertar, proteger e deixar de usar o produto.

## 4. Telemetria

1. A telemetria fica desligada, a menos que o usuário a ligue.
2. O projeto diz na nota de dados, em palavras simples, o que a telemetria envia e por quanto tempo isso fica guardado.
3. Um projeto não liga a telemetria em uma atualização.
4. Um dispositivo ou programa funciona do mesmo jeito com a telemetria desligada.

## 5. Seus dados: exportação e exclusão

1. A pedido, um projeto entrega a você os seus próprios dados em um formato aberto e legível. Faz isso em até 30 dias.
2. A pedido, um projeto exclui os seus dados. Faz isso em até 30 dias. Se precisar guardar alguma coisa, diz o que e por quê.
3. O pedido exige a prova de que os dados são seus, e nada além. Um projeto pode recusar um pedido cuja prova seja fraca demais, e diz por quê.
4. Exportação e exclusão são gratuitas.
5. Quando um projeto deixa o Coletivo ou encerra um serviço, os usuários recebem aviso com 90 dias de antecedência e um jeito de exportar e excluir. Veja [Projetos](PROJECTS.md), Saída.
6. As promessas já feitas sobre os dados que um projeto guarda ficam com esses dados.
7. Um comprador é uma parte externa. Se o projeto, ou a empresa que guarda os dados, mudar de mãos, os dados não passam ao novo dono a menos que as regras de consentimento da seção 3 sejam cumpridas. A mudança é anunciada em público antes de acontecer, e sempre antes que qualquer dado pessoal mude de mãos. Os usuários são avisados antes e podem exportar e excluir primeiro.

## 6. Antes de um serviço que coleta dados começar

Um "serviço que coleta dados" é qualquer serviço que coleta dados pessoais. Antes de ele começar:

1. A sua nota de dados (seção 7) é publicada.
2. Ela fica aberta a comentários públicos por 14 dias.
3. O dono do projeto responde aos comentários em público.
4. Se o serviço é do próprio fundador, o fundador diz isso no aviso. Veja [Governança](GOVERNANCE.md), Interesses.

Um serviço que já funciona quando o seu projeto entra faz o mesmo, e o projeto não é listado até que isso tenha sido feito. Dados coletados antes sob outros termos são nomeados na nota de dados, e qualquer compartilhamento termina antes de o projeto ser listado. Uma mudança grande (novo tipo de dado, nova finalidade, novo ajudante) repete esta seção.

## 7. A nota de dados

Todo projeto membro publica uma nota de dados. Ela é curta e fica no repositório ou no site do projeto, com link no README. Se o projeto não coleta nada, a nota diz: "Este projeto não coleta nada."

Caso contrário, é uma pequena tabela.

| Quais dados | Por quê | Por quanto tempo | Quem ajuda a processar | Como excluir |
|---|---|---|---|---|
| (por exemplo: endereço de e-mail) | (a finalidade única) | (um prazo, não "enquanto for necessário") | (o nome do ajudante, ou "ninguém") | (os passos, ou o endereço para escrever) |

Também na nota, em uma linha cada:

- se existe telemetria, e que ela fica desligada por padrão;
- por quanto tempo os dados técnicos de conexão são guardados;
- onde pedir exportação ou exclusão.

O Coletivo publica a sua própria nota de dados, para os seus endereços de contato, conduta e segurança e para a sua lista de doações.

### Modelo

```
# Nota de dados: <nome do projeto>
Última mudança: <data>

Este projeto não coleta nada.
```

ou

```
# Nota de dados: <nome do projeto>
Última mudança: <data>

| Quais dados | Por quê | Por quanto tempo | Quem ajuda a processar | Como excluir |
|---|---|---|---|---|
|  |  |  |  |  |

Telemetria: nenhuma / desligada por padrão, envia: ...
Dados de conexão guardados por: ...
Exportação e exclusão: escreva para ...
Nós nunca vendemos nem compartilhamos estes dados.
```
