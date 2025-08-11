# Lavatrice POW - Notifica Fine Ciclo

Questa blueprint per Home Assistant rileva l'avvio e la fine del ciclo della lavatrice usando un sensore POW (potenza in Watt), stima il programma in base alla durata e invia una notifica (WhatsApp, mobile app, ecc.).

## 📦 Funzioni
- Rilevamento avvio e fine tramite soglie di potenza configurabili
- Stima programma in base alla durata
- Notifica personalizzabile con variabili
- Configurabile da interfaccia grafica

## ⚙️ Parametri configurabili
- **Sensore di potenza** (es. `sensor.lavatrice_pow`)
- **Soglia avvio (Watt)**
- **Soglia fine (Watt)**
- **Minuti di stabilità sopra soglia per avvio**
- **Minuti di stabilità sotto soglia per fine**
- **Servizio di notifica** (es. `notify.txtwhatsappgv`)
- **Template messaggio** con variabili:
  - `{programma}`
  - `{durata}`
  - `{ora_start}`
  - `{ora_fine}`

## 📊 Esempio grafico consumi
Per tarare le soglie, osserva il grafico di potenza della lavatrice:
- Picco iniziale → avvio
- Sequenze di picchi → lavaggio/risciacquo/centrifuga
- Ritorno a valori bassi → fine ciclo

*(Inserisci qui screenshot del tuo grafico consumo)*

## 🚀 Installazione
1. Scarica `lavatrice_pow_notify.yaml` nella cartella:
   ```
   config/blueprints/automation/lavatrice/
   ```
2. Riavvia Home Assistant
3. Da **Impostazioni → Automazioni e Scene → Blueprint**, importa e configura la blueprint.

---
👤 Autore: @RazorCopter
