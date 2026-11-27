+++
date = '2026-11-18T15:24:50+01:00'
draft = false
title = 'Sito web mdss.site'

# Must have
summary = "Questo sito!"

# Must have for CV
experience_type = "Progetto personale"
technologies = ["hugo", "sass", "css", "html", "markdown", "git"]
tech_usage.hugo = "Usato per generare il sito statico a partire da file html, markdown, fogli di stile, e varie configurazioni e layout personalizzati."
tech_usage.sass = "Utilizzato per migliorare l'esperienza di scrittura del CSS."
tech_usage.css = "Fogli di stile, non ho molto altro da dire"
tech_usage.markdown = "Utilizzato per semplificare la scrittura degli articoli e di alcune sezioni del sito."
tech_usage.git = "Sistema di versioning utilizzato."

tech_weight.hugo = 2.0
tech_weight.sass = 0.5
tech_weight.css = 0.8
tech_weight.markdown = 0.8
tech_weight.git = 1.0
+++

## Cos'è, perché esiste

Questo sito, come si sarà sicuramente intuito, è un portfolio e blog personale dove poter documentare i miei progetti in maggior dettaglio, più di quanto sia possibile fare in un Curriculum.

Attualmente il sito svolge l'unico compito dell'essere un portfolio, e di fatto sono costretto a rompere la formalità per placare la scimmietta in me che vuole scrivere articoli per un blog, ma in futuro mi piacerebbe estenderlo con una sezione più personale.

{{<br>}}

## Selezione delle tecnologie

Dopo aver avuto un'idea per un progetto, l'inizio è il solito: "Ok, ho questa fantastica idea, quali sono le tecnologie migliori per attuarla?"
Beh, dipende dagli obiettivi:

1. Questo sito DEVE essere statico. La prima cosa che ho deciso, sia per risparmiare sull'host, che per preferenze tecniche (trovo più elegante l'adozione di siti statici lì dove applicabile) è stata questa.
2. ESIGO un convertitore da Markdown a HTML. Per quanto sia divertente scrivere in HTML (non lo è, chi diavolo ha deciso che `<element> </element>` sia un modo comodo per scrivere codice?) il Markdown si presta infinitamente meglio alla scrittura di articoli.
3. DEVO avere un modo per ricercare e filtrare i post, che sia attraverso ricerca testuale in una tabella indicizzata, o che sia attraverso un sistema di tagging dei post.
4. DEVO avere dei componenti. Perché non voglio riscrivere lo stesso header 100 volte e non voglio mettere in mezzo JavaScript solo per farmi generare dell'HTML.

Avevo già un nome in mente che ero abbastanza sicuro facesse alcune di queste cose molto bene ed è Hugo.
Però a rovinare la festa ci sono altri requisiti, dei nice-to-have, che possono, facendo citazioni d'*alta cultura* televisiva, confermare o ribaltare la situazione.

1. Idealmente deve essere possibile inserire componenti HTML personalizzati dentro i file Markdown.
2. Idealmente la soluzione trovata dovrebbe gestire non solo un'unica sezione del sito, ma dovrebbe avere supporto a più sezioni, dividendo il sito in blog, portfolio o altre zone.
3. Idealmente la ricerca deve funzionare con i tag.
4. Idealmente la ricerca deve poter essere effettuata usando più di un tag nella query.
5. Idealmente la ricerca deve poter essere effettuata usando parole chiave.
6. Idealmente la tecnologia deve gravare il meno possibile sulla performance del sito web.
7. Idealmente l'apprendimento dello strumento deve fornire competenze applicabili nel mondo del lavoro.

E così, in puro stile ventunesimo secolo, chiedo a un LLM di compilare una lista di tutte le possibili tecnologie o combinazioni di tecnologie che rispettino i MUST-HAVE e che idealmente contengano i NICE-TO-HAVE.

Dopo una bella lunga lettura, giudicando le tecnologie e informandomi sulla loro adozione nel mondo professionale, ho deciso che il nice-to-have numero due aveva molta più importanza del sei, e che quindi Hugo sarebbe stato il prescelto.
E così, dopo aver scoperto di quante altre funzioni sia dotato questo strumento, il punto finale è stato lo stesso da cui sono partito: Hugo.
Ha tutti i must-have, rispetta buona parte dei nice-to-have, e lascia assolutamente zero tracce sul sito pubblicato, ciò che scrivi finisce sul sito, niente viene aggiunto.

{{<br>}}

## Primo sviluppo

Come sempre imparare una nuova tecnologia è un processo parecchio lento e a tratti frustrante, ma col tempo ormai ci ho fatto l'abitudine e ho capito che in quella fase del progetto non bisogna mai preoccuparsi della produttività.
L'importante è imparare. Ci saranno errori, ci saranno componenti inutili che andranno eliminati, il codice sarà disordinato e la scrittura lenta, ma fa niente.
E così, ho messo da parte le mie pretese di efficienza, mi sono munito di documentazione, e ho iniziato ad attuare le mie idee.

Per le prime due settimane ho tenuto una posizione ferrea sul non utilizzo di AI per il codice, nemmeno per la documentazione. Unica eccezione: la fase di scelta delle tecnologie, fase troppo importante per non usare tutta la tecnologia che abbiamo.
E qui con piacere apro una parentesi: non sono anti-AI.
Trovo l'intelligenza artificiale uno strumento molto utile sia per le fasi più esplorative del progetto che per l'automatizzazione di task ripetitivi e noiosi. Tuttavia è facile, quando si usa l'AI, finire per delegare tutto ad essa. Infatti erano ormai un po' di mesi che sentivo di aver perso un po' di fiducia nelle mie capacità, di aver sviluppato un rapporto di dipendenza dallo strumento che mi portava a misurarmi in base alla rapidità di generazione del codice piuttosto che alla qualità di questo.
Così ho deciso che per questo progetto avrei evitato il più possibile l'AI, anche nell'informarmi sugli strumenti, in modo da riottenere un metro di misura realistico per le mie abilità e tornare ad essere parte funzionante del processo di sviluppo.

{{<br>}}

## Flusso di lavoro... Insolito

A un certo punto nello sviluppo è arrivata una realizzazione, che vorrei condividere, in quanto credo siano esperienze come la seguente a inquadrare il profilo di un candidato meglio di qualunque CV.

Essendo capo di me stesso per ancora queste poche settimane prima di cercare lavoro, mi trovo a gestire il codice, il design, la direzione del progetto, la scrittura, tutto.
Il che mi dà un enorme vantaggio, perché diventa molto facile vedere una soluzione alternativa a una difficoltà tecnica. Infatti una delle limitazioni attuali del sito è che la ricerca dei post per tag richiede l'esistenza di file in .md, che sono poi linkati dalla ricerca. E per di più, i tag sono importanti per classificare e pesare l'importanza delle tecnologie che utilizzo.
Questo vuol dire che per me è impossibile introdurre nuovi tag e nuovi risultati di ricerca senza scrivere una pagina.

All'inizio credevo di dover cambiare il sistema, e fare in modo che ci sia un modo per trasformare un risultato in un link a un sito esterno (come quello della scuola) piuttosto che avere un collegamento a una pagina del sito.
Tuttavia ragionando sul problema mi sono accorto che sarebbe stato molto più carino fare effettivamente un post dedicato alla scuola e inserire le mie idee in quello che altrimenti sarebbe stato un noioso elenco di cose che abbiamo fatto.
Che sarebbe stato un elenco di progetti poco interessanti, professionalmente non così rilevanti, e che comunque è in parte immaginabile consultando i programmi dell'istituto o avendo una conoscenza degli istituti del Barese.

Così, una limitazione tecnica si è trasformata in un'idea di scrittura che ha dato una maggiore identità al mio sito.
Questo è estremamente facile da fare quando si è capi di se stesso, ma è stata per me occasione di riflettere su come certe lezioni si possono portare anche in azienda.
Non serve chissà che ristrutturazione o processo di sviluppo diverso, banalmente oggi so che se un giorno dovessi trovarmi un designer a fianco e dovessi avere difficoltà a sviluppare qualcosa, potrei provare a descrivergli il problema e chiedergli se ha soluzioni alternative che abbrevierebbero i tempi di sviluppo o che lui possa preferire.
In fin dei conti è per questo che si raccontano le proprie difficoltà, no?

Forse questa storia è scontata ed è solo un'osservazione che ha senso nel mio contesto di individuo che tende ad essere troppo preciso e pignolo, ma ci vedo un valore che tenevo a condividere.

{{<br>}}

## Dettagli tecnici
{{<br>}}
### Un'infarinatura di Hugo

Per poter descrivere il mio progetto, non posso non parlare di Hugo, che è la base su cui tutto è costruito.
Hugo è un generatore di siti statici, vale a dire che utilizza delle regole personalizzabili per trasformare un insieme di contenuti del sito in pagine.
La capacità di queste regole di essere modificate consente, a partire da una stessa regola, di cambiare lo stile, i colori, il titolo, a seconda di quale sia il contenuto ospitato.

È una definizione molto vaga, ma ora entro più nel dettaglio e diventerà tutto più chiaro.
Queste "Regole" di cui parlo altro non sono che i *Layout*, file html che includono template di Go. Faccio un esempio di cosa sia questo template di Go:
```html
<h2>Ciao, sono Massimiliano e ho {{ site.Params.myAge }} anni!</h2>
```
Come vedete, la sintassi `{{ ... }}` consente di eseguire codice all'interno di file html.

Hugo utilizza una serie di Layout specifici come `baseof.html` o `home.html` per generare pagine a partire da dei file Markdown presenti nella cartella content.
Ciascun file Markdown ha poi un front matter, un'intestazione del file contenente metadati come data di creazione, titolo, tags, e parametri aggiuntivi.
Questi dati possono essere utilizzati all'interno dei Layout per la generazione delle pagine, e insieme è possibile implementare nel sito comportamenti complessi.

Ci sono tante altre funzionalità di Hugo che utilizzo nel mio progetto, come i *Partial*, che sono praticamente dei componenti HTML da poter inserire nei Layout, o gli *Shortcode*, concetto simile ma applicato ai file Markdown, ma non è necessario sapere tutto per avere un'idea di come funzioni il sito.

{{<br>}}
### Struttura del progetto

La struttura degli elementi principali del progetto è la seguente:
```
microblog/
├-assets/
│ ├-images/
│ ├-style/
│ └-svgs/
├-content/
│ ├-education/
│ ├-jobs/
│ ├-projects/
│ ├-_index.md
│ └-whoami.md
├-layouts/
│ ├-_partials/
│ ├-_shortcodes/
│ ├-baseof.html
│ ├-home.html
│ ├-list.html
│ ├-single.html
│ ├-term.html
│ └-whoami.html
└-hugo.toml
```

La cartella degli assets è autoesplicativa, al massimo un fatto interessante è che tutte le immagini sono salvate in formato png, e vengono poi ridimensionate e convertite da Hugo in un webp, così da essere più leggere.

La cartella content contiene tutti i file Markdown. Teoricamente le cartelle hanno la loro pagina personalizzata, per cui un link come mdss.site/jobs funziona davvero, ma vi prego di non cliccare il link perché il Layout `list.html` è rimasto invariato fin dal primo giorno in quanto non mi serviva. Ho già detto che il sito è work in progress?

`whoami.md` nella versione reale sarebbe una cartella, che contiene il file `index.md` e altro, ma dopo diverse modifiche è diventata inutile per cui oggi è l'equivalente di un `whoami.md` e un ottimo pretesto per spiegare cosa fa il file `index.md`:
Quando una cartella contiene il file `index.md`, questa viene trattata come Layout singolo. Banalmente, una pagina; che viene renderizzata col Layout `single.html`.
Quando invece contiene il file `_index.md`, col trattino basso, allora la cartella è trattata come `list.html`, il famoso file che non ho mai modificato.

Nei layout poi troviamo i vari file.
`baseof.html` è la base di tutto. Lì definisco lo sfondo per il sito, gli spazi e animazioni per header e footer, il foglio di stile, metadati del sito, il titolo, e altri elementi.
Il contenuto della pagina è definito in `baseof.html` come:
```go
{{ block "main" . }}
	// Contenuto predefinito qui dentro...
{{ end }}
```
Questa sintassi permette, qualora il blocco sia definito, di sostituire il contenuto predefinito del blocco con la definizione.
Questo è ciò che il sito fa (in maniera semplificata) con le pagine singole, Hugo legge `single.html`, che definisce il blocco:
```go
{{ define "main" }}
	<h1> {{ .Title }} </h1>
	<article>
		{{ .Content }}
	</article>
{{ end }}
```
e inserisce questo dentro il `baseof.html`. `{{ .Content }}` accede al contenuto del post che `single.html` sta leggendo.

### Sistema di tag
La maggior parte del sito non è nulla di speciale, è HTML + CSS messi dentro la struttura di Hugo, un normalissimo sito Blog.
La cosa più interessante però sono i tag.
I tag sono gestiti da Hugo in automatico, ma come tutto è un sistema personalizzabile.
Cambiando `term.html` si può personalizzare il modo in cui le liste di tag vengono mostrate.

#### Descrizioni per i tag
Cliccando su un tag a caso sul mio sito, per esempio {{<tech-tag "git">}}, comparirà una lista di progetti e, per ognuno, una descrizione di come sono state usate le varie tecnologie, con il tag di ricerca in evidenza.

Questo è possibile grazie a dei parametri nel front matter di ciascuna pagina.
 `technologies = ["godot", "git"]` viene gestito da Hugo in automatico perché specificato nel `hugo.toml`:
```toml
[taxonomies]
	tag = "tags"
	technology = "technologies"
```
Ma oltre a `technologies` ci sono altri parametri che leggo manualmente per ciascun risultato di ricerca del tag e che utilizzo per compilare le descrizioni nella lista di tecnologie:
```toml
tech_usage.godot = "Motore di gioco usato per lo sviluppo del progetto."
tech_usage.git = "Sistema di versioning utilizzato."
```

`term.html` itera su tutte le pagine risultati in questo modo:
```go
// Io sono term.html
{{ range .Pages }}
	// Io sono una pagina
{{ end }}
```
Dentro il loop, il simbolo `.` viene utilizzato per riferirsi alle variabili definite nella pagina.
Pensatela un po' come trovarsi nella home del computer dal terminale:
`user@pc:/home/user$`
Possiamo fare `./script.sh` per avviare uno script nella home.
E a un certo punto ci spostiamo, `cd Immagini`
`user@pc:/home/user$`
Ora `./script.sh` non funziona più, perché `.` fa riferimento al percorso `/home/user/Immagini`.

Potremmo quindi pensare di mostrare i titoli di queste pagine:
```go
{{ .Title }}
// Io sono term.html
{{ range .Pages }}
	{{ .Title }}
	// Io sono una pagina
{{ end }}
```

Il primo `.Title` mostra `git`, perché stiamo vedendo quel tag. Invece il secondo mostra prima `Borsafrigo Simulator`, poi `Veciotruck`, ecc.

A questo punto possiamo innestare un secondo loop che vede le descrizioni.
```go
<h1>{{ .Title }}</h1>

{{ range .Pages }}
	<h2>{{ .Title }}</h2>
	
	Le mie tecnologie:<br>
	{{ range $k, $v := .Params.tech_usage}}
		* {{$k}}: {{ $v }}<br>
	{{ end }}
	
{{ end }}
```

Come abbiamo visto il front matter definisce un chiave-valore, una mappa:
```toml
tech_usage.godot = "Motore di gioco usato per lo sviluppo del progetto."
tech_usage.git = "Sistema di versioning utilizzato."
```

La sintassi `{{ range $k, $v := .Params.tech_usage}}` permette di iterare sulle coppie chiave-valore del parametro `tech_usage` e quindi restituirci le descrizioni per ciascun tag.

#### Pesi per i tag

Un'ultima cosa che vorrei mostrare è la seconda parte di questo sistema di tag.
Perché in futuro vorrei continuare a usare questo sito anche mentre le mie esperienze aumentano, e per assicurarmi che la lista dei tag sia sempre corretta e ordinata per importanza, ho bisogno di assegnare un'importanza a ciascun tag:
```toml
tech_weight.godot = 3.0
tech_weight.git = 0.5
```

Il problema di fare una cosa del genere è che nel tempo si iniziano a dare numeri a caso, e veramente la valutazione smette di avere un senso e inizia ad essere più un modo molto strano per forzare tag in una specifica posizione.
Per ovviare a questo problema ho utilizzato una delle tattiche più avanzate in assoluto nello sviluppo informatico, spesso dimenticata o sottovalutata, ma assolutamente essenziale per la risoluzione di problemi articolati come questi:
```go
{{/*
Weighting standard to follow in pages:

La tecnologia...
- 0.2: è stata MOLTO MARGINALE ****OPPURE**** sono POCO BRAVO
- 0.5: è stata MARGINALE, l'ho utilizzata abbastanza, sono bravINO
- 0.8: è stata MARGINALE, l'ho utilizzata abbastanza, sono BRAVO
- 1.0: NON è stata marginale, l'ho utilizzata abbastanza, sono bravINO
- 1.2: NON è stata marginale, l'ho utilizzata POCHINO, sono BRAVO
- 1.5: NON è stata marginale, l'ho utilizzata abbastanza, sono BRAVO
- 2.0: principale tecnologia, sono BRAVO
- 2.5: principale tecnologia, sono MOLTO BRAVO
- 3.0: UNICA tecnologia o tecnologia MOLTO PRINCIPALE, sono MOLTO BRAVO
*/}}
```
Esatto, è un commento.

Può sembrare un po' strana la logica utilizzata per la valutazione, ma ho capito che tanti dati in poche categorie sono molto più precisi di pochi dati con molti gradi di precisione, e così ho preferito intersecare l'utilizzo della tecnologia con la mia bravura per riuscire rapidamente a dare un numero a una tecnologia in base a dati abbastanza semplici.
Insomma, il classico problema dell'analogico contro il digitale ma applicato alla mia mente. Vuoi sapere dove altro ho trattato di questo concetto del trasferire pattern di ragionamento da una materia a un'altra? Bene, ti piacerà questa pagina dedicata all'istruzione: [I.I.S.S. Luigi dell'Erba](/education/luigidellerba).

Comunque, tornando a noi.
Ho un parziale, un Layout che posso inserire a mio piacimento in altri Layout, che utilizzo per posizionare una lista di tag ordinata ovunque io voglia.
Non scenderò nei dettagli del funzionamento del codice, ma è molto simile al precedente metodo: un loop itera i tag, l'altro le pagine. Viene preso il peso del tag da ciascuna pagina e sommato insieme. I tag vengono ordinati, e poi c'è un altro loop che esegue dopo e si occupa della visualizzazione.

## Futuro

In futuro questo sito cambierà molto, vorrei tanto aggiungere una sezione blog, aggiungere sezioni con miei esperimenti, parlare di quello che faccio nel tempo libero ed esprimere le mie idee personali su vari argomenti.
Se sei finito su questo sito, hai letto fino qui e ti interessa il mio modo di parlare, ti consiglio di tenere il link di questo sito salvato da qualche parte e magari provare a tornarci tra un anno.
Sono sicuro che almeno qualcosa sarà cambiato e sarà piacevole farsi un giro.