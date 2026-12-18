# zad 10.1

PS C:\Users\lab04\jj_cyber\breach-checker> kubectl get pods -w
NAME                        READY   STATUS    RESTARTS      AGE
backend-fd448cb59-5pdkv     0/1     Error     3 (64s ago)   81s
backend-fd448cb59-cvqr2     0/1     Error     3 (68s ago)   82s
db-99dccd974-h4tn8          1/1     Running   0             39m
frontend-58c86c6476-5cws5   1/1     Running   0             39m
log-78b58c4586-n2pw6        1/1     Running   0             39m
redis-64b9d7575c-wjpbb      1/1     Running   0             39m
backend-fd448cb59-cvqr2     0/1     CrashLoopBackOff   3 (52s ago)   91s
backend-fd448cb59-cvqr2     1/1     Running            4 (52s ago)   91s
backend-fd448cb59-cvqr2     0/1     Error              4 (52s ago)   91s
backend-fd448cb59-5pdkv     0/1     CrashLoopBackOff   3 (51s ago)   95s
backend-fd448cb59-5pdkv     1/1     Running            4 (51s ago)   95s
backend-fd448cb59-5pdkv     0/1     Error              4 (52s ago)   96s
backend-fd448cb59-cvqr2     0/1     CrashLoopBackOff   4 (64s ago)   2m35s
backend-fd448cb59-5pdkv     0/1     CrashLoopBackOff   4 (73s ago)   2m48s
backend-fd448cb59-cvqr2     1/1     Running            5 (85s ago)   2m56s
backend-fd448cb59-cvqr2     0/1     Error              5 (85s ago)   2m56s
backend-fd448cb59-5pdkv     1/1     Running            5 (81s ago)   2m56s
backend-fd448cb59-5pdkv     0/1     Error              5 (81s ago)   2m56s
backend-fd448cb59-cvqr2     0/1     CrashLoopBackOff   5 (64s ago)   4m
backend-fd448cb59-5pdkv     0/1     CrashLoopBackOff   5 (71s ago)   4m7s

FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']

PS C:\Users\lab04\jj_cyber\breach-checker> kubectl exec deploy/backend -- id
uid=999(appuser) gid=999(appuser) groups=999(appuser)
PS C:\Users\lab04\jj_cyber\breach-checker> kubectl exec deploy/backend -- touch /etc/test
touch: cannot touch '/etc/test': Read-only file system
command terminated with exit code 1
PS C:\Users\lab04\jj_cyber\breach-checker> kubectl exec deploy/backend -- touch /tmp/test
PS C:\Users\lab04\jj_cyber\breach-checker> kubectl exec deploy/backend -- grep CapEff /proc/1/status
CapEff: 0000000000000000
PS C:\Users\lab04\jj_cyber\breach-checker> kubectl exec deploy/log -- touch /app/test
touch: cannot touch '/app/test': Read-only file system
command terminated with exit code 1

Klucz z docker-compose -> odpowiadające mu pole w manifeście:
security_opt: - no-new-privileges:true --> allowPrivilegeEscalation: false
read_only: true  -> readOnlyRootFilesystem: true
cap_drop: - ALL  -> capabilities: drop: ["ALL"]
tmpfs: - /tmp -> cała sekcja z volumeMounts i volumes


Przy zmianie wzoru Poda najpierw tworzone są nowe pody, i dopiero gdy to się uda (stan Ready) usuwane są stare pody

CapEff: 0000000000000000 oznacza, że procesowi odebrano wszystkie uprawnienia jądra

# 10.2

PS C:\Users\Julia\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":false}

PS C:\Users\Julia\breach-checker> kubectl exec deploy/db -- psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');" 
INSERT 0 1

PS C:\Users\Julia\breach-checker> kubectl exec deploy/redis -- redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
1

PS C:\Users\Julia\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}

PS C:\Users\Julia\breach-checker> kubectl delete pod -l app=db
pod "db-99dccd974-8zmr6" deleted from default namespace

PS C:\Users\Julia\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}

PS C:\Users\Julia\breach-checker> kubectl exec deploy/db -- psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUkubectl exec deploy/db -- psql -U breach -d breachdb -c "SELECT COUNT(*) FROM leaked_hashes;"
 count 
-------
    89
(1 row)

PS C:\Users\Julia\breach-checker> kubectl logs -l app=backend --prefix --tail 5
[pod/backend-69db88c886-4bz2v/backend] [2026-12-18 09:15:13 +0000] [8] [INFO] Booting worker with pid: 8
[pod/backend-69db88c886-4bz2v/backend] check: hash=bc454... cache=miss
[pod/backend-69db88c886-4bz2v/backend] check: hash=bc454... cache=hit
[pod/backend-69db88c886-gcd78/backend] [2026-12-18 09:15:18 +0000] [7] [INFO] Booting w
[pod/backend-69db88c886-gcd78/backend] [2026-12-18 09:15:18 +0000] [8] [INFO] Booting worker with pid: 8
[pod/backend-69db88c886-gcd78/backend] W bazie jest 89 hashy
[pod/backend-69db88c886-gcd78/backend] W bazie jest 89 hashy
[pod/backend-69db88c886-gcd78/backend] check: hash=bc454... cache=miss

PS C:\Users\Julia\breach-checker> kubectl exec deploy/redis -- redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
1

PS C:\Users\Julia\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":false}

Po usunięciu Poda bazy backend nadal odpowiadał true, poniewaz hash byl zapisany w cache. Po usunięciu poda bazy, nowy pod został stworzony od zera na podstawie pliku sql. W przypadku wolumenu pgdata w Compose, samo down i up na kontenerze bazy nie usunełoby zawartości jej tabel (wymagane down -v), przez zapisanie ich w wolumenie

# 10.3

PS C:\Users\Julia\breach-checker> kubectl exec deploy/frontend -- nslookup backend
Server:         10.96.0.10
Address:        10.96.0.10:53
** server can't find backend.cluster.local: NXDOMAIN

Name:   backend.default.svc.cluster.local
Address: 10.97.85.168

** server can't find backend.svc.cluster.local: NXDOMAIN

** server can't find backend.svc.cluster.local: NXDOMAIN

command terminated with exit code 1


[pod/backend-69db88c886-4bz2v/backend] check: hash=bc454... cache=hit
[pod/backend-69db88c886-4bz2v/backend] check: hash=7110e... cache=miss
[pod/backend-69db88c886-g8w5q/backend] check: hash=7e555... cache=miss
[pod/backend-69db88c886-g8w5q/backend] check: hash=7e555... cache=hit
[pod/backend-69db88c886-g8w5q/backend] check: hash=7e555... cache=hit
[pod/backend-69db88c886-gcd78/backend] check: hash=bc454... cache=miss
[pod/backend-69db88c886-gcd78/backend] check: hash=bc454... cache=miss
[pod/backend-69db88c886-gcd78/backend] check: hash=bc454... cache=miss
[pod/backend-69db88c886-gcd78/backend] check: hash=bc454... cache=miss

PS C:\Users\Julia\breach-checker> kubectl apply -f k8s/backend.yaml
deployment.apps/backend configured
service/backend unchanged
PS C:\Users\Julia\breach-checker> kubectl get pods -l app=backend
NAME                       READY   STATUS    RESTARTS   AGE
backend-69db88c886-4bz2v   1/1     Running   0          19m
backend-69db88c886-gcd78   1/1     Running   0          19m

PS C:\Users\Julia\breach-checker> '{al}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d 
'@-'
{"found":true}
 czas: 1.013658s

Tutaj nslookup zwrocił jeden adres IP, w przypadku Compose były to 3. Frontendu nie trzeba było przebudowywać, ponieważ wszystkie repliki backendu znajdują się pod jednym adresem (clusterIp), a rozdzielenie tego ruchu na różne repliki jest dokonywane już tam, po stronie samego klastra. 

Stan pożądany jest opisany w pliku backend.yaml, dlatego po apply zredukowano liczbe backendów do 2, tak jak było zadeklarowane w tym pliku.

W przypadku kubernetesa, po zatrzymaniu usługi log jej adres nie jest usuwany z DNS klastra (w przeciwieństwie do COmpose).; Service ma stały wirtualny adres IP. Wtedy nie ma problemu, gdy backend próbuje otrzyamc odpowiedź z log; service ktory nie ma podów od razu odrzuca prośbę backendu, dzieki czemu backend szybko obsługuje wyjątek. W przyapdku Compose trwało to dłużej, bo backend musiał poradzić sobie z nieistniejącym w DNS adresem log.