---
title: Bestemmiarium · Informativa sulla privacy
---

# Informativa sulla privacy — Bestemmiarium

**Ultima modifica:** 1 maggio 2026
**Titolare:** Rosario (alakazam2005@gmail.com)
**Applicazione:** Bestemmiarium (Android, applicationId `app.bestemmiarium`)

---

## In sintesi

Bestemmiarium **non raccoglie**, **non invia** e **non trasmette** ad alcun
server contenuti audio, frasi generate o dati personali. Tutto avviene
localmente sul dispositivo dell'utente.

## Dati personali trattati

L'applicazione **non tratta dati personali**. Nello specifico, Bestemmiarium
**non raccoglie**:

- nome, e-mail, numero di telefono, identificativi pubblicitari;
- dati di posizione;
- dati biometrici, sanitari o finanziari;
- contatti, calendario, foto, file, audio del microfono;
- log di utilizzo, statistiche, eventi di analytics;
- crash report o telemetria;
- identificativi del dispositivo (Advertising ID, IMEI, MAC, Android ID);
- alcun dato attraverso cookie, SDK di terze parti o tracker pubblicitari.

L'app **non comunica con server gestiti dallo sviluppatore**, né con servizi
di analytics o pubblicità.

## Operazioni che avvengono in rete

L'unica connessione di rete che l'applicazione può effettuare riguarda il
**sistema di pagamento Google Play** per gli acquisti in-app (Google Play
Billing). Tale connessione è gestita interamente dalle librerie Google e
disciplinata dall'informativa privacy di Google. Lo sviluppatore di
Bestemmiarium non riceve dati personali dell'acquirente: riceve unicamente
l'esito anonimo della transazione (acquistato / non acquistato) tramite il
sistema Play Billing.

Riferimenti:

- [Privacy Policy di Google](https://policies.google.com/privacy)
- [Privacy del Play Billing](https://developer.android.com/google/play/billing/security)

## Permessi richiesti dall'app

| Permesso | Motivazione |
|---|---|
| `FOREGROUND_SERVICE` | Necessario per la riproduzione audio in primo piano della versione gratuita. |
| `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Tipo di servizio dichiarato per la riproduzione audio (richiesto da Android 14). |
| `POST_NOTIFICATIONS` | Mostrare la notifica di "in riproduzione" durante l'attività del servizio audio. |
| `com.android.vending.BILLING` | Permesso di sistema per gli acquisti in-app via Google Play. |

L'app **non** richiede permessi sensibili (microfono, fotocamera, contatti,
posizione, archivio, telefonia, sensori, calendario).

## Dati salvati sul dispositivo

Bestemmiarium memorizza localmente, e **solo** sul dispositivo, le seguenti
informazioni:

- preferenze utente (volume, intervallo, voce TTS selezionata, pattern di
  riproduzione, accettazione del disclaimer iniziale);
- stato degli acquisti in-app (tramite l'API EncryptedSharedPreferences di
  AndroidX);
- dizionario di base e pacchetti tematici acquistati (file di risorsa
  dell'applicazione).

Questi dati **non lasciano il dispositivo**. Vengono cancellati alla
disinstallazione dell'app o all'azionamento di "Cancella dati" dalle
impostazioni di sistema.

## Conservazione e cancellazione

Non essendoci raccolta di dati lato server, non esistono dati conservati
dal titolare. Lo stato locale dell'app può essere cancellato in qualsiasi
momento dall'utente tramite:

- *Impostazioni Android → App → Bestemmiarium → Spazio di archiviazione → Cancella dati*;
- disinstallazione dell'app.

## Minori

L'applicazione è destinata esclusivamente a un pubblico **adulto (≥ 18
anni)**. Non è progettata per essere utilizzata da minori e non raccoglie
deliberatamente dati di minori. La classificazione PEGI/IARC ottenuta è
"Mature 17+".

## Sicurezza

I dati locali sensibili (es. stato degli acquisti) sono protetti dall'API
`EncryptedSharedPreferences` di AndroidX, che cifra il file con una chiave
custodita nell'Android Keystore di sistema.

## Modifiche all'informativa

Questa informativa può essere aggiornata. La data dell'ultima modifica è
indicata in cima al documento. La versione corrente è sempre disponibile
all'URL pubblicato dal repository GitHub Pages associato all'applicazione.

## Contatti

Per qualsiasi richiesta relativa alla presente informativa o all'esercizio
dei diritti di cui agli artt. 15-22 del Regolamento UE 2016/679 (GDPR),
l'utente può scrivere a:

> **alakazam2005@gmail.com**

---

*Bestemmiarium · Editio prima · MMXXVI*
