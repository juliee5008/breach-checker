# 9.1

# HELP log_attempts_total Licznik prób logowania
# TYPE log_attempts_total counter
log_attempts_total{found="true"} 10.0
log_attempts_total{found="false"} 4.0

Po jeszcze kilku probach logowania w grafanie mozna odczytac 12 prób dla found=false i 7 dla found=true

Etykieta found ze względu na bezpieczeństwo i szeregi czasowe Prometheusa; dluzsze teksty powoduja zuzycie procesora i pamięci przez kontener
Licznik po docker compose up -d --build log nie restartuje się tzn. zachowuje swoja wartość, ponieważ prometheus pobral juz wczesniej te wartosci i przechowuje je

# 9.2

Zielone uruchomienie workflow: https://github.com/juliee5008/breach-checker/actions/runs/50171825394

Run docker compose logs log | grep "'hash_prefix': '7c4a8'"
time="2026-12-17T21:40:37Z" level=warning msg="The \"GRAFANA_PASSWORD\" variable is not set. Defaulting to a blank string."
time="2026-12-17T21:40:37Z" level=warning msg="The \"LOG_IMAGE\" variable is not set. Defaulting to a blank string."
log-1  | log: {'time': '2026-12-17T21:40:37+00:00', 'hash_prefix': '7c4a8', 'found': True}

Test dymny sprawdza logi usługi log, ponieważ sam curl na /api/check nie oznacza, że jest połączenie backendu z log

# 9.3

PS C:\Users\Julia\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d 
'@-'
{
  "found": false
}
 czas: 0.044561s

PS C:\Users\Julia\breach-checker> docker compose exec db psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
INSERT 0 1

PS C:\Users\Julia\breach-checker> '{al}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d 
'@-'
{
  "found": false
 czas: 0.009312s
}

PS C:\Users\Julia\breach-checker> docker compose exec redis redis-cli TTL bc45408273d7e1914b741c3407b0b559764f7876
(integer) 222


PS C:\Users\Julia\breach-checker> docker compose exec redis redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
(integer) 1

PS C:\Users\Julia\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d 
'@-'
{
  "found": true
}
 czas: 0.019978s

PS C:\Users\Julia\OneDrive\Pulpit\sem3\Metody wirtualizacji lab\lab7\breach-checker> docker compose stop redis

127.0.0.1 - - [17/Dec/2026 22:03:48] "GET /health HTTP/1.1" 200 -
check: hash=bc454... cache=miss
172.21.0.6 - - [17/Dec/2026 22:03:52] "POST /check HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:03:54] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:03:59] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:04:04] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:04:09] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:04:14] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:04:19] "GET /health HTTP/1.1" 200 -
check: hash=bc454... cache=hit
172.21.0.6 - - [17/Dec/2026 22:04:22] "POST /check HTTP/1.1" 200 -
check: hash=bc454... cache=hit
172.21.0.6 - - [17/Dec/2026 22:04:24] "POST /check HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:04:24] "GET /health HTTP/1.1" 200 -
check: hash=bc454... cache=hit
172.21.0.6 - - [17/Dec/2026 22:04:25] "POST /check HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:04:29] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:04:34] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:04:40] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:04:45] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:04:50] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:04:55] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:05:00] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:05:05] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:05:10] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:05:15] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:05:21] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:05:26] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:05:31] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:05:36] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:05:41] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:05:46] "GET /health HTTP/1.1" 200 -
check: hash=bc454... cache=miss
172.21.0.6 - - [17/Dec/2026 22:05:48] "POST /check HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:05:51] "GET /health HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:05:57] "GET /health HTTP/1.1" 200 -
check: hash=bc454... cache=niedostępny
172.21.0.6 - - [17/Dec/2026 22:06:03] "POST /check HTTP/1.1" 200 -
127.0.0.1 - - [17/Dec/2026 22:06:07] "GET /health HTTP/1.1" 200 -
check: hash=bc454... cache=niedostępny

Najpierw wysłano zapytanie o próbkę której nie było w bazie, zatem w cache zapisala się informacja ze ona nie istnieje. Wpisanie jej do bazy nie zaktualizowało cache, które ma swoje TTL.

Aby to naprawić moznaby zmniejszyc TTL dla próbek, ktorych nie znaleizono w bazie, lub dodac opcje aktualizującą cache przy zapisinie nowego skrotu w bazie

Bez except redis.RedisError, podczas niedziałającego Redisa program byłby nie do użytku, ponieważ zamiast odpytać w takim wypadku bazę wyrzucałby błąd