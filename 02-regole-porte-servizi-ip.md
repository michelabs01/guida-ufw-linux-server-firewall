# 🎯 Scheda 02: Gestione Regole, Porte, Servizi e IP (Comandi 11–20)

> Qui entriamo nel cuore operativo di UFW: come aprire solo ciò che serve, limitare l'accesso amministrativo agli IP aziendali fidati, frenare i bot Brute Force e bloccare istantaneamente un attaccante.

---

## 11. `sudo ufw allow 22/tcp` (oppure `allow ssh`) — Aprire SSH in modo esplicito
* **Cosa fa:** consente il traffico in ingresso sulla porta `22` con protocollo **TCP** (evitando di aprire inutilmente anche UDP come farebbe `allow 22` senza `/tcp`).
* **Comando:**
  ```bash
  sudo ufw allow 22/tcp comment 'Accesso SSH amministratori'
  ```
* **Vantaggi:** specificare `/tcp` riduce la superficie d'attacco e aggiungere `comment '...'` rende chiaro a tutti i colleghi il motivo della regola.
* **Diagnostica semplice:** verifica con `sudo ufw status` che la regola riporti `22/tcp ALLOW Anywhere` e il relativo commento.

---

## 12. `sudo ufw allow 80,443/tcp` — Aprire più porte web con un solo comando
* **Cosa fa:** autorizza contemporaneamente le porte **HTTP (`80`)** e **HTTPS (`443`)** TCP per un web server (Nginx, Apache, Caddy) o reverse proxy.
* **Comando:**
  ```bash
  sudo ufw allow 80,443/tcp comment 'Traffico Web HTTP/HTTPS'
  ```
* **Vantaggi:** sintassi compatta e pulita per aprire porte multiple dello stesso protocollo senza ripetere comandi.
* **Diagnostica semplice:** verifica dall'esterno con `curl -I http://<IP_SERVER>` o `nc -zv -w 3 <IP_SERVER> 80 443` che entrambe le porte rispondano.

---

## 13. `sudo ufw app list` e `allow 'Nginx Full'` — Usare i Profili Applicativi integrati
* **Cosa fa:** UFW legge i profili preconfigurati in `/etc/ufw/applications.d/` creati dai pacchetti installati (es. `OpenSSH`, `Nginx Full`, `Apache Secure`) e apre le porte corrispondenti per nome.
* **Comando:**
  ```bash
  sudo ufw app list
  sudo ufw app info 'Nginx Full'
  sudo ufw allow 'Nginx Full'
  ```
* **Vantaggi:** `app info` mostra in anticipo esattamente quali porte e protocolli aprirà il profilo, evitando sorprese.
* **Diagnostica semplice:** se un'applicazione non compare in `app list`, usa sempre il numero di porta esplicito (`porta/protocollo`).

---

## 14. `sudo ufw allow from <IP> to any port 22 proto tcp` — La Regola d'Oro Aziendale (Whitelist IP)
* **Cosa fa:** apre la porta SSH (`22`) **esclusivamente** all'indirizzo IP (o alla subnet) del Bastion Host o della VPN aziendale, rendendola completamente invisibile al resto di Internet.
* **Comando:**
  ```bash
  sudo ufw allow from 203.0.113.10 to any port 22 proto tcp comment 'SSH solo da VPN Aziendale'
  ```
* **Vantaggi:** **standard obbligatorio in produzione/enterprise** — azzera il rumore dei bot automatici nei log `/var/log/auth.log` e protegge da eventuali vulnerabilità zero-day sul demone SSH.
* **Diagnostica semplice:** prima di cancellare la vecchia regola generica `22/tcp Anywhere`, testa la connessione dal tuo IP autorizzato e controlla l'ordine con `sudo ufw status numbered`.

---

## 15. `sudo ufw allow in on eth1 to any port 5432 proto tcp` — Filtrare per Scheda di Rete
* **Cosa fa:** accetta connessioni verso un database (es. PostgreSQL `5432`) **solo** se arrivano dalla scheda di rete interna privata (`eth1`), bloccando qualsiasi tentativo dalla scheda pubblica (`eth0`).
* **Comando:**
  ```bash
  sudo ufw allow in on eth1 to any port 5432 proto tcp comment 'PostgreSQL solo su rete interna'
  ```
* **Vantaggi:** fondamentale nelle architetture multi-tier (Web Server + Database Server) in cloud e data center aziendali.
* **Diagnostica semplice:** verifica prima i nomi esatti delle tue interfacce di rete con `ip -br a` (es. `ens3`, `enp0s3`, `wg0` per WireGuard).

---

## 16. `sudo ufw limit 22/tcp` — Difesa automatica contro attacchi Brute Force
* **Cosa fa:** abilita il **rate-limiting** sulla porta SSH: se lo stesso indirizzo IP tenta **6 o più connessioni in 30 secondi**, UFW blocca temporaneamente i pacchetti successivi da quell'IP.
* **Comando:**
  ```bash
  sudo ufw limit 22/tcp comment 'SSH con Rate-Limiting anti Brute-Force'
  ```
* **Vantaggi:** protezione immediata a costo zero per VPS e Home-Lab esposti su Internet (sostituisce la regola generica `allow 22/tcp`).
* **Diagnostica semplice:** verifica con `sudo ufw status` che l'azione riportata sia **`LIMIT`** invece di `ALLOW`.

---

## 17. `sudo ufw insert 1 deny from <IP_ATTACCANTE>` — Bloccare un attaccante in cima alla lista
* **Cosa fa:** inserisce una regola di blocco **alla posizione #1** (in cima a tutte le altre), scartando in silenzio qualsiasi pacchetto proveniente da un IP malevolo individuato nei log o dal SOC.
* **Comando:**
  ```bash
  sudo ufw insert 1 deny from 198.51.100.77 comment 'Blocco IP malevolo da alert SOC'
  ```
* **Vantaggi:** poiché UFW legge le regole dall'alto verso il basso (*Top-Down*), usare `insert 1` garantisce che l'attaccante venga fermato **prima** di incontrare regole `ALLOW` sulle porte 80/443.
* **Diagnostica semplice:** verifica subito con `sudo ufw status numbered` che la regola sia effettivamente alla riga **`[ 1]`**.

---

## 18. `sudo ufw deny out to <IP_C2>` — Bloccare connessioni in uscita sospette (Egress Filtering)
* **Cosa fa:** impedisce al server di contattare un indirizzo IP esterno (es. un server Comando e Controllo C2 o un repository non autorizzato).
* **Comando:**
  ```bash
  sudo ufw insert 1 deny out to 198.51.100.99 comment 'Blocco traffico uscente verso C2'
  ```
* **Vantaggi:** misura di contenimento immediata durante un incidente di sicurezza (*Containment*) per fermare l'esfiltrazione dati senza spegnere il server.
* **Diagnostica semplice:** testa dal server stesso con `nc -zv -w 2 198.51.100.99 443` — deve restituire `Operation not permitted` o andare in timeout.

---

## 19. `sudo ufw reject from 10.0.0.0/24 to any port 3306` — Rifiuto esplicito nelle reti interne
* **Cosa fa:** a differenza di `deny` (che fa cadere il pacchetto nel vuoto), `reject` risponde immediatamente con un pacchetto ICMP/TCP Reset comunicando che la porta è chiusa.
* **Comando:**
  ```bash
  sudo ufw reject from 10.0.0.0/24 to any port 3306 comment 'Rifiuto esplicito MySQL su LAN'
  ```
* **Vantaggi:** **prassi consigliata nelle reti interne aziendali** perché evita che i microservizi o le app interne restino bloccati per decine di secondi in attesa di risposta (*timeout*).
* **Diagnostica semplice:** usa `deny` verso Internet (per non dare informazioni agli scanner) e `reject` verso le sottoreti interne fidate.

---

## 20. `sudo ufw delete <NUMERO>` — Eliminare una regola in modo chirurgico e sicuro
* **Cosa fa:** rimuove una regola specifica utilizzando il numero mostrato da `sudo ufw status numbered` (oppure riscrivendo la regola preceduta da `delete`).
* **Comando:**
  ```bash
  sudo ufw status numbered
  sudo ufw delete 3
  ```
* **Vantaggi:** elimina esattamente la regola desiderata evitando errori di battitura.
* **Diagnostica semplice:** **Attenzione:** ogni volta che cancelli una regola, UFW **rinumera immediatamente** tutte le regole successive! Rilancia sempre `sudo ufw status numbered` prima di cancellare una seconda regola.

---

[⬅️ Torna alla Scheda 01: Stato e Policy Predefinite](01-comandi-base-stato-policy.md) | [🏠 Indice](README.md) | [Vai alla Scheda 03: Logging, Kernel e Diagnostica ➡️](03-logging-diagnostica-enterprise.md)
