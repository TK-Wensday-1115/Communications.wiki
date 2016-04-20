Głównym zadaniem komponentu komunikacji jest umożliwienie przekazywania danych pobranych z sensorów.

Podstawowe założenia:
* serwer REST,
* czujniki wysyłają aktualne pomiary w formacie JSON,
* serwer - odpowiednio zainicjalizowany - po odebraniu pomiaru wywołuje odpowiedni ‘callback’.

W celu otrzymywania informacji o wartościach udostępnionych przez sensory, należy zarejestrować 'callback' korzystając z metody klasy `CommunicationsServer` przedstawionej poniżej.

```java
void registerCallback(SensorReadingCallback callback)
```
`SensorReadingCallback` przedstawiony jest poniżej.   

```java
public interface SensorReadingCallback {

    void receive(SensorReading reading);

}
```
Ostatecznie serwer odpowiedzialny za komunikację uruchamiamy za pomocą niżej przedstawionej metody klasy `CommunicationsServer`.
```java 
void start(int port)
```

