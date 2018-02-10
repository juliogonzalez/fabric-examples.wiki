¡Hola!

Hoy vamos a conocer un poco Fabric, una librería para python -y también herramienta para línea de comando- que permite administrar múltiples sistemas de forma remota a través de SSH.

# INTRODUCCIÓN
Probablemente os estéis preguntando por qué no usar para esto una herramienta de configuración de sistemas como Puppet, Salt o Ansible, o (si preferís Ruby a Python) por qué no usar capistrano.

La ventaja de Fabric es que no necesita ningún tipo de configuración para funcionar. En el momento en el que lo instalemos, podemos empezar a gestionar cualquier máquina a la que tengamos acceso a través de SSH, bien una a una, o varias (en serie o en paralelo).

Para esta pequeña presentación, he creado un contenedor docker basado en CentOS6, y otro basado en CentOS7 que están ejecutando SSH en los puertos 2020 y 2021 respectivamente.

# INSTALACIÓN

Fabric puede instalarse tanto desde los paquetes de vuestra distribución (si está disponible), como empleando pip.

En mi caso, voy a usar pip, y como véis, no tengo más que ejecutar

`sudo pip install fabric`

Para tenerlo instalado en pocos segundos.

# SINTAXIS

La sintaxis básica de fabric es muy sencilla:

`fab -H <MAQUINA_1><,MAQUINA_2><,MAQUINA_3>...<MAQUINA_N> -- '<COMANDO>'`

Esto permite ejecutar comandos directamente contra una o varias máquinas.

# EJEMPLOS BÁSICOS

Por ejemplo ver la versión de CentOS de los dos contenedores:

`fab -H app-admin@localhost:2020,app-admin@localhost:2021 -- 'cat /etc/redhat-release'`

U obtener las IPs:

`fab -H app-admin@localhost:2020,app-admin@localhost:2021 -- 'ip addr show'`

O, si en lugar de querer las tareas ejecutadas en serie, lo quiero en paralelo (útil cuando tenemos muchas máquinas), usamos el parámetro -P

`fab -P -H app-admin@localhost:2020,app-admin@localhost:2021 -- 'ip addr show eth0'`

(No demasiado útil si lo que queremos es ver información, pero mucho mas útil si deseamos ejecutar acciones).

# TAREAS: INTRODUCCIÓN

No obstante pasar comandos a fabric, no es la forma más eficiente de usarlo, una vez que queremos hacer cosas un poco más complejas.

En ese momento es cuando podemos hacer uso de toda la potencia de python para generar tasks, o tareas, que no son más que funciones python.

Un ejemplo muy básico podemos obtenerlo creando una carpeta

`mkdir test && cd test`

`vim fabfile.py`

En la que vamos a poner un fichero llamado fabfile.py en que símplemente vamos a importar un módulo:

```python
import mistareas
```

Ahora creamos el módulo con un fichero mistareas.py

`vim mistareas.py`

Y en él importamos las funciones task y run de la API de fabric:

```python
from fabric.api import run, task
```

Y creamos nuestra primera tarea:

```python
@task
def primera_tarea():
    run('ip addr show eth0')
```

Guardamos, y la probamos:

`fab -H app-admin@localhost:2020 mistareas.primera_tarea`

# TAREAS: AVANZADO

O también podríamos hacer una función más genérica a la que podamos indicarle de qué dispositivo de red queremos los datos:

`vim mistareas.py`

```python
@task
def segunda_tarea(dev='eth0'):
    run('ip addr show %s' % dev)
```

Los parámetros los indicaremos añadiendo dos puntos tras el nombre de la tarea, y separando con comas si hubiera más de uno:

`fab -H app-admin@localhost:2020 mistareas.segunda_tarea:dev=lo`

También es posible omitir el nombre del parámetro siempre que estemos introduciendo los parámetros en el orden en que la función los espera:

`fab -H app-admin@localhost:2020 mistareas.segunda_tarea:lo`

Por último, es posible que necesitemos ejecutar algunas tareas como super usuario de sistema. Por ejemplo obtener un volcado del fichero /etc/shadow.

`vim mistareas.py`

Importamos una nueva función, sudo:

```python
from fabric.api import run, sudo, task
```

Y añadimos una nueva tarea:

```python
@task
def tercera_tarea():
    sudo('cat /etc/shadow')
```

`fab -H app-admin@localhost:2020 mistareas.tercera_tarea`

Como podéis imaginar, fabric permite muchas más cosas.

Se pueden enviar y recibir ficheros, emplear sudo para ejecutar comandos como otros usuarios (no solo superusuario), ejecutar comandos locales, emplear configuraciones de SSH... y por supuesto acabar combinando todo esto con cualquier otro código en Python.

Por ejemplo, en el pasado usé fabric para configurar rápidamente clusters de varias máquinas que únicamente requerían descargar un paquete con wget, descomprimirlo y ejecutar un programa. Una vez hecho esto, sacaba todos los datos del sistema y los insertaba en una base de datos que luego era usada por una aplicación web para mostrar los clusters activos y sus características.

Como este, hay muchos más ejemplos, pero yo os dejaré algunos más simples en mi repositorio de ejemplos fábric:

https://github.com/juliogonzalez/fabric-examples

Y, obviamente, la documentación de fabric (aunque es para la versión para python2, la versión para python3 es compatible con esta casi al 100%):

http://www.fabfile.org/

Deseo que este pequeño video os haya resultado útil como introducción, y os animo a que experimentéis para realizar, inicialmente, vuestras tareas rutinarias y -en el futuro- otras mucho más avanzadas.

¡Hasta pronto!

