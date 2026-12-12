# Amoxina e altre sospensioni: guida al calcolatore

## Scopo e limiti

Questa pagina è un aiuto **matematico**, pensato per confrontare quantità di una sospensione orale a partire dal peso e da un valore in **mg/kg al giorno**. Il nome iniziale è Amoxina, con l'esempio di concentrazione **250 mg in 5 mL** richiesto nelle specifiche originali. Nome, concentrazione, intervallo di confronto e numero di somministrazioni possono essere modificati.

La pagina non prescrive medicinali, non identifica un prodotto dal nome, non verifica l'appropriatezza dei valori e non stabilisce orari, durata della terapia o quantità misurabili. Non è un dispositivo medico e non sostituisce le indicazioni del pediatra o del farmacista. Un risultato matematicamente corretto non garantisce che una dose sia corretta per un bambino.

**Prima dell'uso:**

- Controllare il medicinale e il principio attivo sulla confezione e nella prescrizione. Il campo nome è una semplice etichetta, non una banca dati di medicinali.
- Controllare la concentrazione della **sospensione preparata**; quella mostrata all'inizio è solo un esempio, non una verifica del prodotto in uso.
- Verificare che il valore da inserire sia espresso in **mg/kg al giorno**, non in mg/kg per singola somministrazione.
- Verificare che la prescrizione preveda il numero inserito di somministrazioni **tutte uguali**. Il programma divide sempre la quantità giornaliera in parti uguali e non calcola gli orari.
- Il calcolo riguarda un solo principio attivo e una singola concentrazione. Non usarlo per formulazioni con più principi attivi, schemi con dosi diverse, dosi di carico o indicazioni che richiedono altre conversioni.
- Il programma non controlla età, indicazione, allergie, condizioni cliniche, interazioni, limiti massimi o eventuali soglie di dose. Il valore della barra e quelli della tabella **non sono dosi consigliate**.
- Per arrotondamenti e dispositivo di misurazione, seguire le indicazioni di pediatra o farmacista. Non modificare la dose autonomamente per adattarla al misurino.

## Avvio

1. Aprire `index.html` con un browser moderno, facendo doppio clic sul file.
2. La pagina contiene HTML, CSS e JavaScript: non servono installazioni, server, account o connessione per usarla come file locale.
3. La disposizione si adatta anche a schermi piccoli. Su telefono è possibile dover scorrere orizzontalmente la tabella.

Su GitHub il file viene mostrato come codice: per usare il calcolatore, scaricarlo e aprirlo nel browser, oppure pubblicarlo come sito statico.

Se JavaScript è disattivato, i calcoli non funzionano. I dati non vengono salvati: ricaricando la pagina si riparte dai valori iniziali e il peso va inserito di nuovo.

## Come usare la pagina

### 1. Medicinale, concentrazione e peso

1. Controllare il **nome del medicinale**. È modificabile, ma cambiarlo non cambia automaticamente la concentrazione o gli altri campi.
2. Riportare la concentrazione come **mg di principio attivo in un volume espresso in mL**, riferita alla sospensione preparata. Per esempio, per la dicitura `250 mg / 5 mL`, inserire `250` nel primo campo e `5` nel secondo. Non confondere questi numeri con il contenuto totale del flacone.
3. Spuntare la casella solo dopo aver verificato nome, principio attivo e concentrazione sulla confezione. Senza questa conferma non appaiono risultati. Se si modifica nome o concentrazione, la conferma viene tolta e bisogna ripetere la verifica.
4. Inserire il **peso attuale in kg**, usando se necessario la virgola o il punto decimale.
5. Inserire il **numero di somministrazioni uguali al giorno** secondo la prescrizione. Il valore iniziale è 2; cambiarlo non modifica gli altri campi.

Quando si cambia medicinale, ricontrollare **tutti** i dati, inclusi peso, intervallo e numero di somministrazioni. Il programma non conosce né suggerisce i valori appropriati per il nuovo medicinale.

### 2. Intervallo e barra

I campi **minimo**, **massimo** e **passo** definiscono i valori di confronto in mg/kg al giorno. All'apertura valgono rispettivamente 40, 90 e 5, come nelle specifiche originali per il confronto su Amoxina. Non costituiscono un intervallo raccomandato e non vanno assunti come appropriati per altri medicinali.

Il massimo deve essere raggiungibile partendo dal minimo e aggiungendo un numero intero di passi; per esempio, 40–90 con passo 5 è valido, mentre 40–91 con passo 5 non lo è. Si possono visualizzare al massimo 200 valori. Minimo e massimo uguali producono una sola riga e la barra viene disabilitata.

Spostare la barra per selezionare un valore tra quelli configurati. Modificando l'intervallo, la selezione può cambiare: controllare sempre il valore mostrato prima di leggere i risultati.

### 3. Risultati e tabella

Il riquadro mostra:

- il totale giornaliero in mg;
- il totale giornaliero in mL;
- i mL per ciascuna somministrazione uguale.

Se sono impostate due somministrazioni, viene mostrata anche la ripartizione mattino/sera, **soltanto nell'ipotesi che sia quella prescritta**. Per qualsiasi numero di somministrazioni gli orari effettivi restano quelli indicati dal medico.

La tabella confronta tutti i valori dell'intervallo a parità di peso, concentrazione e numero di somministrazioni. La riga evidenziata corrisponde al valore selezionato sulla barra. La tabella non è una lista di dosi adatte al bambino.

### 4. Confronto di una quantità ipotetica

Il campo facoltativo consente di inserire i **mL per ciascuna somministrazione uguale**. La pagina calcola totale giornaliero in mL, mg e mg/kg, e differenza in mg rispetto al valore selezionato. È un confronto da discutere con il pediatra o il farmacista, non una proposta di modifica.

## Formule

Indicando con `P` il peso in kg, `D` il valore selezionato in mg/kg/giorno, `M` i mg dichiarati, `V` i relativi mL e `N` il numero di somministrazioni uguali:

1. Concentrazione in mg/mL = `M / V`.
2. Totale mg/giorno = `P × D`.
3. Totale mL/giorno = `(P × D) / (M / V)`.
4. mL per somministrazione = `mL/giorno / N`.

Per una quantità ipotetica `A` mL per somministrazione:

1. mL/giorno ipotetici = `A × N`.
2. mg/giorno ipotetici = `A × N × (M / V)`.
3. mg/kg/giorno ipotetici = `mg/giorno ipotetici / P`.
4. Differenza in mg/giorno = `mg/giorno ipotetici − mg/giorno selezionati`.

Le formule impiegano valori non arrotondati intermedi, nei limiti della precisione numerica di JavaScript. I risultati sono mostrati con **al massimo quattro decimali**: il simbolo `≈` segnala che il valore visualizzato è approssimato. Anche un numero senza `≈` non è necessariamente misurabile con il dispositivo disponibile né clinicamente appropriato.

## Esempio di verifica matematica

Con peso `15 kg`, concentrazione `250 mg / 5 mL`, valore `70 mg/kg/giorno` e `2` somministrazioni uguali:

- 250 / 5 = **50 mg/mL**;
- 15 × 70 = **1.050 mg/giorno**;
- 1.050 / 50 = **21 mL/giorno**;
- 21 / 2 = **10,5 mL per somministrazione**.

Inserendo `10 mL` come ipotesi per ciascuna somministrazione, il confronto mostra 20 mL/giorno, cioè 1.000 mg/giorno: 50 mg/giorno in meno rispetto al calcolo selezionato. Questo esempio non autorizza a usare o arrotondare una dose.

## Limiti tecnici degli input

- I numeri accettano virgola o punto e fino a quattro cifre decimali; non inserire separatori delle migliaia.
- Peso: maggiore di zero e fino a 300 kg.
- Concentrazione: entrambi i numeri maggiori di zero e fino a 100.000.
- Numero di somministrazioni: intero da 1 a 12.
- Minimo, massimo e passo: maggiori di zero e fino a 100.000; massimo 200 valori nell'intervallo.
- Quantità ipotetica: facoltativa, maggiore di zero e fino a 10.000 mL.

Questi limiti servono solo al funzionamento dell'interfaccia, **non sono limiti clinici**. Se i dati obbligatori sono incompleti o non validi, i risultati vengono nascosti. Se la quantità ipotetica è non valida, solo il relativo confronto viene nascosto.

## Telefono, condivisione e riservatezza

- **File locale:** trasferire `index.html` sul telefono e aprirlo con un'app/browser che esegua file HTML locali. Il supporto dipende dal dispositivo e dal browser. Una copia locale funziona senza rete.
- **Google Drive:** caricare il file e provare ad aprirlo dal browser. Google ha annunciato l'[anteprima interattiva HTML in Drive](https://workspaceupdates.googleblog.com/2026/12/preview-html-files-natively-in-google-drive.html); disponibilità e comportamento sul telefono possono variare. La pagina è autonoma e non richiede risorse esterne.
- **Sito statico, per esempio Vercel:** pubblicare `index.html` come sito statico e aprire il link sul telefono. Un sito pubblicato può essere accessibile ad altri: controllare le impostazioni di accesso del servizio. Aprire un sito ospitato richiede normalmente una connessione; non è stata configurata una modalità offline per il sito pubblicato.

Il codice non invia né memorizza i dati inseriti e non usa servizi esterni o analisi. Se si usa un servizio di hosting, questo può comunque registrare dati delle richieste di accesso secondo le proprie condizioni. Non inserire nomi dei bambini o altri dati personali nei campi o nel nome di un sito pubblico.

## File del progetto

- `index.html`: interfaccia, stili e calcoli, tutti in un unico file.
- `amoxina.md`: specifiche iniziali.
- `README.md`: questa guida.
