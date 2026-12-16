---
name: "Tanki Online: analisi del client"
tagline: Dentro il rendering di un gioco WebGL
description: Reverse engineering di un client WebGL senza sorgente, con hook sul contesto grafico, shader GLSL sostituiti a runtime e lettura del protocollo binario tramite DataView. Studio personale, non un prodotto.
highlight: WebGL · GLSL · protocollo binario
stack:
  linguaggi: [JavaScript]
  giochi: [WebGL]
types: [tool, game, sicurezza]
priority: 5
status: finished
start_date: 2026-07
end_date: 2026-07
---

Un tuffo nel client WebGL di un gioco senza sorgente, tra hook, shader e protocollo binario.

## Contesto

Un esperimento personale, nato da una curiosità semplice: come è fatto il client di un gioco che gira nel browser? Dove disegna la scena, come parla con il server, dove tiene lo stato delle unità. Non avevo il codice sorgente, solo un bundle minificato da leggere dall'esterno.

Il risultato è un file JavaScript iniettato nella pagina, con un pannello per provare le modifiche e vedere subito l'effetto. È uno studio, non un prodotto.

## Il mio ruolo

Tutto mio: l'analisi del bundle, gli hook, gli shader, il pannello e le prove. Fatto nel tempo libero, senza documentazione e senza aiuto.

## Cosa ho toccato

- **Contesto WebGL**: intercetto la creazione del contesto e i programmi che il gioco compila, per poterci mettere mano senza modificare il codice originale.
- **Shader personalizzati**: programmi GLSL ES 3.00 sostituiti a runtime per cambiare il modo in cui la scena viene disegnata.
- **Stato della scena**: elementi rimossi o evidenziati, e controllo di come vengono disegnati i modelli.
- **Protocollo di rete**: il client parla con il server via WebSocket, con messaggi binari. Ho letto il formato con `ArrayBuffer` e `DataView` per capire cosa contiene.
- **Pannello di controllo**: un menu HTML iniettato nella pagina, con le opzioni attivabili a caldo.

## Architettura

Un solo file, senza build, iniettato nella pagina del gioco. Il cuore sono gli hook sui prototipi del browser: `getContext`, `createProgram`, `shaderSource`. Il resto è un insieme di shader scritti a mano, un pannello DOM e un ciclo che esegue le azioni continue.

## Scelte tecniche

- **Hook sui prototipi invece di patch al bundle**: il codice è minificato e senza nomi leggibili, quindi intercettare i punti di ingresso del browser è più stabile che cercare funzioni per nome nel sorgente.
- **Shader sostituiti, non post-processing**: si agisce sul programma che il gioco usa già, quindi il costo è quello che il motore paga comunque.
- **Lettura binaria con DataView**: il protocollo non è documentato, e i tipi vanno dedotti dai byte.
- **Niente build**: si modifica e si ricarica, perché il ciclo di prova è tutto lì.

## Stato e limiti

Non funziona più: il gioco è cambiato e servirebbe riadattarlo. Non è mantenuto e non è pensato per essere usato in partita.

Una cosa va detta: un tool di questo tipo viola i termini d'uso del gioco. L'ho scritto per capire come funziona un client WebGL, non per distribuirlo, e nel portfolio lo tengo come esercizio di reverse engineering.
