# Scheda Dati — Festival Segnale

Documentazione della struttura dati ospitata su **Supabase** per gestire dinamicamente il programma, le sedi e la galleria fotografica del festival immaginario *Segnale*.

## 1. Entità
Il database si basa su due tabelle principali nel schema `public`:
* **`sedi`**: rappresenta i luoghi fisici che ospitano il festival, completi di immagini e coordinate geografiche.
* **`eventi`**: rappresenta i singoli appuntamenti in programma (incontri, laboratori, mostre).

---

## 2. Campi delle entità

### Tabella `sedi`

| Campo | Tipo (Supabase) | Descrizione | Esempio |
| :--- | :--- | :--- | :--- |
| `id` | `int8` (Intero) | Chiave primaria univoca della sede | `1` |
| `nome` | `text` | Nome dello spazio nel festival e denominazione della sede | `"Officina Nord — Sede centrale"` |
| `indirizzo` | `text` | Indirizzo stradale e città | `"Corso Duca degli Abruzzi 24, Torino"` |
| `luogo` | `text` | Nome istituzionale dell'edificio o campus | `"Politecnico, sede centrale"` |
| `immagine` | `text` | Percorso relativo della fotografia della sede | `"assets/luoghi/sede-centrale.jpg"` |
| `immagine_alt` | `text` | Testo alternativo per l'accessibilità della foto | `"Facciata della sede centrale del Politecnico..."` |
| `latitudine` | `float8` (Decimale) | Coordinata geografica (latitudine) | `45.0619` |
| `longitudine` | `float8` (Decimale) | Coordinata geografica (longitudine) | `7.6607` |

### Tabella `eventi`

| Campo | Tipo (Supabase) | Descrizione | Esempio |
| :--- | :--- | :--- | :--- |
| `id` | `int8` (Intero) | Chiave primaria univoca dell'evento | `1` |
| `titolo` | `text` | Titolo dell'appuntamento | `"Lettere in movimento"` |
| `data` | `text` | Giorno dell'evento in formato ISO (`AAAA-MM-GG`) | `"2026-06-12"` |
| `orario` | `text` | Ora di inizio (`HH:MM`) | `"10:00"` |
| `categoria` | `text` | Tipologia di attività (`Incontro`, `Laboratorio`, `Mostra`) | `"Incontro"` |
| `descrizione` | `text` | Breve testo descrittivo dell'evento | `"Come cambia un messaggio quando cambiano le lettere?..."` |
| `immagine` | `text` | Percorso relativo dell'illustrazione associata | `"assets/lettere-in-movimento.svg"` |
| `immagine_alt` | `text` | Testo alternativo per l'accessibilità dell'illustrazione | `"Lettere geometriche disposte su una griglia"` |
| `sede_id` | `int8` (Intero) | Chiave esterna che collega l'evento alla sua sede | `1` |

---

## 3. Chiavi primarie e sicurezza (RLS)
* **Chiavi primarie:** `sedi.id` ed `eventi.id` sono chiavi primarie numeriche (`int8`), univoche e stabili.
* **Regole di accesso:** Su entrambe le tabelle è attiva la **Row Level Security (RLS)** con una policy di sola lettura pubblica (`SELECT` per tutti con condizione `true`) e permesso `GRANT SELECT` al ruolo `anon`. Nessuna operazione di scrittura, modifica o eliminazione è consentita dal sito pubblico.

---

## 4. Relazioni
Tra **`sedi`** ed **`eventi`** esiste una relazione **uno-a-molti (1:N)**:
* Una **Sede** può ospitare zero o più eventi.
* Ogni **Evento** si svolge in una sola sede.
* Il vincolo di chiave esterna (`eventi_sede_id_fkey`) collega **`eventi.sede_id`** a **`sedi.id`**, impedendo l'inserimento di eventi associati a sedi inesistenti.

---

## 5. Quantità
* **Sedi**: 3 record (`id` da 1 a 3).
* **Eventi**: 6 record (`id` da 1 a 6, distribuiti su due giornate).

---

## 6. Gestione e aggiornamento
* **Chi aggiorna i dati:** chi gestisce il progetto (studente/redazione del festival).
* **Come avviene l'aggiornamento:** direttamente dal pannello web di **Supabase (Table Editor)**, modificando o aggiungendo righe nelle tabelle `sedi` ed `eventi`. Le modifiche sono immediatamente visibili sul sito senza dover toccare il codice né effettuare nuovi commit nella repository.

---

## 7. Che cosa mostrano le pagine
* **`programma.html`:** interroga le tabelle `eventi` e `sedi` tramite `supabase-js`, abbina ogni evento al nome della rispettiva sede tramite `sede_id` e genera le schede degli appuntamenti (mostrando «Sede da definire» se una sede non viene trovata).
* **`info.html`:** legge `sedi` ed `eventi` da Supabase per costruire dinamicamente la galleria fotografica (avviando Swiper solo dopo il caricamento delle immagini) e le schede delle tre sedi complete di luogo, indirizzo, link alle indicazioni ed elenco degli appuntamenti ospitati.

---

## Schema Relazionale (ER)

```mermaid
erDiagram
    SEDI ||--o{ EVENTI : "ospita"
    SEDI {
        int8 id PK
        text nome
        text indirizzo
        text luogo
        text immagine
        text immagine_alt
        float8 latitudine
        float8 longitudine
    }
    EVENTI {
        int8 id PK
        text titolo
        text data
        text orario
        text categoria
        text descrizione
        text immagine
        text immagine_alt
        int8 sede_id FK
    }
```

