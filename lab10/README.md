# Lab 10 - Resposta automàtica i Pla de resposta

## Slides

* [Lab10.pdf](./Lab10.pdf)

## Exercicis dirigits

### D0 - Preparació i comprovació de l'entorn

**Pas D0.1**) Crear el directori per aquest laboratori:

```bash
mkdir -p ~/lab10
```

**Pas D0.2**) Actualitzar el repo dels laboratoris:

```bash
cd ~/github-da
git pull
```

**Pas D0.3**) Comprovar que els contenidors Docker de Wazuh estan en marxa:

```bash
cd ~/wazuh-docker/single-node
docker compose ps --format "table {{.Service}}\t{{.RunningFor}}\t{{.Status}}"
```

**Pas D0.4**) Comprovar que l'Agent de Wazuh està en execució:

```bash
sudo /var/ossec/bin/wazuh-control status
```

El resultat hauria d'incloure `wazuh-execd is running...`. És el dimoni que executa les respostes actives a l'Agent.

**Pas D0.5**) Comprovar que aquest agent està actiu al Manager:

```bash
docker compose exec wazuh.manager /var/ossec/bin/agent_control -l
```

**Pas D0.6**) Comprovar que l'Agent envia el log de respostes actives al Manager:

```bash
sudo grep -B2 -A2 active-responses.log /var/ossec/etc/ossec.conf
```

El resultat hauria de ser:

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/ossec/logs/active-responses.log</location>
</localfile>
```

Sense aquest bloc, el bloqueig es fa igualment però al Manager no arriba l'alerta **651** que el confirma.

### D1 - Configurar l'Active Response `firewall-drop`

**Enunciat**: configurar el Manager perquè bloquegi automàticament amb `iptables` la IP d'origen d'un atac de força bruta SSH.

Al Lab 7 vau crear una resposta activa pròpia (`resposta_yara.sh`). Avui fem servir `firewall-drop`, un script que ja ve amb Wazuh i que afegeix una regla `DROP` per a la IP atacant a les cadenes `INPUT` i `FORWARD`.

**Pas D1.1**) Comprovar que la comanda `firewall-drop` ja està definida i que admet *timeout*:

```bash
cd ~/wazuh-docker/single-node
sudo grep -B1 -A3 '<name>firewall-drop</name>' ./volumes/wazuh_etc/ossec.conf
```

El resultat hauria de ser:

```xml
  <command>
    <name>firewall-drop</name>
    <executable>firewall-drop</executable>
    <timeout_allowed>yes</timeout_allowed>
  </command>
```

`timeout_allowed` = **yes** vol dir que la resposta es pot desfer: passat el `timeout`, Wazuh torna a cridar l'script amb l'ordre `delete`.

**Pas D1.2**) Decidir quines regles disparen el bloqueig

Al D3 del Lab 8 vau veure que les regles de força bruta SSH són regles de **freqüència** (8 coincidències en 120 segons des de la mateixa IP). Segons el missatge que arriba, la cadena és diferent:

| Missatge al journald | Regla per intent | Regla de força bruta |
| --- | --- | --- |
| `Failed password for root from ...` | 5760 | **5763** (8 intents) |
| `Invalid user admin from ...` | 5710 | **5712** (8 intents) |
| `Invalid user admin from ...` | 5710 | **100210** (4 intents, la vostra regla de l'A2 del Lab 8) |

**Pas D1.3**) Afegir la resposta activa a l'`ossec.conf` del Manager, just després del bloc `<active-response>` de `yara_linux`:

```bash
sudo nano ./volumes/wazuh_etc/ossec.conf
```

```xml
<active-response>
  <disabled>no</disabled>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5712,5763,100210</rules_id>
  <timeout>120</timeout>
</active-response>
```

* `location` = **local**: s'executa a l'agent que ha generat l'alerta (el de la VM)
* `rules_id`: llista de regles que disparen la resposta
* `timeout`: segons que dura el bloqueig

**Pas D1.4**) Afegir exactament el mateix bloc a la plantilla que es fa servir quan es recrea el contenidor (`docker compose down/up`), tal com es va recomanar al Lab 7:

```bash
sudo nano ./config/wazuh_cluster/wazuh_manager.conf
```

Els dos fitxers han de quedar idèntics:

```bash
sudo diff ./config/wazuh_cluster/wazuh_manager.conf ./volumes/wazuh_etc/ossec.conf && echo "Idèntics"
```

**Pas D1.5**) Validar la configuració:

```bash
docker compose exec wazuh.manager /var/ossec/bin/wazuh-analysisd -t
```

> **Nota**: Aquesta comanda no treu cap resultat per pantalla si la configuració és correcta. Si mostra algun error, cal corregir-lo **abans** de reiniciar el Manager; si no, el Manager no arrencarà.

**Pas D1.6**) Reiniciar el Manager i comprovar que els dimonis estan en marxa:

```bash
docker compose exec wazuh.manager /var/ossec/bin/wazuh-control restart
docker compose exec wazuh.manager /var/ossec/bin/wazuh-control status | grep -E 'analysisd|execd'
```

El resultat hauria de ser:

```text
wazuh-analysisd is running...
wazuh-execd is running...
```

### D2 - Contraexemple: l'atac del Lab 3 no es bloqueja

**Pregunta**: l'script del Lab 3 genera 10 intents fallits. Per què no bloqueja cap IP?

**Pas D2.1**) Executar l'script del Lab 3:

```bash
bash ~/github-da/lab03/lab03_simular_registres_auth.sh
```

**Pas D2.2**) Comprovar que no hi ha cap regla `DROP`:

```bash
sudo iptables -L INPUT -n | grep -E '203.0.113.5|198.51.100.23|192.0.2.44'
```

No hauria d'aparèixer res.

**Pas D2.3**) Comprovar que la detecció sí que funciona, comptant les alertes de cada IP:

```bash
cd ~/wazuh-docker/single-node
docker compose exec -T wazuh.manager cat /var/ossec/logs/alerts/alerts.json \
  | grep -E '"srcip":"(203\.0\.113\.5|198\.51\.100\.23|192\.0\.2\.44)"' \
  | jq -r '"\(.rule.id) \(.data.srcip)"' | sort | uniq -c
```

El resultat hauria de ser:

```text
      1 5715 203.0.113.5
      2 5760 192.0.2.44
      2 5760 198.51.100.23
      6 5760 203.0.113.5
```

> **Nota**: `alerts.json` només conté les alertes del dia (cada nit es rota). Si avui heu executat l'script més d'una vegada, els nombres seran múltiples d'aquests.

**Resolució**: els 10 intents es reparteixen en 6 des de `203.0.113.5`, 2 des de `198.51.100.23` i 2 des de `192.0.2.44`. La regla 5763 necessita **8** intents **des de la mateixa IP** en 120 segons. Cap IP hi arriba, de manera que només hi ha alertes 5760 (i una 5715 per l'`Accepted password` final), cap 5763 i cap resposta activa.

### D3 - Bloqueig automàtic amb `Failed password` (5763)

**Enunciat**: simular 8 intents fallits des d'una mateixa IP i comprovar el bloqueig.

L'script [lab10_simular_bruteforce.sh](lab10_simular_bruteforce.sh) injecta línies `sshd` al journald amb `logger`, com si fossin intents reals. La IP és una adreça de documentació ([RFC 5737](https://www.rfc-editor.org/rfc/rfc5737)) que ningú fa servir, de manera que el bloqueig no afecta cap connexió real.

**Pas D3.1**) Executar l'script amb una IP de demostració:

```bash
bash ~/github-da/lab10/lab10_simular_bruteforce.sh 00 failed 8 203.0.113.99
```

El resultat hauria de ser similar a:

```text
Grup 00 - tipus failed - 8 intents - IP 203.0.113.99
Regles DROP per a 203.0.113.99:
  (cap)
Intent 1/8: sshd: Failed password for root from 203.0.113.99 port 50001 ssh2
...
Intent 8/8: sshd: Failed password for root from 203.0.113.99 port 50008 ssh2
Esperant la resposta activa (màxim 15s)...
Regles DROP per a 203.0.113.99:
DROP       0    --  203.0.113.99         0.0.0.0/0
RESULTAT: IP 203.0.113.99 BLOQUEJADA (Ns després de l'últim intent)
```

> **Nota**: La resposta no és instantània. L'esdeveniment fa el recorregut journald &rarr; Agent &rarr; Manager &rarr; Agent, i això triga un o dos segons.

**Pas D3.2**) Comprovar les dues cadenes d'`iptables`:

```bash
sudo iptables -L INPUT -n | grep 203.0.113.99
sudo iptables -L FORWARD -n | grep 203.0.113.99
```

**Pas D3.3**) Comprovar el log de respostes actives de l'Agent:

```bash
sudo grep 203.0.113.99 /var/ossec/logs/active-responses.log \
  | awk '{ match($0, /"command":"[a-z_]+"/); print $3, substr($0, RSTART+11, RLENGTH-12) }'
```

Cada línia del log comença amb l'script que s'ha executat i continua amb un JSON que inclou l'ordre (`command`). La comanda anterior mostra només aquests dos camps.

El resultat hauria de ser:

```text
active-response/bin/firewall-drop: add
active-response/bin/firewall-drop: check_keys
active-response/bin/firewall-drop: continue
```

* `add`: `wazuh-execd` demana bloquejar la IP
* `check_keys`: l'script pregunta si ja hi ha un bloqueig actiu per aquesta IP
* `continue`: no n'hi ha cap, així que afegeix la regla `DROP`

> **Nota**: Si han passat més de 120 segons des del bloqueig, també apareixerà una línia `delete` (vegeu el D4). Si s'ha executat l'script més d'una vegada amb la mateixa IP, apareixerà un cicle `add` &rarr; `check_keys` &rarr; `continue` &rarr; `delete` per cada execució.

**Pas D3.4**) Comprovar les alertes al Manager:

```bash
cd ~/wazuh-docker/single-node
docker compose exec -T wazuh.manager cat /var/ossec/logs/alerts/alerts.json \
  | grep '203.0.113.99' \
  | jq -c 'select(.rule.id == "5763" or .rule.id == "651") | {ts: .timestamp, id: .rule.id, level: .rule.level, desc: .rule.description}'
```

El resultat hauria de ser similar a:

```text
{"ts":"...","id":"5763","level":10,"desc":"sshd: brute force trying to get access to the system. Authentication failed."}
{"ts":"...","id":"651","level":3,"desc":"Host Blocked by firewall-drop Active Response"}
```

Entre les dues alertes poden aparèixer-ne d'altres que contenen la mateixa IP. Per exemple, la **5402** (`Successful sudo to ROOT executed`) es genera perquè l'script executa `sudo iptables ...` amb la IP a la línia de comandes. Per això el `select` només mostra les dues alertes que interessen.

### D4 - El *timeout* desfà el bloqueig

**Pregunta**: quant de temps passa entre el bloqueig i el desbloqueig? Per què és important que el bloqueig no sigui permanent?

**Pas D4.1**) Esperar 2 minuts des del bloqueig del D3 i tornar a comprovar `iptables`:

```bash
sudo iptables -C INPUT -s 203.0.113.99 -j DROP 2>/dev/null && echo "Bloquejada" || echo "Desbloquejada"
```

**Pas D4.2**) Buscar les entrades `add` i `delete` al log:

```bash
sudo grep 203.0.113.99 /var/ossec/logs/active-responses.log \
  | awk '{ match($0, /"command":"[a-z_]+"/); c = substr($0, RSTART+11, RLENGTH-12); if (c == "add" || c == "delete") print $1, $2, $3, c }'
```

El resultat hauria de ser similar a:

```text
YYYY/MM/DD 19:23:39 active-response/bin/firewall-drop: add
YYYY/MM/DD 19:25:40 active-response/bin/firewall-drop: delete
```

> **Nota**: Si s'ha executat l'script més d'una vegada amb la mateixa IP, apareixerà una parella `add`/`delete` per cada execució. Cal agafar l'última.

**Pas D4.3**) Comprovar les alertes de bloqueig i desbloqueig al Manager:

```bash
cd ~/wazuh-docker/single-node
docker compose exec -T wazuh.manager cat /var/ossec/logs/alerts/alerts.json \
  | grep '203.0.113.99' \
  | jq -c 'select(.rule.id == "651" or .rule.id == "652") | {ts: .timestamp, id: .rule.id, desc: .rule.description}'
```

El resultat hauria de ser similar a:

```text
{"ts":"...T19:00:59.425+0000","id":"651","desc":"Host Blocked by firewall-drop Active Response"}
{"ts":"...T19:02:59.471+0000","id":"652","desc":"Host Unblocked by firewall-drop Active Response"}
```

El `delete` també genera una alerta: la **652**. Com que les dues alertes són a `alerts.json`, totes dues hores són UTC i es poden restar directament.

**Resolució**: la diferència entre les dues hores és de **120 segons** (el `timeout`), amb un o dos segons de marge. Un bloqueig permanent sense revisió humana pot deixar fora un usuari legítim (IP compartida, VPN, NAT). El *timeout* conté l'atac però el fa reversible.

> **Nota**: L'hora de `active-responses.log` és l'hora local de la VM. El camp `timestamp` d'`alerts.json` és UTC (`+0000`). No es poden barrejar sense convertir-les (vegeu la pregunta 6 de l'A3 del Lab 9).

### D5 - Bloqueig amb la regla del Lab 8 (100210)

**Pregunta**: amb `Invalid user`, quina regla dispara el bloqueig? Amb quants intents?

**Pas D5.1**) Executar l'script amb el tipus `invalid` i una altra IP de demostració:

```bash
bash ~/github-da/lab10/lab10_simular_bruteforce.sh 00 invalid 8 203.0.113.98
```

**Pas D5.2**) Comprovar quina regla ha disparat la resposta activa:

```bash
sudo grep 203.0.113.98 /var/ossec/logs/active-responses.log | grep '"command":"add"' \
  | grep -oE '"rule":\{"level":[0-9]+,"description":"[^"]*","id":"[0-9]+"'
```

El resultat hauria de ser:

```text
"rule":{"level":12,"description":"Lab 8: 4 usuaris inexistents en 60 s des de 203.0.113.98","id":"100210"
"rule":{"level":12,"description":"Lab 8: 4 usuaris inexistents en 60 s des de 203.0.113.98","id":"100210"
```

> **Nota**: La descripció de la regla és la que vau escriure a l'A2 del Lab 8, de manera que pot ser diferent.

**Pas D5.3**) Per què hi ha dues línies? Mostrar l'hora i l'ordre de cada entrada del log:

```bash
sudo grep 203.0.113.98 /var/ossec/logs/active-responses.log \
  | awk '{ match($0, /"command":"[a-z_]+"/); print $2, $3, substr($0, RSTART+11, RLENGTH-12) }'
```

El resultat hauria de ser similar a:

```text
19:55:13 active-response/bin/firewall-drop: add
19:55:13 active-response/bin/firewall-drop: check_keys
19:55:13 active-response/bin/firewall-drop: continue
19:55:17 active-response/bin/firewall-drop: add
19:55:17 active-response/bin/firewall-drop: check_keys
19:55:17 active-response/bin/firewall-drop: abort
```

**Resolució**:

* La regla **100210** (nivell 12) de l'A2 del Lab 8 salta al **4t** intent i dispara el bloqueig.
* Com que no té `ignore`, torna a saltar al **8è** intent i envia un segon `add` (4 segons després del primer).
* En el segon `check_keys`, l'script veu que la IP ja està bloquejada i respon `abort`: no afegeix una segona regla `DROP`.
* La 5712 no arriba a saltar mai, perquè els intents 4 i 8 els agafa la 100210. Si la vostra regla 100210 no funciona, el bloqueig el farà la 5712 al 8è intent.

## Exercicis autònoms

Tots els exercicis es fan amb el vostre número de grup amb dos dígits (`01`...`20`). Les IPs són adreces de documentació, així que cap bloqueig us deixarà sense accés a la VM.

> **Important**: Recolliu les evidències (`jq`, `active-responses.log`) el mateix dia que executeu els exercicis: `alerts.json` només conté les alertes del dia i es rota cada nit.

Per extreure les alertes d'una IP:

```bash
cd ~/wazuh-docker/single-node
docker compose exec -T wazuh.manager cat /var/ossec/logs/alerts/alerts.json \
  | grep '<IP>' \
  | jq -c 'select(.rule.id != "5402") | {ts: .timestamp, id: .rule.id, level: .rule.level, desc: .rule.description}'
```

El `select` descarta les alertes 5402 (`Successful sudo to ROOT executed`) que genera el mateix script quan executa `sudo iptables` amb la IP.

### A1. Fitxa tècnica del bloqueig

Executar l'script amb el vostre grup i desar-ne la sortida:

```bash
bash ~/github-da/lab10/lab10_simular_bruteforce.sh <grup> | tee ~/lab10/a1_grup<grup>.txt
```

Esperar que venci el *timeout* (2 minuts) i omplir la taula:

| # | Camp | Valor |
| --- | --- | --- |
| 1 | IP atacant | |
| 2 | ID i nivell de la regla que dispara la resposta | |
| 3 | Nombre d'intents necessaris | |
| 4 | Cadenes d'`iptables` amb la regla `DROP` | |
| 5 | Hora local de l'entrada `add` | |
| 6 | Hora local de l'entrada `delete` | |
| 7 | Diferència `delete` &minus; `add` (segons) | |
| 8 | ID de l'alerta que confirma el bloqueig | |
| 9 | ID de l'alerta que confirma el desbloqueig | |
| 10 | Diferència entre les dues alertes anteriors (segons) | |

Cal lliurar:

* El contingut del fitxer `~/lab10/a1_grupXX.txt`
* Les alertes de la vostra IP extretes amb la comanda `jq`
* Les línies `add` i `delete` del fitxer `active-responses.log`
* La taula anterior

### A2. Experiments amb predicció

Abans d'executar cada experiment, escriure la **predicció** (es bloqueja? quines alertes apareixeran?). Després, executar-lo i omplir les columnes d'observació. On posa `XX`, cal posar el vostre número de grup.

| Experiment | Acció | Bloqueig esperat | Alertes esperades | Alertes observades | Bloqueig observat | Per què? |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | `bash ~/github-da/lab10/lab10_simular_bruteforce.sh XX failed 7 198.51.100.1XX` | | | | | |
| E2 | `bash ~/github-da/lab10/lab10_simular_bruteforce.sh XX invalid 3 198.51.100.2XX` | | | | | |
| E3 | Afegir `<white_list>192.0.2.1XX</white_list>` al bloc `<global>` dels dos fitxers del D1, reiniciar el Manager i executar `bash ~/github-da/lab10/lab10_simular_bruteforce.sh XX failed 8 192.0.2.1XX` | | | | | |

> **Important**: En acabar l'E3, cal treure la línia `<white_list>` dels dos fitxers i tornar a reiniciar el Manager.

**Pregunta**: què demostren els experiments E1 i E2 sobre com podria un atacant evitar el bloqueig?

Cal lliurar:

* La taula completa
* La sortida de l'script de cada experiment
* Les alertes de cada IP extretes amb la comanda `jq`
* La resposta a la pregunta

### A3. Diagnosticar una configuració trencada

Un company ha configurat la resposta activa així. Quan executa l'script `lab10_simular_bruteforce.sh`, que genera 8 intents `Failed password for root` des de `203.0.113.199`, **no es bloqueja res**.

```xml
<global>
  <white_list>127.0.0.1</white_list>
  <white_list>203.0.113.0/24</white_list>
</global>

<command>
  <name>firewall-drop</name>
  <executable>firewall-drop</executable>
  <timeout_allowed>no</timeout_allowed>
</command>

<active-response>
  <disabled>yes</disabled>
  <command>firewall-drop</command>
  <location>server</location>
  <rules_id>5712</rules_id>
  <timeout>120</timeout>
</active-response>
```

Trobar els **5 errors**. Per a cadascun, indicar la línia errònia, la línia corregida i quin efecte té l'error.

| # | Línia errònia | Línia corregida | Efecte |
| --- | --- | --- | --- |
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |

### A4. Pla de resposta a l'incident

A partir de l'incident de l'A1, redactar un pla de resposta breu amb les seccions següents. Cada punt ha de quadrar amb les dades de l'A1.

#### Identificació

* Hora del primer intent (`t0`), de l'alerta de força bruta (`t1`) i de l'entrada `add` (`t2`), totes en **UTC**
* Temps de detecció (`t1` &minus; `t0`) i temps de contenció (`t2` &minus; `t1`) en segons

#### Contenció

* IP bloquejada, regla que ha disparat la resposta, comanda i *timeout*

#### Erradicació

* Comprovar si l'atacant va aconseguir entrar, amb la comanda i el seu resultat:

```bash
sudo journalctl --since today -t sshd | grep 'Accepted' | grep '<IP>'
```

* Conclusió justificada a partir del resultat: cal erradicar alguna cosa o no? Si l'atacant hagués entrat, què caldria revisar o eliminar del sistema?

#### Recuperació

* Què fareu quan venci el *timeout*: deixar caure el bloqueig o fer-lo permanent? Per què?
* Criteri mesurable per tancar l'incident: una condició que es pugui comprovar amb una comanda o una consulta
* Comprovació que el servei SSH continua actiu: `systemctl is-active ssh`

#### Lliçons apreses

* Dues millores, cadascuna amb un responsable i un termini:
  * Una ha de ser un canvi concret a la configuració de Wazuh.
  * L'altra ha de ser una mesura d'enduriment del servei SSH.

## Comandes d'utilitat

* Desbloquejar una IP manualment (si no voleu esperar el *timeout*):

```bash
sudo iptables -D INPUT -s <IP> -j DROP
sudo iptables -D FORWARD -s <IP> -j DROP
```

* Comptar les alertes de força bruta i de bloqueig:

```bash
cd ~/wazuh-docker/single-node
docker compose exec wazuh.manager grep -oE '"id":"(5763|5712|100210|651|652)"' /var/ossec/logs/alerts/alerts.json | sort | uniq -c
```

* Seguir el log de respostes actives en temps real:

```bash
sudo tail -f /var/ossec/logs/active-responses.log
```

## Referències

* [Active Response / How to configure](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/how-to-configure.html)
* [Active Response / Default active response scripts](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/default-active-response-scripts.html)
* [Active Response / Blocking SSH brute-force attack](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/ar-use-cases/blocking-ssh-brute-force.html)
* [Active Response / Additional information](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/additional-information.html)
* [Local configuration (ossec.conf) / active-response](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/active-response.html)
* [NIST SP 800-61r3 - Incident Response Recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
