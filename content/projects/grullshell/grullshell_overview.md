+++
date = '2026-11-05T16:53:13+01:00'
draft = true
title = 'Grullshell'
tags = ['linux']
summary = "Cos'è Grullshell? Come funziona? Quali feature avrà? Scoprilo cliccando su questo post."
+++

## Le origini

Grullshell nasce come bisogno.  
Dopo un anno di [Desktop Environment](https://en.wikipedia.org/wiki/Desktop_environment) a [finestre fluttuanti](https://en.wikipedia.org/wiki/Stacking_window_manager) ero passato a un [TWM](https://en.wikipedia.org/wiki/Tiling_window_manager) e avevo bisogno di una barra delle applicazioni.
[EWW](https://github.com/elkowar/eww) funzionava bene per fare delle barre, però... Era da tempo che mi preoccupavo della mia produttività. Avevo comprato delle luci RGB, e pensavo che, per essere più produttivo usando un unico computer, potevo distinguere psicologicamente tra momenti di gioco e momenti di lavoro utilizzando una combinazione di sfondo + luce.
L'ideale sarebbe stato lavorare in una stanza separata da quella in cui giocavo al computer ma, aimè, dispongo di un unico computer fisso.
Così mi metto a lavoro e inizio a usare [Quickshell](https://quickshell.org/).

## Tutto, tranne ciò per cui è nato

Preso dalla scalabilità di Quickshell, ho iniziato ad implementare diverse cose.  
Prima ho reso più carino l'overview di [Niri](https://github.com/niri-wm/niri), il [DE](https://en.wikipedia.org/wiki/Desktop_environment) che utilizzo. Poi ho fatto una barra che mi piacesse di più. Ho rifatto il launcher delle applicazioni, e infine... Idee nuove hanno raggiunto la mia mente.
Di quella benedetta idea di ambiente di lavoro non ce n'era ancora traccia, ma una volta preso in mano questo strumento capace di trasformare il mio computer, iniziavo a chiedermi quanto di ciò che facessimo ogni giorno avesse senso...
Per scrivere un nuovo software bisogna aprire VSCode, creare il progetto, scegliere la cartella, il nome, installare docker se vogliamo fare i sofisticati (scherzo, con molti progetti ha senso farlo), e solo dopo aver installato tutto, potremo finalmente scrivere codice.
Che... Che senso ha?
Non avrebbe più senso avere una schermata unificata da cui è possibile creare un progetto seguendo dei template?
E avere poi degli script di modifica ed esecuzione avviabili da un launcher unificato come le applicazioni?
Penso... di sì.
E allora perché non farlo? E così nasce Grullshell.

## Se è meglio, allora perché no?

A un certo punto della storia, il desktop classico alla Windows, o alla Apple a seconda di come risolviate il dilemma dell'uovo e della gallina, ha preso il sopravvento ed è diventato lo standard.  
Sia perché i produttori quelli erano, ma, secondo me, anche perché dopo un po' di desktop tutti uguali si è dato per scontato che la formula della UI/UX di un sistema operativo fosse sempre la stessa. Ma cosa se ci sbagliassimo?

I TWM su Linux hanno dimostrato che evidentemente possiamo sbagliarci. Ci sono modi alternativi per usare un computer che possono risultare molto più efficienti. E allora perché non osare di più? Perché non smettere di dare per ovvietà come funzioni l'interfaccia di un computer?

Grullshell è il risultato di questo, Grullshell guarda in faccia la UX moderna e dice: "Tu non hai capito un c***o".

## Filesystem, non ci abbiamo capito un ca...

