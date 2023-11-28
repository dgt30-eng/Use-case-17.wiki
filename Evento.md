El evento es la parte principal de esta API de ingesta de datos. En este elemento es donde se va a enviar a la plataforma la información del evento generado por cada uno de los dispositivos en tiempo real.

- Method: POST

- URL: {baseUrl}/v1/**events**

- Body:
  
  ```json
  {
    "actionId": "CLI_100",
    "beaconId": "cff92179-dc0a-47da-bd9e-5e9c5b14d251",
    "beaconTypeId": "1",
    "timestamp": "{{$timestamp}}",
    "lon": -3.767109,
    "lat": 41.954368,
    "eventTypeId": "1",
    "hdop": "5" 
  }
  ```