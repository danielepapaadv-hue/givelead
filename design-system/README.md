# Givelead

Givelead è un'agenzia di lead generation con sede a Roma. Questo sistema raccoglie colori, caratteri, forme e componenti presi dal sito givelead.it, così che pagine, landing, presentazioni e creatività abbiano lo stesso aspetto.

Valori letti dal sito: i colori navy e blu, i due caratteri, i raggi di card, campi e bottoni, il fondo bianco dei campi e il bordo grigio dei bottoni secondari. Tutto ciò che è segnato "derivato" nei token è stato aggiunto per completare il sistema e va confermato.

## Voce

Givelead parla da consulente: concreto, diretto, orientato ai numeri. Promette risultati misurabili, non effetti speciali.

- Frase guida del sito: *"Acceleriamo la crescita del tuo business con strategie digitali concrete, misurabili e orientate ai risultati."*
- Si dà del tu al lettore ("Attira persone in target, raccogli contatti di valore e trasformali in clienti").
- Verbi d'azione, frasi brevi, niente gergo tecnico non spiegato: chi legge è un imprenditore, non un marketer.
- I titoli dicono un risultato o una domanda concreta ("Quanto ti costa un cliente?"), non uno slogan.
- Evitare: superlativi vuoti ("il migliore", "rivoluzionario"), promesse senza numeri, inglesismi dove esiste la parola italiana.

## Colori

Il sito è scuro: fondo `navy` (#1C1F37), testo bianco, un solo accento `brand-blue` (#008AFC). Il blu è raro e funzionale: bottoni, campi, link, barre di avanzamento. Non si usa per grandi sfondi di testo.

- Testo bianco su `brand-blue` arriva a 3,48:1: va bene solo per etichette di bottone in grassetto da 18px in su. Per testo piccolo su blu usare `field-ink`.
- Sul tema chiaro (documenti, report stampabili) i link e il testo blu usano `link`, che si scurisce a #0070D1.
- I tre colori `signal-*` servono solo per stati (semaforo, errori, conferme) e restano piccoli.

## Tipografia

- **DM Sans** (`--font-heading`) per i titoli, in grassetto, interlinea stretta.
- **Manrope** (`--font-body`) per il testo corrente e le etichette.
- Entrambi da Google Fonts: `https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,600;9..40,700&family=Manrope:wght@400;500;600&display=swap`

## Forme

- Card e immagini: `radius-md` (12px).
- Campi dei form: `radius-field` (21px), fondo `field-bg` bianco anche sul tema scuro, bordo `brand-blue`.
- Bottoni: pillola, `radius-pill` (34px). Primario pieno in `brand-blue`; secondario `navy` con bordo `border-neutral`.
- Niente ombre: la profondità si dà con `surface-raised` e il bordo `line`.

## Iconografia

Il sito usa una emoji come etichetta sopra ogni titolo di sezione (👋 Cosa facciamo, 💼 I nostri servizi, 📂 Come lavoriamo, ✍️ Scrivici). È l'unico uso di icone: una per sezione, sopra il titolo, mai dentro le card o nei bottoni.

## Logo

Il logo è il simbolo (una piccola rete di persone collegate) seguito dalla scritta "Givelead" in un sans geometrico leggero. Si usa sempre intero, simbolo più scritta.

- `logo-bianco.png`: su `navy` e su fondi scuri. È la versione del sito.
- `logo-navy.png`: su bianco e su fondi chiari, ricavata dalla versione bianca colorandola in `navy`.
- Altezza minima 28px su schermo; spazio libero attorno pari almeno all'altezza della "G".
- Non ricolorarlo in blu, non metterlo su `brand-blue`, non aggiungere ombre o contorni.

## Componenti

- **Button**: primario e secondario a pillola.
- **Field**: campo bianco arrotondato, con etichetta e messaggio d'errore.
- **Card**: riquadro di servizio con titolo, testo e tag.
