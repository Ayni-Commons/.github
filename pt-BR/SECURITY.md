# Segurança
Versão 0.7 · Ayni Commons, em incubação · 2026-12-03

Um acordo de comunidade, escrito em palavras simples. Ele vai crescer com as pessoas que chegarem.
Esta é uma tradução. Se as versões divergirem, vale o [texto em inglês](../SECURITY.md).

Agradecemos por ajudar a manter as pessoas seguras. Este arquivo diz como relatar um problema de segurança nos repositórios do Coletivo ou em um projeto membro. Relacionado: [Projetos](PROJECTS.md), A lista de requisitos.

## 1. Relate em particular

1. Para um projeto membro, escreva primeiro ao contato de segurança no `SECURITY.md` dele. Caso contrário, ou se o projeto não tiver respondido, escreva para security@ayni-cmns.org. O fundador repassa um relato sobre outro projeto e não fica com ele.
2. Ou use o relato privado de vulnerabilidades do repositório no GitHub, se o repositório tiver esse recurso.
3. **Não** abra uma issue pública, um pull request público nem uma publicação pública para uma vulnerabilidade.
4. Diga o que você encontrou, onde e como reproduzir o problema. Uma mensagem curta basta. Não é preciso um formato especial.
5. Não teste com dados ou dispositivos de outras pessoas. Teste nos seus.
6. Não tem certeza de que é um problema de segurança? Escreva em particular mesmo assim. Ninguém é criticado por perguntar.

## 2. O que acontece depois

1. Respondemos assim que pudermos.
2. Contamos a você o que decidimos, e por quê.
3. O Coletivo corrige um problema nos seus próprios repositórios, e um projeto membro corrige um problema nos seus. Quem corrige avisa depois os usuários, em um aviso público.
4. Damos o crédito a você no aviso, se quiser. Diga como quer aparecer no aviso, ou que não quer crédito.
5. Correções e avisos de segurança são gratuitos e abertos a todos. Veja [Dados e privacidade](DATA-AND-PRIVACY.md), Serviços essenciais.
6. Um relato feito de boa-fé nunca é motivo para tratarem você mal. Isso não livra ninguém das consequências de outros comportamentos. Veja [Código de Conduta](CODE_OF_CONDUCT.md).

## 3. Hoje e depois

Por enquanto o fundador lê os relatos. Se o relato é sobre o trabalho do próprio fundador, diga. Um segundo contato, independente, é um dos primeiros papéis que a comunidade quer preencher. Veja [Perguntas em aberto](OPEN-QUESTIONS.md).

## 4. Modelo para um projeto

Ponha isto no `SECURITY.md` do projeto.

```
# Segurança
Relate uma vulnerabilidade em particular para <endereço>, ou use o relato
privado deste repositório. Por favor, não abra uma issue pública.
Respondemos assim que pudermos e damos crédito a quem relata, se essa pessoa quiser.
Versões com suporte: <quais versões recebem correções de segurança, e até quando>
```
