# zad 1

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



CapEff: 0000000000000000 oznacza, że odebrano wszystkie uprawnienia jądra