# Organizzazione del progetto

## Divisione dei ruoli

### Munini Mattia - Project Manager
• Gestione del ciclo di vita dei round e della sequenza delle 5 fasi di turno.

• Implementazione del grafo pesato delle città e caricamento della mappa da file (CSV/JSON).

• Logica di validazione delle espansioni di rete (verifica raggiungibilità, slot disponibili nelle città, calcolo costi degli elettrodotti) e distribuzione finale dell'energia alle città collegate.

• Coordinamento Git/GitHub, diario di avanzamento e integrazione dei moduli.

### Tommaso Rossetto
• Implementazione della gerarchia polimorfica delle centrali (consumo risorse, produzione effettiva, usura, manutenzione e capacità di stoccaggio/batteria).

• Sistema probabilistico/a stati del Meteo e suo impatto dinamico sulle centrali rinnovabili.

• Logica del Mercato Risorse con prezzi variabili in base alla domanda/offerta e rifornimento automatico a ogni round.

• Calcolo delle emissioni di 𝐶𝑂2 prodotte dagli impianti nel turno.

### Riccardo Mazza
• Implementazione del motore d'asta interattivo per l'aggiudicazione delle nuove centrali tra i giocatori (gestione rilanci, passaggi di turno, controllo fondi).

• Calcolo del bilancio di fine round (incasso tariffe città, applicazione penali, calcolo Carbon Tax progressiva, verifica condizione di bancarotta).

• Sviluppo completo della View (rigorosamente separata dal modello) e del parser dei comandi amministratore.

## Scadenze

### UML -> 28 Dicembre 2026

### Documento di Progetto -> 11 gennaio 2027

### Inizio stesura presentazione -> 1 Febbraio 2027 (indicativa)

### Consegna del progetto -> 22 Febbraio 2027
