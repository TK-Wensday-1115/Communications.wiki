# Użycie - klient

Serwer komunikacji udostępnia zasób REST, który umożliwia zgłaszanie aktualizacji odczytów. Oczekiwane jest zwyczajne zapytanie HTTP POST pod adres:

    http://{serverAddress}:{port}/sensor/{sensorName}

W treści zapytania powinien znaleźć się obiekt JSON z trzema polami:

- `timestamp` - standardowy uniksowy timestamp, czyli ilość sekund, która upłynęła od 1 stycznia 1970. [Skąd to wziąć?](http://stackoverflow.com/a/24703573/1937994)
- `value` - string z dowolną wartością, bez żadnej walidacji.
- `color` - string z dowolną wartością, bez żadnej walidacji.

Przykładowa treść surowego zapytania:

```
POST http://localhost:8080/sensor/test HTTP/1.1
Host: localhost:8080
Accept: application/json
Content-Type: application/json
Content-Length: 73

{
  "timestamp": 1461145106,
  "value": "str",
  "color": "#00ddff"
}
```
