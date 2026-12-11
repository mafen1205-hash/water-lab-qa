# Доказательства HTTP-обменов

## Опыт 1: Граничное значение 4 (Профиль База)
**Запрос:**
POST /api/batch HTTP/1.1
Content-Type: application/json
{"version": 1, "samples": 4, "variant": "base"}

**Ответ:**
HTTP/1.1 422 Unprocessable Entity
{"error":"Число проб вне диапазона"}

---

## Опыт 2: Конфликт версий (Вкладка B)
**Запрос:**
POST /api/batch HTTP/1.1
Content-Type: application/json
{"version": 1, "samples": 1, "variant": "base"}

**Ответ:**
HTTP/1.1 409 Conflict
{"error":"Версия устарела","currentVersion":2}

---

## Опыт 3: Недоступность сервиса (Профиль Transport)
**Запрос:**
POST /api/batch HTTP/1.1
Content-Type: application/json
{"version": 1, "samples": 1, "variant": "transport"}

**Ответ:**
HTTP/1.1 503 Service Unavailable
{"error":"Сервис временно недоступен"}