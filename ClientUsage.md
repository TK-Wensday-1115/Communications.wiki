# Użycie - klient

Najprostszym sposobem wysłania aktualizacji z czujnika jest użycie klasy `CommunicationsClient`:

```
String hostName = "localhost";
int port = 8080;
String sensorName = "demoSensor";

CommunicationsClient client = new CommunicationsClient(hostName, port, sensorName);
client.sendUpdate("36.6", "#00ff00");
client.stop();
```

Klient może być ponownie wykorzystywany i zatrzymany metodą `stop()` dopiero na końcu pracy programu.

![Uproszczony diagarm klas klienta](img/client_simplified.png)
