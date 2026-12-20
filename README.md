# FestiNet

Plataforma web que conecta artistas emergentes con locales y salas de conciertos, para facilitar la búsqueda de actuaciones, la comunicación y la contratación.

> **Proyecto académico.** Trabajo de fin de grado del ciclo de Administración de Sistemas Informáticos en Red (ASIR) en DigitechFP. Las cifras (artistas, locales, eventos, valoración) y los datos de contacto de la web de demostración son ilustrativos: imaginé la plataforma ya en funcionamiento. En un entorno real saldrían de la base de datos.

🔗 **Demo del frontend:** https://canosantanadiana-sketch.github.io/FestiNet/main.html

*GitHub Pages solo sirve páginas estáticas, así que la demo no incluye backend ni base de datos. Todo lo descrito abajo funciona en mi servidor Ubuntu.*

---

## 🎯 Problema que resuelve

Muchos artistas emergentes dependen de contactos personales o redes sociales para conseguir actuaciones, y los locales pequeños tienen dificultades para encontrar artistas que encajen con su programación. FestiNet centraliza a ambos en un único lugar.

## ✨ Funcionalidades

- Registro diferenciado para **artistas** y **locales**, con validación y prevención de duplicados
- Inicio de sesión con **sesiones PHP** y control de acceso por **roles** (artista, local, administrador)
- Publicación de **eventos** (solo locales) y solicitud de participación (solo artistas)
- **Reseñas** y panel con el mejor artista y local
- **Panel de administración** con acceso a Webmin
- Diseño adaptable a móvil y ordenador

## 🛠️ Tecnologías

| Capa | Tecnología |
| --- | --- |
| Sistema operativo | Ubuntu Server |
| Servidor web | Apache |
| Backend | PHP |
| Base de datos | PostgreSQL (tablas, funciones, triggers y procedimientos) |
| Frontend | HTML, CSS y JavaScript |
| Administración | Webmin y MobaXterm (acceso remoto) |
| Seguridad | UFW, bcrypt, HTTPS con certificado autofirmado |
| Contenedores | Docker (prueba con PostgreSQL) |
| Control de versiones | Git y GitHub |

## 🌐 Arquitectura y red

| Dispositivo | Dirección IP |
| --- | --- |
| Router | 192.168.2.1 |
| Servidor Ubuntu (web + base de datos) | 192.168.2.2 |
| Equipo cliente | 192.168.2.3 |

**Servidor:** 4 núcleos, 8 GB de RAM, 50-80 GB de SSD.

Actualmente la web y la base de datos están en el mismo servidor. En una implantación futura se separarían en dos servidores para mejorar la seguridad y el rendimiento.

**Despliegue:** la web se traslada al servidor con `git clone` desde este repositorio, y el esquema de la base de datos se exporta a SQL y se importa con `git pull`.

---

## 🔐 Seguridad

- **Roles y sesiones:** el control de acceso se verifica en el servidor con sesiones PHP.
- **Contraseñas:** cifradas con **bcrypt** (`password_hash()` y `password_verify()`), con validación de complejidad (mínimo 8 caracteres, mayúsculas, minúsculas, números y símbolos).
- **Validaciones:** campos obligatorios, formato de correo, aforo positivo en eventos y puntuación válida en reseñas.
- **Firewall (UFW):** solo están abiertos los puertos 22 (SSH), 80 (HTTP), 443 (HTTPS) y 10000 (Webmin).
- **Copias de seguridad:** copia completa mensual de PostgreSQL y puntos de control cada 4 días, programados con `cron`.
- **HTTPS:** certificado autofirmado para desarrollo. En producción se sustituiría por Let's Encrypt con dominio propio.
- **Docker:** prueba de contenerización de PostgreSQL en un contenedor independiente (`festinet-postgres`).

Valoré también **Argon2id** (más resistente a ataques con GPU y recomendado por NIST), pero elegí bcrypt por su facilidad de integración con PHP. Queda como mejora futura.

## 🧪 Pruebas de seguridad realizadas

| Prueba | Resultado |
| --- | --- |
| Intento de **SQL Injection** en el login | Rechazado: no permite acceder |
| Acceso a `crear_evento.php` **sin sesión** | Mensaje: "Solo los locales pueden crear eventos" |
| **Rol incorrecto** (un local intenta solicitar participación) | Rechazado con aviso |
| **Formularios vacíos** | No se envían; se piden los campos |

## 🧩 Problemas encontrados y cómo los resolví

- **IDs con huecos y claves duplicadas:** por las muchas pruebas de inserción y borrado, las secuencias de PostgreSQL no retrocedían y aparecían huecos en los IDs. Como la base de datos es pequeña, la vacié, reinicié la secuencia y volví a insertar los datos.
- **Fallos de login tras cifrar con bcrypt:** los usuarios de prueba antiguos no cumplían la nueva complejidad de contraseña. Actualicé esas cuentas en la base de datos.

## 🚀 Instalación

1. Clona el repositorio:
   ```bash
   git clone https://github.com/canosantanadiana-sketch/FestiNet.git
   ```
2. Instala los paquetes necesarios:
   ```bash
   sudo apt update
   sudo apt install apache2 php libapache2-mod-php php-pgsql postgresql
   ```
3. Copia los archivos al directorio de Apache:
   ```bash
   sudo cp -r FestiNet/* /var/www/html/
   ```
4. Crea la base de datos e importa el esquema:
   ```bash
   sudo -u postgres createdb festinet
   sudo -u postgres psql festinet < database/festinet.sql
   ```
5. Copia el archivo de configuración de ejemplo y rellena tus datos:
   ```bash
   cp config.example.php config.php
   ```
6. Abre `http://IP_DEL_SERVIDOR` en el navegador.

> ⚠️ No subas nunca `config.php` ni contraseñas a GitHub.

## 🔮 Mejoras futuras

- Sistema de mensajería propio (ahora redirige a correo)
- Venta de entradas para los eventos
- Pagos y contratos digitales
- Cifrado con Argon2id
- Certificado Let's Encrypt con dominio propio
- Separar web y base de datos en servidores distintos y contenerizar el resto de servicios

## 👩‍💻 Autora

**Diana Cano Santana**
Estudiante de ASIR en DigitechFP

[GitHub](https://github.com/canosantanadiana-sketch)