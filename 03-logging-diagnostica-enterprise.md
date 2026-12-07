# 🔍 Scheda 03: Logging, Diagnostica Kernel, Docker e Backup (Comandi 21–30)

> Un firewall senza log e senza diagnostica è cieco. In questa scheda vediamo come attivare i log nel modo giusto, leggere i pacchetti bloccati in tempo reale, verificare ciò che accade davvero nel kernel Linux ed evitare il classico trabocchetto di Docker.

---

## 21. `sudo ufw logging medium` — Attivare il livello di logging ottimale
* **Cosa fa:** imposta il livello di registrazione degli eventi firewall (`off`, `low`, `medium`, `high`, `full`).
* **Comando:**
  ```bash
  sudo ufw logging medium
  ```
* **Vantaggi:** `low` registra solo i pacchetti bloccati dalla policy predefinita; **`medium`** (consigliato in azienda e per audit) registra anche i pacchetti invalidi e le nuove connessioni senza saturare il disco rigido come farebbe `high` o `full`.
* **Diagnostica semplice:** verifica il livello attivo con `sudo ufw status verbose` (alla riga `Logging: on (medium)`).

---

## 22. `sudo tail -f /var/log/ufw.log` — Osservare i blocchi del firewall in tempo reale
* **Cosa fa:** apre il file di log dedicato di UFW e mostra in diretta ogni pacchetto bloccato (`[UFW BLOCK]`) o autorizzato (`[UFW ALLOW]`).
* **Comando:**
  ```bash
  sudo tail -f -n 30 /var/log/ufw.log
  ```
* **Vantaggi:** permette di capire istantaneamente se un'applicazione legittima non funziona perché il firewall le sta bloccando una porta specifica (guarda i campi `SRC=` IP sorgente, `DST=` IP destinazione, `PROTO=` TCP/UDP e `DPT=` porta destinazione).
* **Diagnostica semplice:** se `/var/log/ufw.log` non esiste su una distro minimale, leggi gli stessi eventi nel registro kernel con `sudo dmesg -T | grep -i ufw`.

---

## 23. `grep "[UFW BLOCK]" /var/log/ufw.log` — Isolare gli IP che scansionano il server
* **Cosa fa:** filtra il log del firewall per estrarre i tentativi di connessione bloccati e individuare i principali indirizzi IP che stanno facendo scansione porte (*Port Scanning*).
* **Comando:**
  ```bash
  sudo grep "\[UFW BLOCK\]" /var/log/ufw.log | awk '{for(i=1;i<=NF;i++) if(\(i ~ /^SRC=/) print\)i}' | sort | uniq -c | sort -nr | head -n 10
  ```
* **Vantaggi:** comando da **analista SOC** per ottenere in 1 secondo la Top 10 degli IP più rumorosi/ostili che stanno bussando al server.
* **Diagnostica semplice:** incrocia i primi IP della classifica su *AbuseIPDB* per verificare se sono scanner noti o botnet.

---

## 24. `sudo ufw show added` — Rivedere in formato pulito tutte le regole inserite
* **Cosa fa:** stampa l'elenco esatto dei comandi `ufw` aggiunti dall'amministratore, utile per fare audit rapido o documentare la configurazione del server.
* **Comando:**
  ```bash
  sudo ufw show added
  ```
* **Vantaggi:** a differenza di `ufw status` (che mostra una tabella espansa), `show added` restituisce una lista compatta e leggibile anche quando UFW è momentaneamente disattivato.
* **Diagnostica semplice:** ottimo prima di apportare modifiche importanti per avere a colpo d'occhio la lista delle regole personalizzate.

---

## 25. `sudo ufw show raw` — Verificare le regole reali tradotte nel Kernel (`iptables`)
* **Cosa fa:** mostra le tabelle reali caricate nel kernel Linux (`INPUT`, `OUTPUT`, `FORWARD`, `ufw-before-input`, ecc.) con i **contatori dei pacchetti e dei byte** intercettati da ciascuna regola.
* **Comando:**
  ```bash
  sudo ufw show raw
  ```
* **Vantaggi:** **strumento diagnostico definitivo** — guardando le prime due colonne (`pkts` e `bytes`) puoi vedere matematicamente se una regola sta effettivamente intercettando traffico (`pkts > 0`) oppure se non viene mai raggiunta (`pkts = 0`).
* **Diagnostica semplice:** utile in ambito enterprise per dimostrare durante un audit che una regola di blocco è attiva e sta scartando pacchetti.

---

## 26. `sudo ufw show listening` — Confrontare porte aperte sul server e regole UFW
* **Cosa fa:** elenca tutte le porte attualmente in ascolto sul sistema operativo mostrando accanto a ciascuna la regola UFW che la governa.
* **Comando:**
  ```bash
  sudo ufw show listening
  ```
* **Vantaggi:** rivela a colpo d'occhio se c'è un servizio attivo su `0.0.0.0` (tutte le schede) che non ha una regola dedicata, oppure se hai aperto una porta su UFW su cui non gira più alcun servizio (porta "orfana" da chiudere).
* **Diagnostica semplice:** abbinato a `sudo ss -tulpn`, costituisce il check di hardening perimetrale più efficace.

---

## 27. `sudo ss -tulpn` — Il controllo incrociato obbligatorio sui socket reali
* **Cosa fa:** mostra tutti i demoni TCP/UDP effettivamente in ascolto nel kernel, con l'indirizzo IP di bind (`127.0.0.1` vs `0.0.0.0`) e il PID del processo.
* **Comando:**
  ```bash
  sudo ss -tulpn
  ```
* **Vantaggi:** **attenzione al trabocchetto Docker!** Docker modifica direttamente la catena `FORWARD` di `iptables` bypassando le regole `INPUT` di UFW: se avvii un container con `-p 8080:80`, la porta `8080` sarà esposta su Internet anche se UFW dice `default deny incoming`! Con `ss -tulpn` lo scopri subito.
* **Diagnostica semplice:** per evitare che Docker bypassi UFW, pubblica sempre i container solo su localhost (`-p 127.0.0.1:8080:80`) dietro un reverse proxy (Nginx/Caddy).

---

## 28. `nc -zv -w 3 <IP_SERVER> <PORTE>` — Verificare il firewall dall'esterno
* **Cosa fa:** lancia una scansione TCP mirata da un **secondo computer esterno** verso l'IP pubblico del server per verificare cosa vede davvero un utente o un attaccante.
* **Comando:**
  ```bash
  nc -zv -w 3 203.0.113.50 22 80 443 3306 5432
  ```
* **Vantaggi:** prova sul campo l'efficacia reale delle regole (le porte aperte devono rispondere `succeeded!`, mentre `3306` e `5432` devono andare in `Connection timed out`).
* **Diagnostica semplice:** non testare mai solo da `localhost` (`127.0.0.1`), perché il traffico di loopback segue regole diverse da quello che arriva dalla rete esterna.

---

## 29. `sudo ufw --dry-run ...` — Simulare una regola senza applicarla
* **Cosa fa:** mostra esattamente quali regole `iptables` verrebbero generate dal comando senza modificare la configurazione attiva del server.
* **Comando:**
  ```bash
  sudo ufw --dry-run allow from 10.10.0.0/16 to any port 443 proto tcp
  ```
* **Vantaggi:** permette di verificare la sintassi di regole complesse (subnet CIDR, interfacce, protocolli) su server critici di produzione prima di renderle effettive.
* **Diagnostica semplice:** ottimo negli script di automazione (Ansible/Bash) prima di applicare modifiche su larga scala.

---

## 30. Backup e Ripristino completo delle regole UFW (`/etc/ufw/`)
* **Cosa fa:** UFW salva tutte le sue regole nelle cartelle `/etc/ufw/` (`user.rules` per IPv4 e `user6.rules` per IPv6) e `/lib/ufw/`. Farne un archivio `.tar.gz` garantisce un ripristino istantaneo in caso di errore o migrazione server.
* **Comando:**
  ```bash
  sudo tar -czvf ~/backup-ufw-\$(date +%F).tar.gz /etc/ufw /lib/ufw/user*.rules
  ```
* **Vantaggi:** disaster recovery immediato (basta estrarre l'archivio e lanciare `sudo ufw reload`) e possibilità di replicare lo stesso standard di sicurezza su nuovi server.
* **Diagnostica semplice:** verifica il contenuto del backup con `tar -tzvf ~/backup-ufw-*.tar.gz`.

---

[⬅️ Torna alla Scheda 02: Regole Porte, Servizi e IP](02-regole-porte-servizi-ip.md) | [🏠 Torna all'Indice Principale (README.md)](README.md)
