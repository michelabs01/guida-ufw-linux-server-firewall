# 🛡️ Guida Tecnica a UFW su Linux Server: Regole d'Oro, Hardening e 30 Comandi CLI

> **Obiettivo del Manuale:** una guida operativa completa su **UFW (*Uncomplicated Firewall*)** per sistemisti, amministratori Linux, analisti SOC e appassionati di Home-Lab. Spiega come configurare un firewall secondo le **migliori prassi aziendali e domestiche**, con **30 comandi CLI commentati** nel dettaglio (sintassi, vantaggi operativi e diagnostica).

![Infografica Regole d'Oro UFW](assets/ufw-regole-oro.png)
*🔍 Suggerimento: clicca sull'infografica qui sopra per aprirla a schermo intero ad alta risoluzione (4500x2940 px) e fare zoom.*

---

## 1. Cos'è UFW e Come Lavora Dietro le Quinte?

**UFW (*Uncomplicated Firewall*)** è l'interfaccia standard su Ubuntu e Debian per gestire il firewall integrato nel kernel Linux (**Netfilter** tramite `iptables` / `nftables`). Scrivere regole grezze in `iptables` può facilmente portare a errori di sintassi; UFW traduce comandi puliti e leggibili in regole di filtro robuste e persistenti al riavvio.

### Flusso di Valutazione dei Pacchetti (Logica Top-Down)

```mermaid
flowchart LR
    PKT[📦 Pacchetto in Ingresso] --> R1{Regola #1\nMatch?}
    R1 -- Sì --> ACT1[✅ ALLOW / ❌ DENY / 🚫 REJECT]
    R1 -- No --> R2{Regola #2\nMatch?}
    R2 -- Sì --> ACT2[✅ ALLOW / ❌ DENY / 🚫 REJECT]
    R2 -- No --> DEF[🛡️ Policy Predefinita\ndefault deny incoming]
```

* **Attenzione all'ordine:** UFW valuta le regole **dall'alto verso il basso** e si ferma **alla prima regola che corrisponde** al pacchetto. Ecco perché una regola `DENY` per bloccare un IP malevolo va sempre inserita **in cima** (`insert 1`), prima di eventuali regole `ALLOW` più generiche!

---

## 2. Le 7 Regole d'Oro per Configurare UFW (Aziende & Home-Lab)

1. **Apri sempre SSH prima di attivare UFW:** se lavori su un server remoto e lanci `sudo ufw enable` prima di aver autorizzato la porta SSH (`22` o porta custom), ti chiuderai fuori istantaneamente.
2. **Applica il Principio del Minimo Privilegio (*Default Deny Incoming*):** blocca tutto il traffico in ingresso per impostazione predefinita e apri solo le porte strettamente indispensabili.
3. **Usa `limit` su SSH (o limita per IP sorgente):** in ambiente Home/VPS usa `ufw limit ssh` per frenare i bot Brute Force; in ambiente **Aziendale** consenti SSH solo dagli IP del Bastion Host o della VPN aziendale.
4. **Distingui `DENY` da `REJECT`:** usa **`DENY`** verso Internet (scarta il pacchetto in silenzio senza rivelare che il server esiste); usa **`REJECT`** nelle reti interne aziendali per restituire subito un errore pulito evitando attese (*timeout*) alle applicazioni.
5. **Non esporre mai database o pannelli admin su `0.0.0.0`:** porte come MySQL (`3306`), PostgreSQL (`5432`), Redis (`6379`) o Docker API devono essere accessibili solo in locale (`127.0.0.1`) o dalla subnet interna/VPN.
6. **Attiva il logging con criterio:** imposta `logging medium` (o `low`) per registrare i pacchetti bloccati senza riempire il disco rigido sotto attacco DDoS.
7. **Verifica sempre con un secondo strumento:** non fidarti solo di ciò che dice `ufw status`; incrocia sempre il risultato con `ss -tulpn` (porte realmente in ascolto) e un test esterno con `nc`.

---

## 🗺️ Mappa dei 30 Comandi CLI (Con Vantaggi e Diagnostica)

I 30 comandi sono organizzati in **3 schede tecniche progressive** (10 comandi per scheda):

1. **[Scheda 01 (Comandi 1–10): Installazione, Stato, Policy Predefinite e Controllo del Servizio](01-comandi-base-stato-policy.md)**
2. **[Scheda 02 (Comandi 11–20): Gestione Regole, Porte, Interfacce, Rate-Limiting e Blocco IP](02-regole-porte-servizi-ip.md)**
3. **[Scheda 03 (Comandi 21–30): Logging, Analisi Kernel, Diagnostica di Rete e Backup Regole](03-logging-diagnostica-enterprise.md)**
