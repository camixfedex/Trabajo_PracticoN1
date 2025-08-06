## 1. Cifrado y Desencriptado de Información
#### Explicación del Código
Este script utiliza la librería cryptography para implementar el cifrado simétrico con el algoritmo Fernet. Este es un método sencillo y seguro que usa una clave única para cifrar y descifrar la información.
•	Fernet.generate_key(): Crea una clave criptográfica segura.
•	cifrar() y desencriptar(): Usan esta clave para transformar los datos de forma reversible.
•	open("clave.key", "wb"): Guarda la clave en un archivo, lo que es crucial para poder descifrar los datos en el futuro. wb significa "write binary" (escribir en binario), ya que las claves son datos binarios.
El script demuestra el proceso con un simple mensaje de texto y luego lo repite con un archivo, lo que simula cómo se protegería la información sensible.
#### Reflexión Ética
El cifrado es una herramienta fundamental para la privacidad y la seguridad. Su uso ético se centra en proteger la información de terceros no autorizados. Como un candado en una puerta, el cifrado garantiza que solo las personas con la clave puedan acceder a la información. La responsabilidad ética recae en:
•	Proteger la clave: Si la clave se pierde o es robada, la información cifrada es vulnerable o irrecuperable.
•	Usarlo para un buen propósito: Cifrar datos de clientes, historiales médicos o comunicaciones personales es ético. Usarlo para ocultar actividades ilegales o extorsionar a otros es una violación de la ética.
En resumen, el uso de este script es ético si su objetivo es la defensa y protección de la información propia o de terceros con su consentimiento.

## 2. Verificación de Integridad con Hashes
#### Explicación del Código
Este script utiliza el módulo estándar hashlib de Python para calcular un hash criptográfico de un archivo, específicamente con el algoritmo SHA-256.
•	hashlib.sha256(): Inicializa el objeto hash.
•	hash_sha256.update(bloque): Lee el archivo en pequeños bloques (4096 bytes) y los va procesando. Esto es eficiente para archivos grandes, ya que no se carga todo en la memoria.
•	hash_sha256.hexdigest(): Devuelve el hash final en formato hexadecimal.
El código muestra cómo el hash de un archivo cambia drásticamente con la más mínima modificación, lo que demuestra su utilidad para verificar la integridad de los datos.
#### Reflexión Ética
El hashing, por sí mismo, es una herramienta neutra y se utiliza para fines como la verificación de la integridad de archivos descargados o el almacenamiento seguro de contraseñas. Sin embargo, su uso tiene implicaciones éticas:
•	Verificación y confianza: Proporcionar un hash de un archivo permite a un usuario verificar que el archivo que descargó es el original y no ha sido manipulado por un atacante. Esto construye confianza.
•	Protección de contraseñas: Almacenar hashes de contraseñas en lugar de las contraseñas en texto plano es una práctica ética y de seguridad fundamental.
•	Mal uso: Un atacante puede usar un hash para verificar si un archivo malicioso ha sido entregado intacto. La ética se basa en la intención: ¿se está usando para proteger o para dañar?

## 3. Cifrado Asimétrico y Firma Digital
#### Explicación del Código
Este script ilustra el cifrado asimétrico usando el algoritmo RSA. A diferencia del cifrado simétrico, aquí se usan dos claves relacionadas matemáticamente:
•	Clave pública: Se puede compartir. Se usa para cifrar mensajes o verificar firmas.
•	Clave privada: Se mantiene en secreto. Se usa para descifrar mensajes o firmar documentos.
El script realiza dos tareas clave:
1.	Cifrado/Desencriptado: Se cifra un mensaje con la clave pública y solo puede ser descifrado por la clave privada correspondiente.
2.	Firma Digital/Verificación: Se "firma" un mensaje con la clave privada para demostrar la autoría. Cualquiera con la clave pública puede verificar que la firma es auténtica y que el mensaje no ha sido alterado.
#### Reflexión Ética
El cifrado asimétrico es la base de la seguridad en Internet (SSL/TLS, correo electrónico seguro, etc.). Su uso ético se centra en la autenticidad, la no repudiación y la confidencialidad.
•	Autenticidad: Permite verificar la identidad de una persona o servidor, impidiendo la suplantación.
•	No repudiación: Una firma digital evita que alguien niegue haber firmado un documento. Esto es crucial en transacciones legales.
•	Confidencialidad: Garantiza que solo el destinatario previsto puede leer el mensaje.
El uso poco ético podría incluir la creación de firmas digitales falsas o el uso de claves públicas para enviar malware de manera "autenticada".

## 4. Análisis Básico de DNS y WHOIS
#### Explicación del Código
Este script utiliza las librerías dnspython y python-whois para obtener información pública de un dominio.
•	DNS (dnspython): Consulta los servidores DNS para obtener las direcciones IP (A records) y los servidores de nombres (NS records) del dominio.
•	WHOIS (python-whois): Realiza una consulta a las bases de datos públicas de registro de dominios para obtener información sobre el registrante, fechas de creación/expiración y servidores WHOIS.
Esta información es pública y está disponible para cualquiera que la consulte.
#### Reflexión Ética
La información WHOIS y DNS es pública por diseño, pero su uso ético requiere consideración.
•	Uso ético: Investigadores de seguridad, administradores de sistemas y desarrolladores web utilizan esta información para diagnosticar problemas, rastrear abusos o verificar la propiedad de un dominio. Es una herramienta valiosa para la transparencia en la red.
•	Uso no ético: Un atacante podría usar esta información para:
o	Phishing: Identificar al propietario de un dominio para crear ataques de ingeniería social más convincentes.
o	Footprinting: Mapear la infraestructura de una organización antes de un ataque.
o	Acoso: Obtener información de contacto de personas o empresas para fines maliciosos.

## 5. Escaneo de Red con Scapy
#### Explicación del Código
Este script utiliza la potente librería Scapy para realizar un escaneo ARP en una red local.
•	Ether(): Crea una capa Ethernet con una dirección de destino de broadcast (ff:ff:ff:ff:ff:ff), lo que significa que el paquete se envía a todos los dispositivos de la red.
•	ARP(): Agrega una capa ARP (Protocolo de Resolución de Direcciones) de petición.
•	srp(): Envía los paquetes en la capa 2 (Ethernet) y espera las respuestas.
•	Los dispositivos activos en la red responderán a la petición ARP con su propia dirección MAC y dirección IP.
El script analiza las respuestas para mostrar la dirección IP y la dirección MAC de cada dispositivo activo.
#### Reflexión Ética
Este es un ejemplo claro de una herramienta que es neutra, pero su uso puede ser muy ético o muy poco ético.
•	Uso ético: Un administrador de red puede usar este script para auditar su propia red, identificar dispositivos conectados, verificar configuraciones de red y detectar dispositivos no autorizados. Es una herramienta de defensa y gestión.
•	Uso no ético: Un atacante podría usar el mismo script para mapear la red de una víctima, identificar posibles objetivos y preparar ataques más avanzados.
Por esta razón, la advertencia de "Solo usar en tu red doméstica" es crucial. Usar esta herramienta sin autorización en otras redes es una violación de la privacidad y la seguridad.

## 6. Caja Fuerte Digital
#### Explicación del Código
Este script combina el cifrado Fernet del primer ejercicio con una interfaz de línea de comandos para crear una "caja fuerte digital".
•	Funcionalidades: Permite al usuario ingresar datos, cifrarlos y almacenarlos en un archivo (caja_fuerte.dat). También permite recuperarlos y mostrarlos.
•	Gestión de clave: La clave de cifrado se gestiona de forma transparente para el usuario, guardándose en un archivo separado (caja_fuerte.key).
•	Manejo de errores: El código incluye un bloque try...except para capturar errores de descifrado, lo que ocurre si el archivo está corrupto o si se intenta usar una clave incorrecta.
#### Reflexión Ética
La ética de este script es directa: es una herramienta de protección personal.
•	Uso ético: El propósito principal es dar a los usuarios una forma de proteger sus propios datos sensibles, como notas, contraseñas o documentos. Es una herramienta de defensa personal contra el acceso no autorizado a los datos almacenados en su propio equipo.
•	Mal uso: Si bien es menos probable que se use para fines maliciosos que un escáner de red, podría usarse para ocultar datos de forma malintencionada o para cifrar información robada. La intención del usuario determina la ética de la acción.
El objetivo de este ejercicio es educar sobre el poder del cifrado y la importancia de proteger la información, promoviendo un uso ético y responsable de estas tecnologías.
