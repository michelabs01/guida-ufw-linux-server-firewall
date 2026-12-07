# 🧱 Scheda 01: Installazione, Stato e Policy Predefinite (Comandi 1–10)

> Prima di scrivere una singola regola su una porta, ogni amministratore imposta le fondamenta del firewall: verificare che il servizio sia attivo, definire le policy predefinite (*Default Policy*) e garantire che il firewall sopravviva al riavvio del server.

---

## 1. `sudo apt install ufw` — Installare UFW su sistemi minimali
* **Cosa fa:** installa il pacchetto UFW (preinstallato su Ubuntu Desktop/Server, ma spesso assente su container Docker o installazioni minimali Debian).
* **Comando:**
  ```bash
  sudo apt update && sudo apt install -y ufw
  ```
* **Vantaggi:** fornisce un'interfaccia sintetica e sicura sopra Netfilter (`iptables`/`nftables`) senza dover scrivere script complessi a mano.
* **Diagnostica semplice:** verifica che l'eseguibile sia presente e controlla la versione con `ufw --version`.

---

## 2. `sudo ufw status` — Controllo rapido dello stato del firewall
* **Cosa fa:** mostra se il firewall è attivo (`Status: active`) o spento (`Status: inactive`) ed elenca le regole attive in formato sintetico.
* **Comando:**
  ```bash
  sudo ufw status
  ```
* **Vantaggi:** permette un check istantaneo di un secondo appena accedi a un server.
* **Diagnostica semplice:** se restituisce `Status: inactive`, **nessuna regola UFW sta filtrando il traffico** in quel momento, anche se hai già aggiunto regole in precedenza!

---

## 3. `sudo ufw status verbose` — Stato dettagliato con Policy e Logging
* **Cosa fa:** espande il comando precedente mostrando le **policy predefinite** (incoming, outgoing, routed), il livello di logging attivo e le interfacce associate.
* **Comando:**
  ```bash
  sudo ufw status verbose
  ```
* **Vantaggi:** evita l'errore classico di credere che il traffico in ingresso sia bloccato quando in realtà la policy predefinita è stata lasciata su `allow`.
* **Diagnostica semplice:** controlla sempre la riga `Default:` — in un server ben configurato deve leggere `deny (incoming), allow (outgoing), disabled (routed)`.

---

## 4. `sudo ufw status numbered` — Elenco numerato delle regole
* **Cosa fa:** assegna un numero progressivo (`[ 1]`, `[ 2]`, `[ 3]`) a ogni regola attiva, rispettando l'esatto ordine con cui il kernel valuta i pacchetti.
* **Comando:**
  ```bash
  sudo ufw status numbered
  ```
* **Vantaggi:** indispensabile per verificare la priorità delle regole (*Top-Down*) e per cancellare o inserire regole in una posizione precisa senza dover riscrivere l'intera sintassi.
* **Diagnostica semplice:** se una regola `DENY` su un IP si trova **sotto** una regola `ALLOW` sulla stessa porta, quel traffico non verrà mai bloccato!

---

## 5. `sudo ufw default deny incoming` — La Regola d'Oro del traffico in ingresso
* **Cosa fa:** imposta il comportamento predefinito per tutte le connessioni che arrivano dall'esterno verso il server: **blocca tutto** ciò che non è esplicitamente autorizzato.
* **Comando:**
  ```bash
  sudo ufw default deny incoming
  ```
* **Vantaggi:** applica il principio del **Minimo Privilegio**; se un servizio viene avviato per errore sul server, resta comunque irraggiungibile dall'esterno.
* **Diagnostica semplice:** confermalo subito con `sudo ufw status verbose` verificando la presenza di `deny (incoming)`.

---

## 6. `sudo ufw default allow outgoing` — Permettere al server di uscire su Internet
* **Cosa fa:** consente al server di avviare connessioni verso l'esterno (es. scaricare aggiornamenti `apt`, interrogare server DNS o inviare log al SIEM).
* **Comando:**
  ```bash
  sudo ufw default allow outgoing
  ```
* **Vantaggi:** evita di bloccare aggiornamenti di sicurezza e servizi vitali del sistema operativo (nei contesti bancari o ad altissima sicurezza si può restringere con `default deny outgoing` aprendo solo DNS/HTTPS/NTP).
* **Diagnostica semplice:** verifica con `ping -c 2 1.1.1.1` o `sudo apt update` che il server riesca a raggiungere regolarmente l'esterno.

---

## 7. `sudo ufw default deny routed` — Bloccare l'inoltro traffico tra schede (Forwarding)
* **Cosa fa:** impedisce che il server funga da router passando pacchetti da una scheda di rete a un'altra, a meno che non sia configurato esplicitamente come gateway o host VPN/Docker.
* **Comando:**
  ```bash
  sudo ufw default deny routed
  ```
* **Vantaggi:** riduce il rischio di movimento laterale (*Lateral Movement*) se il server ha due interfacce (una pubblica e una interna aziendale).
* **Diagnostica semplice:** controlla con `sudo ufw status verbose` che alla voce `Default:` compaia `deny (routed)` o `disabled (routed)`.

---

## 8. `sudo ufw enable` — Attivare il firewall e renderlo persistente al boot
* **Cosa fa:** attiva immediatamente il filtraggio dei pacchetti e registra il servizio systemd affinché si avvii automaticamente a ogni riavvio del server.
* **Comando:**
  ```bash
  sudo ufw enable
  ```
* **Vantaggi:** protezione immediata e persistente anche dopo riavvii o aggiornamenti del kernel.
* **Diagnostica semplice:** **Regola d'Oro:** apri sempre prima SSH (`sudo ufw allow ssh`), poi lancia `enable` e verifica subito da un **secondo terminale** di riuscire ad aprire una nuova connessione SSH prima di chiudere la sessione attuale!

---

## 9. `sudo ufw disable` e `sudo ufw reload` — Ricaricare o sospendere il firewall
* **Cosa fa:** `reload` applica eventuali modifiche fatte a mano nei file di configurazione (`/etc/ufw/`) senza interrompere le connessioni attive; `disable` spegne temporaneamente il firewall (utile solo durante un troubleshooting d'emergenza).
* **Comando:**
  ```bash
  sudo ufw reload
  ```
* **Vantaggi:** `reload` aggiorna le regole sul kernel in una frazione di secondo senza disconnettere gli utenti collegati via SSH.
* **Diagnostica semplice:** se un'applicazione si blocca e sospetti che sia colpa del firewall, puoi fare un test rapido con `sudo ufw disable` per 10 secondi e riattivarlo subito con `sudo ufw enable`.

---

## 10. `sudo ufw reset` — Ripristino completo alle impostazioni di fabbrica
* **Cosa fa:** disattiva UFW e cancella **tutte** le regole personalizzate, salvando automaticamente un backup dei vecchi file in `/etc/ufw/` con data e ora.
* **Comando:**
  ```bash
  sudo ufw reset
  ```
* **Vantaggi:** permette di ripartire da una configurazione pulita quando erediti un server con decine di regole obsolete e confuse.
* **Diagnostica semplice:** ricorda che dopo `reset` il firewall torna `inactive` — dovrai reimpostare subito `default deny incoming`, `allow ssh` ed `enable`.

---

[⬅️ Torna all'Indice Principale (README.md)](README.md) | [Vai alla Scheda 02: Regole Porte, Servizi e IP ➡️](02-regole-porte-servizi-ip.md)
