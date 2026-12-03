# Grupo 2 · Servidor de base de datos y servidor de archivos (Samba)

**Integrantes:** Alexander Ruilova, Luis Illescas, Jessica Ortiz
**Materia:** Sistemas Operativos · Semana 8

## 1. Introducción
En una empresa o colegio casi toda la información está guardada en un servidor. Por un lado están los datos ordenados, como clientes, productos o notas, que se guardan en un **servidor de base de datos**. Por otro lado están los documentos y carpetas que todos necesitan abrir, que se guardan en un **servidor de archivos**.

En este informe vemos los dos: **MariaDB** para las bases de datos y **Samba** para compartir carpetas entre Linux y Windows. Son importantes porque permiten tener la información en un solo lugar, ordenada, con permisos y con respaldos.

## 2. Objetivos
- Explicar qué es un servidor de base de datos y cómo se conecta un cliente.
- Conocer los comandos básicos de MariaDB: instalar, asegurar, crear una base, un usuario y dar permisos.
- Explicar qué es SMB, qué es Samba y cómo se comparte una carpeta con Windows.
- Mencionar los riesgos de seguridad y los problemas más comunes de estos servicios.

## 3. ¿Qué es y cómo funciona?

### Servidor de base de datos
Es un programa que guarda información en tablas y la entrega cuando otro equipo la pide. Funciona como una biblioteca: el servidor es la biblioteca, el cliente es el que pide un libro y **SQL** es el idioma con el que se hace el pedido.

**MariaDB y MySQL** son casi iguales. MariaDB nació como una copia libre de MySQL, así que usan el mismo SQL y casi los mismos comandos. Es lo mismo que practicamos en Gestión de Bases de Datos, pero ahora en un servidor.

Cómo se conecta un cliente:
1. El cliente escribe una consulta SQL (por ejemplo `SELECT * FROM productos;`).
2. La consulta viaja por la red hasta el servidor por el **puerto 3306**.
3. El servidor revisa el usuario y la contraseña.
4. Busca los datos y le devuelve el resultado.

### Servidor de archivos (Samba)
Compartir archivos en red es tener una carpeta en un equipo central a la que todos entran desde su computadora.

- **SMB** es el protocolo (el "idioma") que usa Windows para compartir carpetas e impresoras.
- **Samba** es un programa para Linux que habla SMB. Gracias a él, una carpeta de un servidor Linux aparece en Windows como una carpeta de red normal.
- **Alternativas:** NFS (para compartir entre equipos Linux) y SFTP (para pasar archivos cifrados por SSH, puerto 22).

### Esquema

![Diagrama de conexión: cliente con MariaDB y Windows con Samba](imagenes8/diagrama.webp)

```
Cliente  --(consulta SQL, puerto 3306)-->  Servidor MariaDB
PC Windows  --(protocolo SMB)-->  Servidor Linux con Samba  -->  /srv/compartida
```

## 4. Paquetes, comandos y configuración

### MariaDB
| Elemento | Qué hace |
|---|---|
| `sudo apt install mariadb-server` | Instala el servidor MariaDB. |
| `sudo mysql_secure_installation` | Asistente de seguridad: protege la cuenta root, borra usuarios anónimos, bloquea el acceso remoto de root y elimina la base de prueba. |
| `sudo mysql` | Abre la consola de MariaDB para escribir SQL. |
| `CREATE DATABASE` | Crea una base de datos vacía. |
| `CREATE USER` | Crea un usuario con su contraseña. |
| `GRANT` | Le da permisos a un usuario sobre una base. |
| `mysqldump` | Saca una copia de seguridad de una base a un archivo `.sql`. |
| `/etc/mysql/mariadb.conf.d/50-server.cnf` | Archivo de configuración; ahí está `bind-address`, que decide desde dónde se aceptan conexiones. |

### Samba
| Elemento | Qué hace |
|---|---|
| `sudo apt install samba` | Instala Samba. |
| `/etc/samba/smb.conf` | Archivo donde se definen las carpetas compartidas. |
| `sudo smbpasswd -a usuario` | Crea la contraseña de Samba para un usuario que ya existe en Linux. |
| `testparm` | Revisa que `smb.conf` no tenga errores. |
| `sudo systemctl restart smbd` | Reinicia el servicio para aplicar los cambios. |

Ejemplo de carpeta compartida en `smb.conf`:
```
[compartida]
   path = /srv/compartida
   read only = no
   valid users = maria
```
- `[compartida]` es el nombre que se ve en la red.
- `path` es la carpeta real en el servidor.
- `read only = no` permite escribir.
- `valid users` dice quién puede entrar.

## 5. Ejemplo de uso
**Caso:** una tienda pequeña quiere guardar sus productos en una base de datos y además tener una carpeta común para las facturas.

**Parte 1: base de datos**
1. Instalamos MariaDB y lo aseguramos:
   ```
   sudo apt install mariadb-server
   sudo mysql_secure_installation
   ```
2. Entramos a la consola con `sudo mysql`.
3. Creamos la base de datos "tienda" (como comprar un archivador vacío):
   ```sql
   CREATE DATABASE tienda;
   ```
4. Creamos a la empleada Ana con su contraseña:
   ```sql
   CREATE USER 'ana'@'localhost' IDENTIFIED BY 'Clave123';
   ```
5. Le damos permisos solo sobre esa base (la llave de una oficina, no de todo el edificio):
   ```sql
   GRANT ALL PRIVILEGES ON tienda.* TO 'ana'@'localhost';
   FLUSH PRIVILEGES;
   ```
6. Sacamos un respaldo y, si algo se daña, lo restauramos:
   ```
   mysqldump -u root -p tienda > respaldo.sql
   mysql -u root -p tienda < respaldo.sql
   ```

**Parte 2: carpeta compartida**
1. Instalamos Samba con `sudo apt install samba`.
2. Creamos la carpeta `/srv/compartida` y la agregamos en `smb.conf` como en el ejemplo de arriba.
3. Le damos contraseña de Samba a la usuaria: `sudo smbpasswd -a maria`.
4. Revisamos con `testparm` y reiniciamos con `sudo systemctl restart smbd`.
5. Desde Windows, en el Explorador de archivos escribimos `\\192.168.1.10\compartida` y entramos con el usuario y la contraseña de Samba.

## 6. Seguridad y buenas prácticas
- Ejecutar siempre `mysql_secure_installation` después de instalar MariaDB.
- No usar la cuenta root para todo; cada persona o aplicación debe tener su propio usuario.
- Dar solo los permisos necesarios (por ejemplo, solo sobre `tienda.*`).
- No abrir el puerto 3306 a toda la red si no hace falta. Si se abre, usar el firewall para permitir solo ciertos equipos.
- Usar contraseñas fuertes en MariaDB y en Samba.
- En Samba usar `valid users` y no dejar carpetas abiertas a cualquiera.
- Hacer respaldos seguido y guardarlos en otro lugar.

## 7. Problemas comunes y soluciones
| Problema | Solución |
|---|---|
| `Access denied for user` al entrar a MariaDB | Revisar el usuario y la contraseña, y que el usuario tenga permisos (`GRANT`). |
| No se puede conectar a MariaDB desde otra computadora | Cambiar `bind-address`, crear el usuario con `'%'` y abrir el puerto 3306 en el firewall. |
| El usuario no puede hacer nada en la base | Faltó el `GRANT` o el `FLUSH PRIVILEGES`. |
| Samba no arranca después de editar `smb.conf` | Correr `testparm` para ver el error y corregirlo. |
| Windows no deja entrar a la carpeta | Falta crear la contraseña con `smbpasswd -a` o el usuario no está en `valid users`. |
| Se puede ver la carpeta pero no guardar archivos | Poner `read only = no` y revisar los permisos de la carpeta en Linux. |

## 8. Mi aporte personal
**Alexander Ruilova**

Yo me encargué de la parte del **servidor de base de datos con MariaDB** y de armar la presentación del grupo.

**Qué investigué:**
- Qué es un servidor de base de datos y cómo un cliente se conecta a él por el puerto 3306.
- La diferencia entre MariaDB y MySQL. Me sorprendió que son casi lo mismo y que MariaDB salió de MySQL.
- Los pasos para instalarlo y asegurarlo con `mysql_secure_installation`.
- Cómo crear una base de datos, un usuario y darle permisos con `GRANT`.
- Cómo hacer un respaldo con `mysqldump` y cómo restaurarlo.

**Qué aprendí:**
- Que instalar el servidor no es suficiente: recién instalado no es seguro y hay que configurarlo.
- Que no se debe usar root para todo. Es mejor que cada usuario tenga solo los permisos que necesita, como darle la llave de una sola oficina y no de todo el edificio.
- Que crear un usuario no le da permisos automáticamente; hace falta el `GRANT`.
- Que los respaldos son muy importantes, porque si se daña algo sin copia se pierde todo.
- Que lo que vimos en Gestión de Bases de Datos (`CREATE`, `SELECT`, `INSERT`) es lo mismo que se usa en un servidor real.

**Lo que más me costó:** entender el acceso remoto, porque hay que cambiar `bind-address`, crear el usuario con `%` y abrir el puerto en el firewall, y si falta uno de los tres no funciona.

## 9. Conclusiones
- Un servidor de base de datos guarda la información ordenada y los clientes la piden con SQL por el puerto 3306.
- Samba permite que un servidor Linux comparta carpetas con equipos Windows usando SMB.
- Los dos servicios siguen los mismos pasos: instalar, asegurar, configurar y probar.
- La seguridad es lo más importante: usuarios propios, permisos mínimos, contraseñas fuertes y respaldos.

## 10. Referencias
- [MariaDB Knowledge Base](https://mariadb.com/kb)
- [Ubuntu Server: Install and configure MySQL/MariaDB](https://documentation.ubuntu.com/server)
- [Samba Wiki](https://wiki.samba.org)
- [Ubuntu Server: Samba file server](https://documentation.ubuntu.com/server)
- [GitHub Docs: Markdown básico](https://docs.github.com/es/get-started/writing-on-github)
