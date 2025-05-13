## Configuración del entorno (`.env`)

Para crear y utilizar el fichero de variables de entorno (`.env`) que debe ubicarse **en el directorio raíz** del proyecto. A modo de ejemplo, puedes basarte en el siguiente archivo:


### Ejemplo de `.env.example`

```dotenv
# INFLUXDB
INFLUXDB_URL=http://localhost:8086           # URL de InfluxDB
INFLUXDB_TOKEN=your-influxdb-token           # Token de acceso a la API de InfluxDB
INFLUXDB_ORG=smart-campus                    # Organización configurada en InfluxDB
INFLUXDB_BUCKET=messages                     # Bucket
INFLUXDB_USER=admin                          # Usuario para autenticación
INFLUXDB_PASSWORD=admin1234                  # Contraseña del usuario InfluxDB

# MONGODB
MONGO_HOST=localhost                         # Host de MongoDB
MONGO_PORT=27017                             # Puerto de conexión
MONGO_DATABASE=iot                           # Base de datos principal de la aplicación
MONGO_AUTH_DB=admin                          # Base de datos donde residen las credenciales
MONGO_USERNAME=root                          # Usuario de MongoDB
MONGO_PASSWORD=password                      # Contraseña de MongoDB

# MINIO
MINIO_URL=http://localhost:9000              # URL de MinIO
MINIO_ROOT_USER=admin                        # Usuario administrador de MinIO
MINIO_ROOT_PASSWORD=password                 # Contraseña del administrador
MINIO_ACCESS_KEY=vH2NRbGVPGZvGAXlRTO1        # Access key para buckets
MINIO_SECRET_KEY=2NfRgIWu7QLttDETXSzkGpG...  # Secret key para buckets
MINIO_BUCKET=iot                             # Nombre del bucket de almacenamiento

# RABBITMQ
RABBITMQ_HOST=localhost                      # Host del broker RabbitMQ
RABBITMQ_PORT=5672                           # Puerto de RabbitMQ
RABBITMQ_USERNAME=admin                      # Usuario para conexión
RABBITMQ_PASSWORD=password                   # Contraseña para conexión

# EMQX 
MQTT_BROKER_URL=tcp://localhost:1883         # URL de conexión al broker MQTT
MQTT_BROKER_CLIENT_ID=admin                  # Identificador del cliente MQTT
TOPIC_LISTENER=device/messages               # Tópico MQTT para suscribirse

# VÍDEO
VIDEO_DURATION_MINUTES=1                     # Duración máxima en minutos para generación de vídeos

```

> [!NOTE]  
> Este archivo también se encuentra en el directorio raíz del repositorio.
