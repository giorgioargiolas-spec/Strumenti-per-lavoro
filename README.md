# Strumenti per lavoro: dati per Ufficio Sinistri

Repository pubblico con i pacchetti di dati aggiornabili dell'applicazione Ufficio Sinistri.

Ogni pacchetto è in `pacchetti/<releaseId>/` ed è composto da:

- `manifest.json`: elenco dei dati, con dimensione, SHA-256, versione e fonte;
- `manifest.sig`: firma Ed25519 del `manifest.json`;
- i file dei dati indicati nel manifest.

I pacchetti sono immutabili: una correzione produce un nuovo `releaseId`.

Chiave pubblica di verifica (Ed25519, base64): `Gf8AwY/o9Hq3ckyZJhJFsRBW3/Af+DUNjwdYesbmCmc=`

Il pacchetto `prova-2026.12.30` è una prova di funzionamento e contiene una copia dei dati già inclusi nell'applicazione.
