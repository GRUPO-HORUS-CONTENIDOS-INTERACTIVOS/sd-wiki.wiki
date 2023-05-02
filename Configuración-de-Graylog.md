# Configuraciones de Graylog #
Para la instalación de Graylog y sus configuraciones ir a la documentación oficial.

---

## Configuraciones de Índices##

Se configuraron 4 set de índices y para cada uno de ellos se configuraron 20 índices, con la estrategia de retención de borrado. Además se configuraron un tamaño máximo de los índices según se indica a continuación:

* Keycloak (40 GB)
* Nginx Access (20 GB)
* Nginx Error (40 GB)
* SD (40 GB)

---

## Configuración de Streams ##

Fueron configurados 4 streams y a cada uno de ellos se asignó un set de índices (según su nombre):

* Keycloak
* Nginx Access
* Nginx Error
* SD

---

## Configuración de Pipelines ##

Están configurados 4 Pipelines:

* Keycloak
* Nginx Access Logs
* Nginx Error Logs
* SD Log Classifier

### Pipeline Keycloak ###

Se configuraron dos stages, en el primero existen dos reglas de las cuales al menos una de ellas se debe cumplir:

**Keycloak ERROR Logs Classifier**

```bash
rule "Keycloak ERROR Logs Classifier"
when
    contains(to_string($message.filebeat_log_file_path),"/opt/keycloak/standalone/log/server.log")
then
    let message_field = to_string($message.message);
    let keycloak = grok (pattern: "%{DATE} %{TIME} %{LOGLEVEL:level} \\[%{GREEDYDATA:origin}\\] \\(%{GREEDYDATA:thread}\\)", value: message_field, only_named_captures: true);
    set_fields(keycloak);
end
```

**Keycloak WARN Logs Classifier**

```bash
rule "Keycloak WARN Logs Classifier"
when
    contains(to_string($message.filebeat_log_file_path),"/opt/keycloak/standalone/log/server.log")
then
    let message_field = to_string($message.message);
    let keycloak = grok (pattern: "%{DATE} %{TIME} %{LOGLEVEL:level}  \\[%{GREEDYDATA:origin}\\] \\(%{GREEDYDATA:thread}\\)", value: message_field, only_named_captures: true);
    set_fields(keycloak);
end
```

En el segundo stage, se configuró para aplique ninguna o alguna regla si corresponde:

**Keycloak Logs Message**

```bash
rule "Keycloak Logs Message"
when
    contains(to_string($message.filebeat_log_file_path),"/opt/keycloak/standalone/log/server.log") &&
    contains(to_string($message.origin),"org.keycloak.events")
then
    let message_field = to_string($message.message);
    let keycloak = grok (pattern: "%{DATE:UNWANTED} %{TIME:UNWANTED} %{LOGLEVEL:UNWANTED}  \\[%{GREEDYDATA:UNWANTED}\\] \\(%{GREEDYDATA:UNWANTED}\\) %{WORD:UNWANTED}\\=%{WORD:message_type}, %{WORD:UNWANTED}\\=%{WORD:UNWANTED}\\-%{WORD:UNWANTED}, %{WORD:UNWANTED}\\=%{WORD:UNWANTED}\\-%{WORD:UNWANTED}, %{WORD:UNWANTED}\\=%{WORD:UNWANTED}\\-%{WORD:UNWANTED}\\-%{WORD:UNWANTED}\\-%{WORD:UNWANTED}\\-%{WORD:UNWANTED}, %{WORD:UNWANTED}\\=%{IP:UNWANTED}, %{WORD:UNWANTED}\\=%{WORD:error_type}", value: message_field, only_named_captures: true);
    set_fields(keycloak);
end
```

**Keycloak Login Error**

```bash
rule "Keycloak Login Error"
when
    contains(to_string($message.filebeat_log_file_path),"/opt/keycloak/standalone/log/server.log") &&
    contains(to_string($message.origin),"org.keycloak.events")
then
    let message_field = to_string($message.message);
    let keycloak = grok (pattern: "%{DATE:UNWANTED} %{TIME:UNWANTED} %{LOGLEVEL:UNWANTED}  \\[%{GREEDYDATA:UNWANTED}\\] \\(%{GREEDYDATA:UNWANTED}\\) %{WORD:UNWANTED}\\=%{WORD:message_type}, %{WORD:UNWANTED}\\=%{WORD:UNWANTED}\\-%{WORD:UNWANTED}, %{WORD:UNWANTED}\\=%{WORD:UNWANTED}\\-%{WORD:UNWANTED}, %{WORD:UNWANTED}\\=%{WORD:UNWANTED}, %{WORD:UNWANTED}\\=%{IP:UNWANTED}, %{WORD:UNWANTED}\\=%{WORD:error_type}", value: message_field, only_named_captures: true);
    set_fields(keycloak);
end
```


### Pipeline Nginx Access Logs ###

Para el pipeline Nginx Access Logs se configuró una única regla que se aplica únimcamente si realiza el match.

**Nginx Access Logs**

```bash
rule "Nginx Access Logs"
when
    contains(to_string($message.filebeat_event_module),"nginx") &&
    contains(to_string($message.filebeat_fileset_name),"access")
then
    let message_field = to_string($message.message);
    let nginx_access = grok (pattern: "%{IPV4:ip} - %{USERNAME:remote_user} \\[%{HTTPDATE:time_local}\\] \\\"%{DATA:request}\\\" %{INT:status} %{NUMBER:bytes_sent} \\\"%{DATA:http_referer}\\\" \\\"%{DATA:http_user_agent}\\\"", value: message_field, only_named_captures: true);
    set_fields(nginx_access);
end
```

### Pipeline Nginx Error Logs ###

Para el pipeline Nginx Error Logs se configuró una única regla que se aplica únimcamente si realiza el match.

**Nginx Error Logs**

```bash
rule "Nginx Error Logs"
when
    contains(to_string($message.filebeat_event_module),"nginx") &&
    contains(to_string($message.filebeat_fileset_name),"error")
then
    let message_field = to_string($message.message);
    let nginx_error = grok (pattern: "%{DATA:time} \\[%{LOGLEVEL:severity}\\] %{POSINT:pid}#%{NUMBER:thread_id}\\: \\*%{NUMBER:connection_id} %{GREEDYDATA:error_message}, client: %{IP:client}, server: %{GREEDYDATA:server}, request: \\\"(?<httprequest>%{WORD:http_command} %{UNIXPATH:http_file} HTTP/(?<httpversion>[0-9.]*))\\\"(, )?(upstream: \\\"(?<upstream>[^,]*)\\\")?(, )?(host: \\\"(?<host>[^,]*)\\\")?", value: message_field, only_named_captures: true);
    set_fields(nginx_error);
end
```

### Pipeline SD Logs Classifier ###

Para el pipeline SD Logs Classifier se configuró una única regla que se aplica únimcamente si realiza el match.

**SD Log Classifier**

```bash
rule "SD Logs Classifier"
when
    contains(to_string($message.filebeat_log_file_path),"/var/log/spring/spring-app.log")
then
    let message_field = to_string($message.message);
    let sd = grok (pattern: "%{DATESTAMP:UNWANTED} %{LOGLEVEL:level} %{NUMBER:UNWANTED} --- \\[%{GREEDYDATA:UNWANTED}\\] %{GREEDYDATA:UNWANTED}", value: message_field, only_named_captures: true);
    set_fields(sd);
end
```