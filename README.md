# Estrazione di notizie italiane tramite API

Estrazione notizie italiane

Questo programma scarica le ultime notizie italiane da NewsAPI e le salva in un file CSV.

Elimina le notizie senza titolo.
Rimuove i duplicati.
Salva data e ora dell'estrazione.
Il file contiene: data pubblicazione, fonte, titolo e collegamento alla notizia.
Prima dell'uso è necessario inserire la propria chiave NewsAPI.
L'esecuzione può essere automatizzata ogni giorno.
La versione gratuita di NewsAPI può fornire notizie con ritardo.
Nell'esempio analizzato sono state raccolte 100 notizie da diverse fonti italiane.
Le fonti più presenti erano ANSA, Il Fatto Quotidiano e Tuttomercatoweb.
Lo scopo è creare un archivio ordinato delle notizie italiane più recenti.

[NewsAPI](https://newsapi.org), toglie titoli vuoti e duplicati e le salva in un CSV con data e ora dell'estrazione.

<img width="926" height="495" alt="Output dello script nel terminale" src="https://github.com/user-attachments/assets/301183f3-43bb-47ed-9248-b0d6000c1a98" />

## Avvio

```bash
pip install -r requirements.txt
export NEWSAPI_KEY=la_tua_chiave   # Windows PowerShell: $env:NEWSAPI_KEY="la_tua_chiave"
python estrai_notizie.py
```
