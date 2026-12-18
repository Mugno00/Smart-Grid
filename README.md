# Smart Grid

## Elementi del dominio

### Mappa e Città

- La mappa di gioco è costituita da un insieme di Città collegate tra loro da Elettrodotti (archi pesati).
- Ogni Città ha un nome, un fabbisogno energetico base (es. 2, 3 o 4 unità di energia per turno) che può crescere nel corso della partita, e un numero massimo di slot di allacciamento (es. al massimo 2 compagnie possono rifornire la stessa città).
- Ogni Elettrodotto collega due città e ha un costo di costruzione (legato alla distanza o alla morfologia del territorio, es. pianura vs montagna). Per potersi collegare a una nuova città, un giocatore deve partire da una città già nella propria rete (tranne per la prima città scelta a inizio partita).
- La topologia della mappa (città e collegamenti con relativi costi) viene caricata all'avvio da un file strutturato (CSV o JSON).

### Centrali Elettriche

- Ogni compagnia può possedere al massimo 3 centrali contemporaneamente (se ne acquista una quarta, deve dismetterne una vecchia).
- Le centrali si dividono in tipologie:
  - Centrale Fossile (Carbone / Gas): alta capacità produttiva e costo d'acquisto contenuto, ma richiede l'acquisto di combustibile a ogni turno e genera inquinamento (aumentando la Carbon Tax che il giocatore paga a fine turno).
  - Centrale Rinnovabile (Eolica / Solare): zero costi di combustibile e zero emissioni, ma la produzione effettiva dipende dalle condizioni atmosferiche del turno (oggetto Meteo).
  - Centrale Nucleare: altissima produzione e zero emissioni di 𝐶𝑂2, ma costo d'acquisto elevato, richiede uranio e ha un alto costo fisso di manutenzione (se non pagato, la centrale va in blocco per un turno).
  - Centrale di Accumulo (Batteria): non produce energia da sola, ma immagazzina l'energia in eccesso prodotta dalle altre centrali nei turni favorevoli per rilasciarla nei turni di picco o maltempo.

- Usura: Ogni centrale ha un indice di efficienza (100% iniziale) che cala ad ogni utilizzo; il giocatore può spendere crediti per effettuare manutenzione e ripristinarla.

### Mercato delle Risorse e Meteo:

- Mercato Risorse: gestisce le scorte disponibili di Carbone, Gas e Uranio. Il prezzo di ogni risorsa è dinamico (legge della domanda e dell'offerta: più scorte ci sono nel mercato, più basso è il prezzo unitario; quando vengono acquistate, il prezzo sale).
- Meteo: un generatore (o una macchina a stati probabilistica) determina a ogni turno le condizioni climatiche globali (Soleggiato, Ventoso, Nuvoloso, Tempesta), influenzando direttamente la resa delle centrali rinnovabili.

## Svolgimento del turno di gioco

La partita si articola in Round (es. 10 o 12 round totali, oppure fino a quando un giocatore raggiunge un certo numero di città collegate). Ogni round è diviso in 5 Fasi sequenziali, in cui tutti i giocatori agiscono in ordine di turno (determinato dal punteggio/capitale, es. chi ha meno città agisce per primo nelle fasi di mercato):

1. Fase 1 – Aggiornamento Scenario: il sistema estrae il Meteo del round e rifornisce parzialmente il MercatoRisorse. Vengono inoltre svelate le nuove centrali disponibili sul mercato delle aste; queste sono recuperate da un file strutturato (CSV o JSON).
2. Fase 2 – Asta delle Centrali: a turno, i giocatori possono mettere all'asta una centrale tra quelle disponibili, fissando una base d'asta. Gli altri giocatori rilanciano (o passano) finché un giocatore non se la aggiudica pagando l'importo offerto.
3. Fase 3 – Acquisto Risorse e Manutenzione: i giocatori acquistano dal mercato le materie prime necessarie ad alimentare le proprie centrali (rispettando la capacità massima di stoccaggio di ciascuna centrale) ed effettuano eventuale manutenzione sugli impianti usurati.
4. Fase 4 – Espansione della Rete: i giocatori possono espandere il proprio grafo di città pagando il costo degli elettrodotti e il costo di allacciamento alla città.
5. Fase 5 – Produzione, Distribuzione e Bilancio:
   - Ogni giocatore attiva le proprie centrali (consumando risorse o sfruttando il meteo) per generare energia.
   - L'energia prodotta viene distribuita alle città collegate per soddisfarne il fabbisogno.
   - Ricavi: il giocatore incassa un compenso per ogni città interamente soddisfatta (se una città riceve meno energia del suo fabbisogno, paga una tariffa ridotta o una penale per blackout).
   - Spese: vengono scalati i costi fissi di manutenzione e la Carbon Tax proporzionale alle emissioni prodotte nel turno. Chi scende sotto zero senza possibilità di coprire i debiti viene dichiarato fallito ed eliminato.

## Interazione con l’utente e View

Potete sviluppare il vostro progetto utilizzando un’interfaccia testuale o un’interfaccia grafica.

## Modalità Debug / Cheat

Implementare un parser di comandi amministratore attivabile da menu per testare il sistema durante lo sviluppo e durante la presentazione.

## Svolgimento

Lo svolgimento avverrà nel seguente modo.

1. Ciascun gruppo procede con la progettazione elaborando un opportuno documento di progetto.
   Si individuano le classi e le relazioni tra classi, esplicitando il tutto nel documento a parole e tramite diagrammi UML.
   Descriverete la struttura del vostro programma, le soluzioni implementative e le eventuali estensioni rispetto alla consegna base.
   Nel documento di progetto viene inoltre riportato il link a GitHub.
   Viene inoltre suddiviso il lavoro di sviluppo tra i membri del gruppo, partendo dalla suddivisione indicata.
   Eventuali difformità del programma finale rispetto al documento di progetto dovranno essere debitamente motivate.
2. Solo dopo aver consegnato il progetto potrete partire con lo sviluppo del vostro programma.
   - Il programma deve essere ben strutturato con codice ordinato e le varie operazioni suddivise tra i vari metodi. Ogni gruppo dovrà lavorare con una propria repository Github; Git è Legge: "Se non è su GitHub/GitLab, non esiste".
     Sarà usato per vedere chi ha fatto i commit, quante righe di codice, e quando.
   - Il programma deve compilare, andare in esecuzione e funzionare senza errori o bug.
3. Il lavoro svolto dovrà essere presentato alla classe mediante una presentazione di 15 minuti.
   Durante la discussione presenterete il vostro progetto e ogni membro del gruppo descriverà gli aspetti significativi della parte di sua competenza.
   Motiverete eventuali difformità del programma rispetto al progetto e analizzerete le criticità incontrate, dal punto di vista del lavoro e dell’interazione tra i membri del gruppo.
