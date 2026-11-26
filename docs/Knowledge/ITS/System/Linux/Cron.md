#Linux 

# **Cos'è Cron**
>Cron è un software che permette di eseguire scripts di ogni tipo specificandone l'orario e la directory dello script che vogliamo eseguire.

Questi eventi vengono chiamati cronjobs e vengono eseguiti periodicamente dal **cron daemon**

>Esempio di cronjob:
```bash
10 05 * * * /home/bob/backup.sh
```

>Un cronjob è composto principalmente da 5 campi seguiti dal comando da eseguire:
>- Minuti (10): Specifica il minuto al quale il comando verrà eseguito (per specificare ogni tot minuti mettiamo davanti / es. ogni 5 minuti \*/5)
>- Ore (05): specifica l'ora al quale il comando verrà eseguito
>- Giorno del Mese(\*): specifica il giorno del mese al quale il comando verrà eseguito. Valori da 1 a 31
>- Mese(\*): specifica il mese al quale il comando verrà eseguito. Valori da 1 a 12 oppure abbreviati come jan, feb, ecc...
>- Giorno della settimana(\*): specifica il giorno della settimana al quale il comando verrà eseguito.  Valori da 1(Lunedì) a 7(Domenica) oppure abbreviati come mon, tue, ecc.. 

![[Crontab.png|1486]]

>[!NOTE] Il simbolo * significa che verrà eseguito per tutti i valori possibili

>Ed infine il comando (/home/bob/backup.sh)

---
# **User specific Cronjobs**
>Gli utenti possono avere i propri cronjob specifici

>[!NOTE] Questi cronjob sono salvati dentro la directory `/var/spool/cron/crontabs`

>Per vedere i cronjob di un utente possiamo usare il comando:
```bash
sudo crontab -l -u nome_utente
```

---
# **System-wide Cronjobs**
>Cronjobs che vengono eseguiti per tutto il sistema

>[!NOTE] Questi cronjob sono salvati dentro il file `/etc/crontab`

A differenza degli user specific questi richiedono un ulteriore campo.
RIchiedono di inserire l'utente con cui verrà eseguito il comando

>Inoltre esistono directory di cronjob di sistema specifiche per il periodo per cui vengono ripetuti:
>- `/etc/cron.hourly`: cronjob di sistema che si eseguono una volta ogni ora
>- `/etc/cron.daily`: cronjob di sistema che si eseguono una volta al giorno
>- `/etc/cron.weekly`: cronjob di sistema che si eseguono una volta alla settimana
>- `/etc/cron.montly`: cronjob di sistema che si eseguono una volta al mese
>- `/etc/cron.yearly`: cronjob di sistema che si eseguono una volta all'anno
>- `/etc/cron.d`: custom system cronjobs

---
# **Logs**
>Cron logga l'esecuzione delle task programmate dal cron daemon e provvede a dare anche un timestamp di quando sia stao eseguito.

Su sistemi basati su Debian questi log sono raccolti dentro `/var/log/syslog` assieme ad altri log di sistema.

>Filtrare i log di sistema solamente per i log di cron
```bash
sudo grep cron /var/log/syslog
```

>FIltrare log di cron per errori
```bash
sudo grep cron /var/log/syslog | grep -E 'failed|error|fatal'
```

>Filtrare per utente
```bash
sudo grep cron /var/log/syslog | grep -i 'nomeutente'
```

