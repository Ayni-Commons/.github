# Licenze e contributi
Versione 0.9 · Ayni Commons, in incubazione · 2026-12-04

Un accordo di comunità, scritto in parole semplici. Crescerà insieme alle persone che si uniranno.
Questa è una traduzione. Se le versioni differiscono, vale il [testo inglese](../LICENSING-AND-CONTRIBUTING.md).

Questo file dice quali licenze usano i progetti membri e come puoi contribuire. Siamo contenti di accogliere tutti. Le promesse che ci stanno dietro sono nel [Contratto sociale](SOCIAL-CONTRACT.md).

## 1. Licenze

1. **La versione base gratuita.** Ogni progetto membro mette a disposizione almeno una versione base del suo prodotto che una persona può usare gratuitamente. Il suo sorgente è pubblicato con una delle licenze qui sotto. Un progetto senza una versione così non entra.
2. **Licenze accettate.** La licenza permette a chiunque di leggere, studiare, modificare e condividere il lavoro. Si accettano tre tipi:
   - **Permissiva**, come MIT o Apache-2.0. Le preferiamo per le librerie riutilizzabili, perché altri progetti le possono riutilizzare più facilmente.
   - **Copyleft**, come GNU GPL, LGPL o AGPL. Le versioni modificate che vengono condivise restano con la stessa licenza. L'AGPL considera condivisione anche l'offerta del programma attraverso la rete.
   - **Non commerciale**, come PolyForm Noncommercial per il software, o Creative Commons BY-NC-SA per i documenti. Chiunque può usare, studiare, modificare e condividere il lavoro, ma non venderlo né usarlo commercialmente senza l'accordo del titolare.
3. **Di' quale tipo.** Una licenza permissiva o copyleft è una licenza aperta, ciò che di solito si chiama open source. Una licenza non commerciale no: la Open Source Definition, pubblicata dalla Open Source Initiative, non ammette limiti all'uso commerciale. Quindi un progetto con una licenza non commerciale scrive sulla sua scheda «Sorgente pubblicato, non commerciale», e non chiama il prodotto «open source». La scheda indica uno di tre tipi di apertura. Vedi [Progetti](PROJECTS.md), La scheda del progetto.
4. **Hardware, documenti e dati** seguono gli stessi tre tipi. Esempi: CERN-OHL-P (permissiva) o CERN-OHL-S e CERN-OHL-W (copyleft) per l'hardware, e Creative Commons BY o BY-SA per i documenti.
5. Ogni progetto dice nel suo README quale licenza copre quale parte.
6. Un progetto può aggiungere regole, ma mai regole che tolgano ciò che la licenza concede.
7. Ciò che è stato rilasciato con una di queste licenze non viene ritirato. Vedi [Contratto sociale](SOCIAL-CONTRACT.md), Ciò che è aperto resta aperto.
8. Una licenza che permette solo di leggere il sorgente, senza modificarlo né condividerlo, non è accettata.
9. La licenza di ogni progetto sta nel suo repository. Vedi ogni repository per la licenza di Reyin, Giano e GianOS.
10. Un file di licenza sta nella cartella principale del repository, così chi visita lo trova con un clic.
11. Un nuovo file in un repository o dice la sua licenza o è coperto dal file di licenza. I file di altre persone mantengono il proprio avviso di licenza.

## 2. Contribuire

### Il tuo primo contributo

**Non ti serve il permesso di nessuno per inviare una modifica.**

1. Scegli un progetto. Apri la sua guida ai contributi, `CONTRIBUTING.md`.
2. Cerca una issue con l'etichetta `good first issue`, oppure chiedi in una issue cosa potrebbe servire.
3. Fai un fork del repository: crea la tua copia.
4. Fai la tua modifica.
5. Fai il commit con `git commit -s`.
6. Apri una pull request: un messaggio che chiede al progetto di aggiungere la tua modifica.
7. Un manutentore ti risponde.

Il sign-off aggiunge una riga al tuo commit: `Signed-off-by: Il Tuo Nome <la tua e-mail>`. Significa: «L'ho scritto io, oppure ho il diritto di condividerlo con la licenza di questo progetto». Usa il nome e l'e-mail che hai nelle impostazioni di Git. Vanno bene anche un nome con cui sei conosciuto e un indirizzo no-reply, come quello che ti dà GitHub. Un progetto che ha bisogno di più, per esempio per una concessione del contributore, lo dice nella sua guida ai contributi. La riga è pubblica e resta nella cronologia del progetto. Chiedi al progetto se hai dubbi. Te lo sei dimenticato? Esegui `git commit --amend -s` per l'ultimo commit. Viene richiesto dal giorno in cui un progetto entra, non per la sua storia precedente.

Gli errori sono normali, e i revisori spiegano. Una risposta può richiedere giorni o settimane, e chiedere di nuovo va benissimo.

### Le regole

1. **Il copyright resta tuo.** Il Collettivo non chiede nessuna cessione del copyright.
2. Contribuisci con la licenza del progetto stesso. Altre persone possono usare la tua modifica con la stessa licenza del resto del progetto, e tu ne resti l'autore. L'unica eccezione è una concessione come quella descritta nella sezione 3.
3. **Sign-off.** Ogni commit ha la riga di sign-off descritta sopra. Conferma il Developer Certificate of Origin, una dichiarazione breve e standard secondo cui hai il diritto di inviare la tua modifica.
4. Un progetto ha una guida ai contributi. Dice come configurare, come proporre una modifica, come vanno le revisioni e chi decide. Un modello è alla fine di questo file.
5. Si applica il Codice di condotta. Vedi [Codice di condotta](CODE_OF_CONDUCT.md).
6. Chi comincia è il benvenuto. Un progetto dice quali compiti vanno bene per una prima modifica.
7. I contributori vengono ringraziati in pubblico: nelle note di rilascio, o in un elenco dei contributori che il progetto tiene.
8. Un contributo che non rispetta la guida non viene semplicemente scartato. Chi fa la revisione dice cosa cambiare e perché. Un manutentore può chiudere tre tipi di contributo con una riga e un link alla guida: lo spam, un invio in massa o fatto da una macchina che l'autore non spiega, e una modifica già rifiutata.

### Documenti e dati

1. Guide, README e file di progettazione sono documenti. Portano la propria riga di licenza, così chi legge sa cosa può copiare.
2. Un progetto che pubblica dati, come un set di dati di prova o un database di componenti, dice chi può usarli e come.
3. Le immagini in un repository dicono da dove vengono.
4. Se una parte di un repository ha una licenza diversa, il README la elenca.

## 3. Licenze commerciali

Alcuni progetti vogliono vendere il loro codice con una licenza commerciale separata, oltre alla licenza del progetto (sezione 1). Per questo hanno bisogno di una concessione del contributore: un breve permesso scritto di ogni contributore che permette al titolare del progetto di vendere il contributo anche con una licenza commerciale. Non è una cessione del copyright.

1. Il progetto lo dice in cima alla sua guida ai contributi e rimanda al testo della concessione.
2. Il testo della concessione è pubblicato prima che il progetto accetti contributi esterni. Dice in parole semplici cosa il progetto può fare con un contributo.
3. Lo stesso testo vale per tutti. Non viene mai cambiato per i contributi già fatti.
4. Ogni progetto fondatore dice nella propria guida ai contributi se ne usa una. Per ora ogni progetto pubblica il proprio testo. Vedi [Domande aperte](OPEN-QUESTIONS.md).
5. La licenza del progetto (sezione 1) resta disponibile a tutti, per ogni rilascio, compreso il lavoro contribuito quando il progetto era membro.
6. Questo non permette mai a un'edizione a pagamento di trattenere ciò che serve a una persona. Vedi [Chi possiede cosa](OWNERSHIP.md), Un progetto può guadagnare denaro?

## 4. Parti chiuse

Un progetto membro può avere una parte chiusa solo in tre casi:

1. Un pezzo fatto da qualcun altro, senza un sostituto aperto. Esempi: il programma radio del produttore di un chip che il progetto carica sul chip, un carattere tipografico.
2. Una funzione di un'edizione a pagamento che interessa soltanto alle organizzazioni. Vedi [Chi possiede cosa](OWNERSHIP.md), Un progetto può guadagnare denaro?
3. Il codice privato di un servizio online a pagamento, come la fatturazione.

Il codice che il produttore di un chip fissa dentro il chip nel fabbricarlo non conta come parte chiusa se tutto questo è vero: è codice del produttore stesso; il progetto non lo scrive, non lo ordina, non lo carica, non lo aggiorna e non lo distribuisce nel proprio programma; e il progetto non può sostituirlo. Tutto ciò che il progetto mette su un chip o include nel proprio programma è una parte chiusa del caso 1, per esempio un programma radio, un programma di avvio o una libreria del produttore. La riga Parti chiuse della scheda nomina ogni chip che contiene codice fissato al suo interno, e il suo produttore.

La versione gratuita non ha mai bisogno di una parte chiusa fatta dal progetto, dal suo titolare o da un'azienda collegata a loro. Il loro codice che serve alla versione gratuita non è mai chiuso. Ogni parte chiusa:

1. È **etichettata** nel README: cos'è, chi l'ha fatta, perché è chiusa.
2. È nominata nei passaggi di compilazione, con il posto dove va. Non è nascosta.
3. È elencata, con ciò che smette di funzionare senza di essa, se il prodotto ne ha bisogno.

Usa etichette semplici, per esempio «parte chiusa: terze parti» o «parte chiusa: edizione a pagamento» o «parte chiusa: gestione del servizio a pagamento». Un'etichetta dice la verità in una riga.

Un progetto che non ha parti chiuse lo dice nel suo README: «Nessuna parte chiusa».

## 5. Strumenti di IA

1. Gli strumenti di IA sono ammessi.
2. Dillo nella pull request quando uno strumento di IA ha scritto o modificato più di poche righe.
3. Assicurati di capire ciò che invii. Il revisore può chiederti di spiegarlo.
4. Non inviare materiale di cui non puoi garantire l'origine o la licenza. Se non sai dire da dove viene, lascialo fuori.
5. Un progetto può essere più severo, e lo dice nella sua guida ai contributi.
6. Non dare dati privati, segreti o dati degli utenti a uno strumento di IA. Vedi [Dati e privacy](DATA-AND-PRIVACY.md), Cosa non succede mai.

## 6. Modello di guida ai contributi

Copia questo nel `CONTRIBUTING.md` del progetto e compilalo.

```
# Contribuire a <progetto>

Licenza: <nome della licenza e dove si trova il testo completo>
Licenza commerciale: nessuna  /  sì: <una frase semplice, e un link al testo della concessione>
Il copyright resta tuo. Aggiungi il sign-off a ogni commit con: git commit -s
(questo conferma il Developer Certificate of Origin).

Come configurare:  <passaggi, con le versioni degli strumenti>
Come proporre una modifica:  <prima una issue? una pull request? come vanno le revisioni>
Chi decide:  <manutentori, con il nome GitHub>
Compiti adatti a cominciare:  <etichetta o link>
Strumenti di IA: ammessi. Dillo nella pull request. Assicurati di capire ciò che invii.
Condotta: https://github.com/Ayni-Commons/.github  (Codice di condotta)
Problemi di sicurezza: vedi SECURITY.md. Non aprire una issue pubblica.
Domande:  <dove chiedere>
```
