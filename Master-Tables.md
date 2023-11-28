These endpoints return information about the types of data that can make up the event.

#### Event Types

- Method: GET

- URL: {baseUrl}/masterTables/v1/**eventTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 2,
          "name": "Dentro de zona de riesgo"
      },
      {
          "id": 3,
          "name": "Salida de zona de riesgo"
      }
  ]
  ```

#### Beacon Types

- Method: GET

- URL: {baseUrl}/masterTables/v1/**beaconTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "App"
      },
      {
          "id": 2,
          "name": "Baliza"
      }
  ]
  ```