# C Socket Escape Room (Client/Server)
Applicazione client/server sviluppata in C che utilizza socket TCP per implementare escape room interattive.

## Funzionalità principali
- Comunicazione client/server tramite socket TCP 
- Gestione protocolli personalizzati
- Esecuzione da terminale Linux
- Makefile incluso

## Tecnologie utilizzate
- C
- Socket TCP
- Linux terminal
- Makefile

## Struttura del repository
- `/client` → codice client + header
- `/server` → codice server + header
- `/other` → file di supporto
- `makefile` → compilazione
- `exec2024.sh` → script di esecuzione
- `/doc` → documentazione e schema progetto

## Come eseguirlo
1. Aprire un terminale Linux nella root del progetto
2. Eseguire `make`
3. Avviare il server: `./server`
4. Avviare il client: `./client`
