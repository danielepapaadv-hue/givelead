# Calcolatore "Quanto ti costa un cliente" – Givelead

## Cos'è
Landing per lo speech davanti a 100 imprenditori. Il pubblico inquadra un QR e fa il calcolo dal telefono.
Flusso: intro → spesa pubblicitaria ultimo mese → clienti nuovi chiusi → quanto lascia un cliente nel tempo → settore → nome e WhatsApp (saltabile) → risultato.
Risultato: costo per cliente, rapporto valore/costo, semaforo (rosso < 1, giallo 1–3, verde ≥ 3) e due consigli per colore. Nessuna proposta commerciale.

## File
- `index.html`: la pagina completa, un solo file (logo incluso).
- `design-system/`: tokens, regole del brand e loghi presi da givelead.it.

## Da fare
1. Pubblicare la pagina su givelead.it (es. givelead.it/calcolo), veloce e mobile-first: la apriranno in 100 nello stesso momento.
2. Collegare GoHighLevel: in `index.html` incollare il webhook in `const WEBHOOK_URL = ""`. Invia nome, telefono, settore, spesa, clienti, valore, costo per cliente, rapporto e colore del semaforo.
3. In GHL, un workflow che manda su WhatsApp il risultato e i consigli a chi lascia il numero.
4. Generare il QR verso l'URL definitivo (biglietto sulle sedie + slide).
5. Decidere se il passo nome/WhatsApp resta saltabile o diventa obbligatorio.
6. 
