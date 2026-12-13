# 01-NOTIFICACIONES-MASIVAS-SPRING-CLOUD-CONFIG

Configuracion centralizada (Spring Cloud Config) del
[sistema de notificaciones masivas con Spring Cloud](https://github.com/Rincon10/01-NOTIFICACIONES-MASIVAS-SPRING-CLOUD).

| Archivo | Perfil | Uso |
|---|---|---|
| `notification-service-dev.properties` | `dev` | Pruebas locales y benchmark (Mailpit) |
| `notification-service-prod.properties` | `prod` | Despliegue en la nube |

## Proveedor de correo

`notification.mail.provider` (variable `MAIL_PROVIDER`) selecciona el adaptador:

- `smtp` (por defecto): cualquier servidor SMTP. Para pruebas masivas se usa
  [Mailpit](https://mailpit.axllent.org/), que captura los correos sin entregarlos.
- `sns`: Amazon SNS, implementacion original del MVP.

Las propiedades usan placeholders (`${MAIL_HOST:localhost}`) porque la configuracion
remota tiene prioridad sobre la local: asi las variables de entorno de cada contenedor
(por ejemplo `MAIL_HOST=mailpit` en docker compose o Azure) siguen aplicando.

## Uso sin GitHub (perfil native)

El `config-service` puede leer esta carpeta directamente con `SPRING_PROFILES_ACTIVE=native`.
El `docker-compose.yml` del repositorio principal la monta en `/config-repo` si ambos
repositorios estan clonados lado a lado.
