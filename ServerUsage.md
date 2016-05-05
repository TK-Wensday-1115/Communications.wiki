# Użycie - serwer

Głównym zadaniem komponentu komunikacji jest umożliwienie przekazywania danych pobranych z sensorów.

Podstawowe założenia:
* serwer REST,
* czujniki wysyłają aktualne pomiary w formacie JSON,
* serwer - odpowiednio zainicjalizowany - po odebraniu pomiaru wywołuje odpowiedni callback.

W celu otrzymywania informacji o wartościach udostępnionych przez sensory, należy zarejestrować callback korzystając z metody klasy `CommunicationsServer.registerCallback()` o sygnaturze przedstawionej poniżej:

```java
void registerCallback(SensorReadingCallback callback)
```

Klasa `SensorReadingCallback` przedstawiona jest poniżej.

```java
public interface SensorReadingCallback {
    void receive(SensorReading reading);
}
```

`SensorReading` zawiera cztery pola dostępne poprzez gettery:

```java
class SensorReading {
    String getSensorName();
    Instant getTimestamp();
    String getValue();
    String getColor();
}
```

Ostatecznie serwer odpowiedzialny za komunikację uruchamiamy za pomocą niżej przedstawionej metody klasy `CommunicationsServer`:

```java
void start(int port)
```

Zgłaszanie odczytów odbywa się poprzez zapytanie POST do serwera na zadanym porcie. Dla przykładu na komputerze lokalnym i porcie 8080 sensor "testowySensor" wysyła żądanie do:

    http://localhost:8080/sensor/testowySensor

Treścią żądania jest obiekt JSON z trzema polami:

```js
{
  "timestamp": 1461145106,
  "value": "trescOdczytu",
  "color": "dowolnyStringKoloru"
}
```

Na skutek tego żądania wszystkie zarejestrowane callbacki zostaną wywołane z obiektem klasy `SensorReading`, który zawiera wartości pól przesłanego JSON-a w bardziej przystępnych formatach i wzbogacone o nazwę sensora.

![Uproszczony diagarm klas](https://github.com/TK-Wensday-1115/Communications/blob/master/misc/diagram_simplified.png)
