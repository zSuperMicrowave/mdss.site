+++
date = '2026-11-10T12:40:59+01:00'
draft = false
title = 'Digital Sistemi S.R.L.'

# Must have
summary = "Sviluppo di una nuova HMI in sostituzione a vecchie interfacce dell'azienda."

# Must have for CV
experience_type = "Lavoro"
technologies = ["qml", "qt-framework", "git", "cpp", "winapi", "sql", "opc-ua"]
tech_usage.git = "Sistema di versioning utilizzato."
tech_usage.qml = "Linguaggio usato dal framework Qt per definire la UI"
tech_usage.qt-framework = "Framework utilizzato per lo sviluppo dell'HMI."
tech_usage.cpp = "Linguaggio usato da Qt Framework e utilizzato nella logica di business dell'interfaccia."
tech_usage.winapi = "API usate durante dei test di gestione utenti."
tech_usage.sql = "Database utilizzato durante dei test di gestione utenti."
tech_usage.opc-ua = "Protocollo usato per connettere l'HMI ai PLC."

tech_weight.git = 0.2
tech_weight.qml = 1.5
tech_weight.qt-framework = 1.5
tech_weight.cpp = 1.5
tech_weight.winapi = 0.2
tech_weight.sql = 0.5
tech_weight.opc-ua = 0.5
+++

{{<draft>}}

## L'incarico
Ho svolto la mia prima esperienza lavorativa presso Digital Sistemi S.R.L., con un contratto a tempo determinato di un mese.
Il progetto era lo sviluppo di un'HMI per comunicare con i PLC utilizzati da un altro progetto aziendale e mi è stato affidato l'intero processo di sviluppo, dalla raccolta dei requisiti fino alla progettazione e implementazione in codice.

{{<br>}}

## Comunicazione e tecnica
Ho discusso con diversi colleghi per comprendere a pieno le esigenze del progetto, le tecnologie già in uso in azienda e le soluzioni più adatte. Questa fase di esplorazione e conversazione è stata la base per proseguire poi con progettazione e  sviluppo, effettuati in autonomia. Ho sviluppato un prototipo in Qt/QML per l'interfaccia e C++ per la logica.

In parallelo ho lavorato su un modulo di gestione utenti, realizzando prove di accesso e query su database SQL e un primo tentativo di recupero della lista utenti tramite WinAPI. Permessi e ruoli erano pianificati ma non ancora implementati.

Inoltre era in test un altro modulo impegnato a comunicare con i PLC tramite OPC UA, test effettuato con successo ma poi fermatosi a causa di riforme del progetto, che hanno portato l'attenzione ad altri componenti.

Durante il mese ho dovuto imparare da zero diversi sistemi industriali e strumenti nuovi per me. Verso la fine dell'esperienza è emerso un vincolo sull'uso di Qt, che ha reso necessario valutare alternative tecnologiche, operazione che ha poi impegnato l'ultimo periodo lavorativo.