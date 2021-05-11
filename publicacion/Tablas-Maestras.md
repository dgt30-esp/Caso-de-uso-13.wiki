Estos endpoints devuelven la información sobre los tipos de datos que pueden conformar el evento.

#### Tipos de Baliza

- Method: GET

- URL: {baseUrl}/masterTables/v1/**beaconTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Vehiculo grandes dimensiones"
      }
  ]
  ```

#### Tipos de Dispositivo

- Method: GET

- URL: {baseUrl}/masterTables/v1/**deviceTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Baliza"
      }
  ]
  ```

#### Tipos de Vehículo

- Method: GET

- URL: {baseUrl}/masterTables/v1/**vehicleTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Car"
      }
  ]
  ```
