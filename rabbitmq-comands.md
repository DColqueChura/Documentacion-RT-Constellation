## Comandos para instalar y gestionar RabbitMQ

```bash 
RabbitMQ se instala a nivel del sistema dentro de WSL, así que puedo hacerlo desde cualquier carpeta. Después lo gestiono como servicio y lo administro con las herramientas oficiales rabbitmqctl, rabbitmq-diagnostics y rabbitmq-plugins.
```

Pre-requisito única vez: Seguir los pasos de la [web de RabbitMQ](https://www.rabbitmq.com/docs/install-debian#apt-repositories) para añadir el repositorio oficial actualizado para tu distribución Ubuntu/Debian.

Luego recién instalar RabbitMQ y habilitar el panel de administración, los comandos serían:
```bash
# 1. Instalación
sudo apt update
sudo apt install rabbitmq-server -y --fix-missing

# 2. Asegurar arranque automático y levantar el servicio
sudo systemctl enable rabbitmq-server  # <-- AGREGADO: Para que inicie solo, si reinicias la PC
sudo systemctl start rabbitmq-server
sudo rabbitmq-plugins enable rabbitmq_management

# 3. Configurar un usuario administrador (opcional, pero recomendado para seguridad)
# (Por seguridad, el usuario 'guest' solo funciona desde 'localhost')
sudo rabbitmqctl add_user admin TuPasswordSegura
sudo rabbitmqctl set_user_tags admin administrator
sudo rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"

# 4. Reiniciar para asentar cambios
sudo systemctl restart rabbitmq-server
```

Después, para verificar que todo esté funcionando, se pueden usar estos comandos:
```bash
sudo systemctl status rabbitmq-server
sudo rabbitmqctl status
sudo rabbitmqctl list_queues
sudo rabbitmq-diagnostics ping
```

## Resumen profesional de comandos
### 1) Actualizar índice de paquetes `sudo apt update`

**Qué hace**: refresca la lista de paquetes disponibles en tus repositorios. No instala nada. \
**Cuándo usarlo**: antes de instalar o actualizar software.

### 2) Instalar RabbitMQ `sudo apt install rabbitmq-server -y --fix-missing`

**Qué hace**: instala el servicio rabbitmq-server y sus dependencias desde APT. El bloque final intenta corregir paquetes o dependencias faltantes. \
**Importante**: la documentación oficial recomienda usar los repositorios de Team RabbitMQ para tener versiones modernas, porque los paquetes de los repositorios estándar de Debian/Ubuntu suelen quedar bastante atrasados.

### 3) Iniciar el servicio `sudo systemctl start rabbitmq-server`

**Qué hace**: arranca RabbitMQ. \
**Cuándo usarlo**: después de instalarlo, o si el servicio quedó detenido. La guía oficial incluye como tarea básica gestionar el servicio: iniciarlo, detenerlo y ver su estado.

### 4) Ver el estado `sudo systemctl status rabbitmq-server`

**Qué hace**: te dice si RabbitMQ está corriendo o no. Usarlo cuando sospechas que RabbitMQ se apagó o no quiere encender.\
**Para qué sirve**: confirmar rápido si el broker quedó levantado bien.

### 5) Detener el servicio `sudo systemctl stop rabbitmq-server`

**Qué hace**: apaga RabbitMQ. \
**Útil cuando**: querés reiniciarlo, cambiar configuración o cerrar recursos.

### 6) Reiniciar el servicio `sudo systemctl restart rabbitmq-server`

**Qué hace**: lo detiene y lo vuelve a iniciar. \
**Útil cuando**: cambiaste configuración y querés aplicar cambios.

## Comandos clave de administración

### 7) Ver estado del nodo RabbitMQ `sudo rabbitmqctl status`

**Qué hace**: Diagnóstica MáS DETALLADO del estado del nodo RabbitMQ en Rendimiento\Configuracón \
**Por qué es profesional usarlo**: rabbitmqctl es la herramienta estándar para tareas de gestión general del servicio.

### 8) Listar colas `sudo rabbitmqctl list_queues`

**Qué hace**: muestra las colas existentes. \
**Útil para**: verificar si tu app está creando colas y si están recibiendo mensajes. rabbitmqctl es el CLI principal para tareas operativas.

### 9) Listar conexiones `sudo rabbitmqctl list_connections`

**Qué hace**: muestra clientes conectados al broker. \
**Útil para**: comprobar si tu programa realmente se conectó.

### 10) Diagnóstico rápido `sudo rabbitmq-diagnostics ping`

**Qué hace**: prueba si el nodo responde. \
**Por qué sirve**: rabbitmq-diagnostics es la herramienta oficial para diagnóstico y health checks.

## Plugins y panel web

### 11) Ver plugins `sudo rabbitmq-plugins list`

**Qué hace**: lista plugins instalados y su estado. \
**Sirve para**: saber qué capacidades extra tiene habilitado el broker.

### 12) Habilitar panel web de administración `sudo rabbitmq-plugins enable rabbitmq_management`

**Qué hace**: activa el plugin oficial de administración web. \
**Resultado típico**: después podés entrar al panel HTTP de management. RabbitMQ documenta que los plugins se habilitan con rabbitmq-plugins enable <plugin>.

### 13) Deshabilitar un plugin `sudo rabbitmq-plugins disable rabbitmq_management`

**Qué hace**: desactiva el plugin indicado.

