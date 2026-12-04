# Dispositivi aperti
Versione 0.7 · Ayni Commons, in incubazione · 2026-12-03

Un accordo di comunità, scritto in parole semplici. Crescerà insieme alle persone che si uniranno.
Questa è una traduzione. Se le versioni differiscono, vale il [testo inglese](../OPEN-DEVICES.md).

Questo file è per i progetti membri che producono un dispositivo, e per il software che ci gira sopra. Ti dice anche cosa aspettarti da un dispositivo così. La promessa che ci sta dietro è nel [Contratto sociale](SOCIAL-CONTRACT.md). I termini sono spiegati nel [Glossario](GLOSSARY.md).

## 1. L'idea

1. Ognuno è libero di capire come funzionano i dispositivi che usa ogni giorno, alla profondità che sceglie.
2. Hai sempre la possibilità di capire. Una persona può leggere ogni livello che è stato scritto, senza account, senza pagare e senza dover accettare nulla.
3. Un dispositivo è chiaro dal primo giorno. Una persona può configurare, usare, farsi aiutare con il dispositivo e smettere di usarlo leggendo solo il primo livello della sezione 2 e la guida per l'utente a cui rimanda. Ogni livello più profondo è un invito a saperne di più, con i tempi di chi legge.
4. Questo è un dovere del progetto, e chiunque può controllarlo. Se una funzione richiede a chi legge di studiare i file di progettazione o il sorgente, il progetto non l'ha rispettato.
5. Dove il livello 2 o 3 non è ancora scritto, il progetto lo dice e indica una data. Non lascia un vuoto silenzioso. Il livello 2 c'è entro il primo giorno in cui il dispositivo viene venduto o spedito, e il livello 4 non ha nessun «non ancora» (sezione 2).

## 2. I livelli della documentazione

I livelli vanno dal breve al profondo. Una persona legge fin dove vuole, e si ferma.

Un dispositivo ha quattro livelli. Ciascuno ha un link dal README del progetto.

| Livello | Nome | Cosa contiene |
|---|---|---|
| 1 | Cosa fa questo dispositivo | Una pagina, in parole semplici |
| 2 | Guida per l'utente | Configurazione, uso quotidiano, aggiornamento, ripristino, recupero |
| 3 | Guida alla costruzione e alla riparazione | Come funziona, come aprirlo, ripararlo e ricostruirlo |
| 4 | File di progettazione e sorgente | Schemi elettrici, disegno della scheda, file meccanici, distinta dei materiali, codice sorgente, passaggi di compilazione |

**Il livello 1 è un file chiamato `WHAT-IT-DOES.md`.** Sta in una pagina. Dice:

1. Cosa fa il dispositivo.
2. Cosa non fa mai. Per esempio: non ha mai bisogno di un account, non invia mai dati senza una tua scelta, non si può spegnere a distanza.
3. Cosa gli serve dalla rete, e cosa smette di funzionare offline.
4. Quali parti sono chiuse, usando le etichette di [Licenze e contributi](LICENSING-AND-CONTRIBUTING.md), Parti chiuse.
5. Come smettere di usarlo e portare con te i tuoi dati.
6. Fino a quando il progetto lo supporta (sezione 4).
7. Se puoi installare una tua versione compilata sul dispositivo che hai, e come. Se no, perché.

**Il prodotto è pienamente utilizzabile con solo il livello 1 e la guida per l'utente.** I livelli 3 e 4 sono per chi vuole andare a fondo.

Regole per tutti i livelli:

- I livelli sono gratuiti da leggere. Nessuno sta dietro un login, un pagamento o un modulo.
- Ogni livello dice quale versione del dispositivo e del firmware descrive. Un documento che non corrisponde più è segnalato.
- Il livello 4 è pubblicato entro il giorno in cui il dispositivo viene venduto o spedito. Per un dispositivo, «non ancora» non vale mai per questo livello.
- Il livello 2 è pubblicato entro il primo giorno in cui il dispositivo viene venduto o spedito. Prima di quel giorno può essere segnato come «previsto», con una data.
- Il livello 3 può essere segnato come «previsto», con un elenco di ciò che manca e una data.
- Un'immagine o un diagramma ha una descrizione testuale.
- Il README ha una piccola tabella: una riga per ogni livello, «presente», «parziale» o «previsto».

## 3. Cosa non fa mai un dispositivo

Il dispositivo di un progetto membro rispetta queste regole.

1. **Funziona offline.** Il suo compito principale non richiede né rete né account. Il compito principale è tutto ciò che il livello 1, il README o le pagine di vendita dicono che il dispositivo fa, tranne ciò che per sua natura ha bisogno del server di qualcun altro. Se qualcosa ha bisogno della rete, il livello 1 dice esattamente per cosa. Il dispositivo si avvia comunque, e le sue funzioni offline continuano a funzionare, quando quel servizio non c'è più.
2. **Nessun account richiesto.** Un account può esistere per un servizio a pagamento facoltativo. Non serve mai per configurare o usare il compito principale.
3. **Nessuno spegnimento a distanza.** Il progetto non costruisce un modo per spegnere, bloccare o rallentare a distanza un dispositivo che ha venduto, regalato, prestato o noleggiato. E non ne usa nemmeno uno.
4. **Nessun arresto quando un servizio finisce.** Se un server, un servizio o un abbonamento finisce, il dispositivo continua a funzionare.
5. **Gli aggiornamenti sono tuoi.** Un aggiornamento non viene mai installato senza un'azione del proprietario. Il dispositivo continua a funzionare se dici di no. Il progetto dice come installare un aggiornamento e come ripristinare il dispositivo dopo un aggiornamento non riuscito.
6. **Nessuna rimozione silenziosa.** Una funzione di un dispositivo così non viene rimossa senza una nota nel registro delle modifiche e un modo per tenere la versione precedente. Una correzione di sicurezza che rimuove una funzione non sicura è consentita, con una spiegazione.
7. **La tua scheda è tua.** Su una scheda di sviluppo, il proprietario può installare le proprie chiavi o disattivare i controlli. Il progetto spiega come. Non chiede mai al proprietario di scrivere un'impostazione irreversibile, cioè programmabile una sola volta, o un'impostazione di blocco. Per qualsiasi altro dispositivo, il livello 1 dice chiaramente se il proprietario può installare una propria versione compilata, e se no, perché.
8. **Dati.** Quali dati lasciano il dispositivo, e perché, sta nella nota sui dati. Vedi [Dati e privacy](DATA-AND-PRIVACY.md), La nota sui dati.

## 4. Riparazione e fine del supporto

Un dispositivo che non si può riparare o capire è un dispositivo che il suo proprietario non possiede davvero. Queste regole lo mantengono tuo.

1. Il progetto pubblica un elenco dei componenti, gli schemi elettrici e note su come aprire il dispositivo.
2. Dice dove si può comprare ogni componente sostituibile.
3. Non blocca la riparazione con scelte di progettazione o con il software, a meno che non lo richiedano la sicurezza delle persone o la sicurezza informatica. In quel caso ne spiega il motivo nel livello 3.
4. Aprire o riparare il dispositivo non ti fa perdere, di per sé, l'aiuto che il progetto offre.
5. Il progetto può ricostruire dal sorgente: pubblica i passaggi di compilazione, con le versioni degli strumenti, così che una persona possa seguirli su una macchina pulita. Le parti che non si possono ricostruire, come il firmware chiuso del produttore di un chip, sono etichettate.
6. Ogni rilascio ha un elenco dei componenti, e dei componenti software, che una persona può leggere.
7. **Fine del supporto.** Il progetto annuncia, nel repository, nel livello 1 e dove il dispositivo viene venduto, la data fino alla quale fornisce correzioni di sicurezza. Quando quella data passa, i file di progettazione, il sorgente e le guide restano aperti, così altri possono andare avanti.
8. Se il progetto si ferma, lo dice in pubblico e indica il repository.
9. Le correzioni e gli avvisi di sicurezza restano gratuiti finché dura il supporto. Vedi [Sicurezza](SECURITY.md).

## 5. Autoverifica

Un progetto che produce un dispositivo spunta queste voci nel suo README. Una spunta richiede un link, o una breve frase semplice.

- [ ] Il livello 1, `WHAT-IT-DOES.md`, esiste e sta in una pagina.
- [ ] Una persona può configurare e usare il dispositivo solo con il livello 1 e la guida per l'utente.
- [ ] Il livello 4 è pubblicato con una licenza accettata. Vedi [Licenze e contributi](LICENSING-AND-CONTRIBUTING.md), Licenze.
- [ ] La tabella del README mostra lo stato di ogni livello, e le date per quelli previsti.
- [ ] Il compito principale si svolge senza rete e senza account.
- [ ] Tutto ciò che ha bisogno di una rete è indicato nel livello 1.
- [ ] Non esiste nessuno spegnimento, blocco o rallentamento a distanza.
- [ ] Il livello 1 dice se il proprietario può installare una propria versione compilata, e se no, perché.
- [ ] Gli aggiornamenti sono facoltativi, e il modo per ripristinare il dispositivo è descritto.
- [ ] I passaggi di compilazione funzionano su una macchina pulita.
- [ ] Elenco dei componenti, schemi elettrici, note per aprire il dispositivo e luoghi dove comprare i componenti sono pubblicati.
- [ ] La data di fine del supporto è annunciata.

Il resto della lista di controllo (licenza, parti chiuse, nota sui dati) è in [Progetti](PROJECTS.md), La lista di controllo. Una spunta che non è vera è un problema. Vedi [Progetti](PROJECTS.md), Quando c'è un problema. Per il livello 3, e per il livello 2 finché il dispositivo non viene venduto o spedito, un «non ancora» onesto e con una data non è un problema. Non è mai ammesso per il livello 4, né per il livello 2 dopo che il dispositivo è stato venduto o spedito.
