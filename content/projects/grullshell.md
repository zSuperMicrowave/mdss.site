+++
date = '2026-11-05T17:53:13+01:00'
draft = false
title = 'Grullshell'

# Must have
summary = "Desktop Shell sperimentale per Linux che prova a introdurre nuovi concetti nella gestione di file, progetti, veste grafica e produttività."

# Must have for CV
experience_type = "Progetto personale"
technologies = ['linux', "git", "qml", "javascript", "quickshell"]
tech_usage.linux = "È il sistema operativo sul quale lavora Grullshell, nonché l'OS che uso giornalmente sul mio PC, distribuzione Fedora per l'esattezza."
tech_usage.git = "Sistema di versioning utilizzato."
tech_usage.qml = "Linguaggio usato da Quickshell per definire l'interfaccia grafica e vari componenti della shell."
tech_usage.quickshell = "Framework utilizzato per la progettazione della shell, usa QML come linguaggio."
tech_usage.javascript = "Linguaggio utilizzato da QML per la scrittura di funzioni."

tech_weight.linux = 2.5
tech_weight.git = 0.5
tech_weight.qml = 2.5
tech_weight.quickshell = 2.0
tech_weight.javascript = 2.0
+++

{{<draft>}}

## Il progetto

Grullshell è una Desktop Shell sperimentale per Linux che prova a introdurre nuovi concetti nella gestione di file, progetti, veste grafica e produttività.  
La uso abitualmente sul mio sistema nonostante sia in via di sviluppo. Al momento è sviluppata con Quickshell (che si basa su QtQuick e utilizza QML come linguaggio), è installata su Fedora e si interfaccia con il Desktop Environment Niri.

L'obiettivo non è creare "Il nuovo OS definitivo" o l'ennesimo wrapper di modelli IA, ma dimostrare che nel 2026 è ancora possibile sperimentare con la User Experience come si faceva negli anni 90.

{{<br>}}

## Le origini

Grullshell nasce come bisogno.  
Dopo un anno di [Desktop Environment](https://en.wikipedia.org/wiki/Desktop_environment) a [finestre fluttuanti](https://en.wikipedia.org/wiki/Stacking_window_manager) ero passato a un [TWM](https://en.wikipedia.org/wiki/Tiling_window_manager) e avevo bisogno di una barra delle applicazioni.
[EWW](https://github.com/elkowar/eww) funzionava bene per fare delle barre, però... Era da tempo che mi preoccupavo per la mia produttività.  
Avevo comprato delle luci RGB, e pensavo che, per essere più produttivo pur disponendo di un'unica stanza, potevo distinguere psicologicamente tra momenti di gioco e momenti di lavoro utilizzando una combinazione di sfondo + luce.  
L'ideale sarebbe stato lavorare in una stanza separata da quella in cui giocavo al computer ma, ahimè, dispongo di un unico computer fisso.
Così mi metto a lavoro e inizio a usare [Quickshell](https://quickshell.org/).

{{<br>}}

## Tutto, tranne ciò per cui è nato

Preso dalla scalabilità di Quickshell, ho iniziato a implementare diverse cose.  
Prima ho reso più carino l'overview di [Niri](https://github.com/niri-wm/niri), il [DE](https://en.wikipedia.org/wiki/Desktop_environment) che utilizzo. Poi ho fatto una barra superiore che mi piacesse di più. Ho rifatto il launcher delle applicazioni, e poi... Altre idee.

Di quella benedetta idea di ambiente di lavoro non ce n'era ancora traccia, ma una volta preso in mano questo strumento capace di trasformare il mio computer, ho iniziato a chiedermi quanto di ciò che facessimo ogni giorno avesse senso...

Per scrivere un nuovo software bisogna aprire VSCode, creare il progetto, scegliere la cartella, il nome, installare docker se vogliamo fare i sofisticati (scherzo, con molti progetti ha senso farlo) e solo dopo aver installato tutto, potremo finalmente scrivere codice.  
Che... Che senso ha?  
Non avrebbe più senso avere una schermata unificata da cui è possibile creare un progetto seguendo dei template?
E avere poi degli script di modifica ed esecuzione avviabili da un launcher unificato come le applicazioni?
Penso... di sì. Allora perché non farlo?

E così nasce Grullshell.

{{<br>}}

## Se è meglio, allora perché no?

A un certo punto della storia, il desktop classico alla Windows, o alla Apple a seconda di come risolviate il dilemma dell'uovo e della gallina, ha preso il sopravvento ed è diventato lo standard.  
Sia perché i produttori quelli erano, ma, secondo me, anche perché dopo un po' di desktop tutti uguali si è dato per scontato che la formula della UI/UX di un sistema operativo fosse sempre la stessa. Ma cosa se ci sbagliassimo?

I TWM su Linux hanno già dimostrato che è possibile fare le cose in modo diverso e trarne beneficio. Ci sono modi alternativi per usare un computer che possono risultare molto più efficienti. E allora perché non osare di più? Perché non smettere di dare per ovvietà come funzioni l'interfaccia di un computer?

Grullshell è il risultato di questo, Grullshell non ha paura di cambiare le regole.

{{<br>}}

## Stesso sistema, stessa compatibilità, regole diverse

Uno dei miei obiettivi più importanti con questo progetto è quello di, sì cambiare le regole, sì sperimentare con la User Experience, ma senza mai dimenticare le fondamenta di Linux, senza mai mancare di rispetto a standard già affermati, senza mai calpestare i piedi ad altri pezzi del sistema, ad applicazioni, o ad abitudini degli utenti.

Un esempio di questo può essere un redesign che sto effettuando, a livello puramente concettuale, del calendario. Non che ci sia nulla di sbagliato in implementazioni come Google Calendar, ma col tempo ho trovato dei margini di miglioramento e un approccio generale che credo essere più efficace, maggiori dettagli in {{<incomplete>}}questa pagina che ancora non esiste{{</incomplete>}}.  
Però, conscio di quanto sia utilizzato Google Calendar, non posso semplicemente creare il mio standard personale che nessuno utilizzerà perché richiede un setup che nessuno vuole metter su. Esistono delle API, esistono degli strumenti, usiamoli! Perciò il mio nuovo calendario dovrà necessariamente rispettare il requisito dell'esser portabile su Google Calendar restando leggibile anche dall'app di Google.

Non è chissà che incredibile idea rivoluzionaria quella del mantenere la compatibilità con strumenti già esistenti, ma potrebbe sorprendere quanti progetti nella comunità Open Source, presi dalle loro idee fantastiche, si dimenticano completamente che non tutti sono disposti a metter su un server, rinunciare a compatibilità con i loro software, o dover fare 10 passaggi in più per passare dati da un posto all'altro.

Mi era capitato un giorno di vedere un intero sistema operativo sviluppato da zero con delle grafiche bellissime, una UI meravigliosa, ma fatto solo unicamente di suoi software proprietari. Un'Apple ancora più chiusa e senza né soldi né fama insomma. L'estetica era meravigliosa, tecnicamente non ho le competenze per giudicarlo, ma ciò che importa è che a prescindere da quanto fosse bello, nessuno poteva usarlo, perché non supportava applicazioni comunissime.

{{<br>}}

## Ah giusto, il nome. Sì, ecco l'origine:

Il progetto lo sto portando avanti discutendo delle idee con dei miei amici. La maggior parte delle idee sono tutte mie, ho un quaderno dove appunto cose e mi diverto la sera a scarabocchiare qualche interfaccia, però è innegabile l'influenza dei miei amici, in particolare uno di loro.

In questo gruppo c'è uno che vive in Toscana, usa molto spesso la parola "Grullo", e quindi il progetto l'ho chiamato "Grullshell" in modo simile a come un amante dello spender poco e recarsi danni alla faringe potrebbe chiamare il suo progetto "Kebabshell".

{{<br>}}
{{<br>}}