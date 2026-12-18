# 11.1

Po pierwszym dodaniu limits:
CONTAINER ID   NAME                                                                                    CPU %     MEM USAGE / LIMIT   MEM %     NET I/O   BLOCK I/O     PIDS
k8s_backend_backend-6fd9bd8848-f24fq_default_d3371b87-7166-4519-b2c1-5845e853d0aa_0     0.02%     72.41MiB / 128MiB   56.57%    0B / 0B   0B / 0B       3
k8s_backend_backend-6fd9bd8848-479rn_default_e8b83f15-6e6e-4fa3-aa38-e3b9ab7de755_1     0.02%     70.96MiB / 128MiB   55.44%    0B / 0B   0B / 0B       3
k8s_db_db-5c74bc556c-t88z5_default_2e42d31e-ee15-4a4d-a14a-bbe8a845b392_0               0.02%     19.41MiB / 256MiB   7.58%     0B / 0B   0B / 258kB    6
k8s_redis_redis-5677b44db6-szrqw_default_3dcf0f04-811e-49c1-aa19-1c2b61887024_0         0.31%     6.23MiB / 64MiB     9.74%     0B / 0B   0B / 0B       7
k8s_log_log-86b68bc84b-8cp8j_default_986bfabe-145e-409a-9167-dde341e795f9_0             0.01%     32.14MiB / 64MiB    50.23%    0B / 0B   0B / 0B       2
k8s_frontend_frontend-5f6d8df49c-ldht8_default_b3e5825d-d162-47c6-b633-eba78a29a918_0   0.00%     15.25MiB / 32MiB    47.66%    0B / 0B   0B / 8.19kB   21

Stan podów log z limitem 16Mi:

PS C:\Users\lab04\jj_cyber\breach-checker> kubectl get pods -l app=log -w
NAME                   READY   STATUS    RESTARTS   AGE
log-86b68bc84b-8cp8j   1/1     Running   0          2m32s
log-848fc9bc96-dk2gb   0/1     Pending   0          0s
log-848fc9bc96-dk2gb   0/1     Pending   0          0s
log-848fc9bc96-dk2gb   0/1     ContainerCreating   0          0s
log-848fc9bc96-dk2gb   0/1     ContainerCreating   0          0s
log-848fc9bc96-dk2gb   1/1     Running             0          0s
log-86b68bc84b-8cp8j   1/1     Terminating         0          2m50s
log-86b68bc84b-8cp8j   1/1     Terminating         0          2m50s
log-86b68bc84b-8cp8j   0/1     Completed           0          2m51s
log-848fc9bc96-dk2gb   0/1     OOMKilled           0          1s
log-86b68bc84b-8cp8j   0/1     Completed           0          2m51s
log-86b68bc84b-8cp8j   0/1     Completed           0          2m51s
log-848fc9bc96-dk2gb   1/1     Running             1 (1s ago)   1s
log-848fc9bc96-dk2gb   0/1     OOMKilled           1 (2s ago)   2s
log-848fc9bc96-dk2gb   0/1     CrashLoopBackOff    1 (1s ago)   3s


Sekcja last state:

 Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137

Wynik sprawdzenia hasła: strona działała, hasło było sprawdzane

Requests definiuje,. ile zasobów kontener potrzebuje; scheduler umieszcza pod na węźle ktory ma tyle zasobów
Limits definiuje górna granicę, przekroczenie limitu pamięci kończy się zabiciem procesu przez jądro OOMKilled i restratem kontenera.

Exit code 137 oznacza, że proces został usunięty

W przypadku przekroczenia limitu CPU proces jest spowalniany, ale nie usuwany

Strona padała, ponieważ poprzednia, działająca wersja poda Log nie została jeszcze usunięta (ponieważ nowy nie był gotowy; sonda readiness nie odpowiadała "tak") i obsłguiwała żądania


# 11.2

Liveness:       tcp-socket :5000 delay=0s timeout=1s period=10s #success=1 #failure=3
Readiness:      http-get http://:5000/health delay=0s timeout=3s period=5s #success=1 #failure=3

PS C:\Users\lab04\jj_cyber\breach-checker> kubectl get pods -w
NAME                        READY   STATUS              RESTARTS   AGE
backend-7cd68489d-55vjn     0/1     Running             0          1s
backend-7cd68489d-pqsn4     0/1     Running             0          1s
db-9dbf779cc-fgjlp          0/1     Running             0          1s
frontend-5f6d8df49c-656s4   1/1     Running             0          1s
log-56968cb74d-knwzl        0/1     Running             0          1s
redis-5677b44db6-fmc5s      0/1     ContainerCreating   0          1s
redis-5677b44db6-fmc5s      1/1     Running             0          1s
backend-7cd68489d-pqsn4     0/1     Error               0          2s
backend-7cd68489d-pqsn4     0/1     Running             1 (1s ago)   2s
backend-7cd68489d-pqsn4     0/1     Error               1 (2s ago)   3s
backend-7cd68489d-55vjn     0/1     Error               0            3s
backend-7cd68489d-55vjn     0/1     Running             1 (1s ago)   3s
backend-7cd68489d-pqsn4     0/1     CrashLoopBackOff    1 (2s ago)   4s
backend-7cd68489d-55vjn     0/1     Error               1 (2s ago)   4s
backend-7cd68489d-55vjn     0/1     CrashLoopBackOff    1 (1s ago)   5s
log-56968cb74d-knwzl        1/1     Running             0            6s
db-9dbf779cc-fgjlp          1/1     Running             0            6s
db-9dbf779cc-fgjlp          1/1     Running             0            6s
backend-7cd68489d-pqsn4     0/1     Running             2 (12s ago)   14s
backend-7cd68489d-pqsn4     1/1     Running             2 (12s ago)   14s
backend-7cd68489d-55vjn     0/1     Running             2 (11s ago)   15s
backend-7cd68489d-55vjn     1/1     Running             2 (11s ago)   15s

PS C:\Users\lab04\jj_cyber\breach-checker> kubectl exec deploy/db -- psql -U breach -d breachdb -c "SELECT count(*) FROM leaked_hashes;"
 count
-------
    89
(1 row)

PS C:\Users\lab04\jj_cyber\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":false}

backend był restartowany, ponieważ baza nie była jeszcze gotowa. dopiero po przejściu na Running backend mógł się uruchomic.

PVC zapisany w db.yaml nie przezywa kubectl delete -f k8s/, a razem z nim znika PV (Pod odwołuje sie do PVC a nie dysku). Dwa sposoby ochrony:
- zmiana Reclaim Policy na Retain
- 