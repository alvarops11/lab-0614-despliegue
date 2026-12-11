# CENTRO FP SUPERIOR CAMPUS CÁMARA COMERCIO SEVILLA 

## Despliegue Seguro en Capas con Docker Compose, Proxy Inverso HTTPS y Servidor de Aplicaciones 

Laboratorio - AEE 

### 1. Ficha técnica de la actividad 

|**Parámetro**|**Detalle Especificativo**|
|---|---|
|**Módulo profesional**|0614 Despliegue de Aplicaciones Web|
|**Título de la práctica**|Despliegue seguro en capas con proxy inverso HTTPS y<br>servidor de aplicaciones aislado en Docker Compose|
|**Unidades Didácticas**|UD1 (Implantación de arquitecturas web),<br>UD2 (Administración de servidores web),<br>UD3 (Administración de servidores de aplicaciones) y<br>UD6 (Documentación, sistemas de control de versiones y<br>de integración continua)|
|**Duración estimada**|4 horas (2 sesiones de laboratorio de informática)|
|**Entorno técnico**|Docker Desktop / Docker Engine + Compose v2, Nginx 1.27<br>(Alpine), Node.js 20 (Alpine) + Express, OpenSSL, curl y<br>Git/GitHub|
|**Formato de entrega**|Enlace a repositorio público o compartido en GitHub (con<br>historial de_commits_) y archivo README.md técnico con<br>evidencias verificables|



### 2. Contexto profesional y objetivo 

En el entorno profesional actual, la puesta en producción de microservicios requiere arquitecturas desacopladas, seguras y altamente reproducibles. En esta actividad práctica evaluable, actuarás como técnico de despliegue ( **_DevOps_** / **_SysAdmin Junior_** ) encargado de implementar la infraestructura de producción para un microservicio de diagnóstico empresarial denominado _app.daw.local_ . 

Unión Europea 

SEDE PORVENIR - VIAPOL: C/ Isabela, 1 - 41013 Sevilla SEDE CARTUJA: C/ Leonardo Da Vinci, 7 - 41092 Sevilla 

Página 1 de 21 

El objetivo central es diseñar, orquestar, endurecer y verificar una arquitectura en dos capas independientes mediante Docker Compose: 

- **Capa de Entrada (proxy - Nginx)** . Actúa como el único punto expuesto al exterior a través de los puertos 80 y 443. Sus responsabilidades incluyen forzar la redirección HTTP a HTTPS mediante código de estado 301, terminar las conexiones TLS 1.2/1.3 utilizando un certificado X.509 autofirmado con extensiones SAN, inyectar cabeceras de seguridad HTTP de nivel de producción, estructurar el registro de accesos en formato JSON (listo para ingesta en Grafana Loki o ELK) y redirigir el tráfico dinámico al backend. 

- **Capa de Aplicación (app - Node.js/Express)** . Se encuentra totalmente aislada dentro de una red interna de contenedores ( _backend_net_ con propiedad internal: true). No publica ningún puerto directamente en el host anfitrión. Su ejecución está restringida a un usuario sin privilegios ( _node_ ), incorpora monitorización de salud intrínseca ( _HEALTHCHECK_ ) y confía explícitamente en las cabeceras de proxy propagadas (X-Forwarded-*). 

### 3. Alineación curricular oficial (Resultados de Aprendizaje y Criterios de Evaluación) 

|**Resultado de**<br>**Aprendizaje (RA)**|**Criterios de Evaluación (CE) Incluidos**|
|---|---|
|**RA1**. Implanta<br>arquitecturas web<br>analizando y aplicando<br>criterios de<br>funcionalidad|● Se ha realizado la instalación y configuración<br>básica de tecnologías de virtualización de<br>servidores en la nube y en contenedores.<br>● Se han realizado pruebas de funcionamiento de<br>los servidores web y de aplicaciones, y de<br>tecnologías de virtualización en la nube y en<br>contenedores.<br>● Se han documentado los procesos de instalación y<br>configuración realizados sobre los servidores web,<br>de aplicaciones y sobre tecnologías de<br>virtualización en la nube y en contenedores.|
|**RA2.**Implanta<br>aplicaciones web en<br>servidores web,<br>evaluando y aplicando<br>criterios de<br>configuración para su<br>funcionamiento seguro|● Se han reconocido los parámetros de<br>administración más importantes del servidor web.<br>● Se han creado y configurado sitios virtuales.<br>● Se han obtenido e instalado certificados digitales.<br>● Se han establecido mecanismos para asegurar las<br>comunicaciones entre el cliente y el servidor.<br>_|



Unión Europea 

SEDE PORVENIR - VIAPOL: C/ Isabela, 1 - 41013 Sevilla SEDE CARTUJA: C/ Leonardo Da Vinci, 7 - 41092 Sevilla 

Página 2 de 21 

|**Resultado de**<br>**Aprendizaje (RA)**|**Criterios de Evaluación (CE) Incluidos**|
|---|---|
||● Se ha elaborado documentación relativa a la<br>configuración, administración segura y<br>recomendaciones de uso del servidor.<br>● Se han realizado los ajustes necesarios para la<br>implantación de aplicaciones en el servidor web.<br>● Se han utilizado tecnologías de virtualización en el<br>despliegue de servidores web en la nube y en<br>contenedores.<br>● Se han instalado, configurado y utilizado conjuntos<br>de herramientas de gestión de logs, permitiendo su<br>monitorización, consolidación y análisis en tiempo<br>real.|
|**RA3**. Implanta<br>aplicaciones web en<br>servidores de<br>aplicaciones, evaluando<br>y aplicando criterios de<br>configuración para su<br>funcionamiento seguro|● Se ha configurado el servidor de aplicaciones para<br>cooperar con el servidor web.<br>● Se han configurado y activado los mecanismos de<br>seguridad del servidor de aplicaciones.<br>● Se han realizado los ajustes necesarios para el<br>despliegue de aplicaciones sobre el servidor.<br>● Se han realizado pruebas de funcionamiento y<br>rendimiento de la aplicación web desplegada.<br>● Se ha elaborado documentación relativa a la<br>administración y recomendaciones de uso del<br>servidor de aplicaciones.<br>● Se han utilizado tecnologías de virtualización en el<br>despliegue de servidores de aplicaciones en la<br>nube y en contenedores.|
|**RA6**. Elabora la<br>documentación de la<br>aplicación web<br>evaluando y<br>seleccionando<br>herramientas|● Se ha instalado, configurado y utilizado un sistema<br>de control de versiones.<br>● Se ha garantizado la accesibilidad y seguridad de<br>la información y código almacenada por el sistema<br>de control de versiones.|



Unión Europea 

SEDE PORVENIR - VIAPOL: C/ Isabela, 1 - 41013 Sevilla SEDE CARTUJA: C/ Leonardo Da Vinci, 7 - 41092 Sevilla 

Página 3 de 21 

### 4. Requisitos técnicos y tareas a realizar 

#### 4.1 Estructura obligatoria del proyecto 

Debes crear en tu entorno local la estructura de archivos y directorios que se indica a continuación: 

None lab-0614-despliegue/ `├──` .gitignore `├──` docker-compose.yml `├──` README.md `├──` app/ `│ ├──` Dockerfile `│ ├──` package.json `│ └──` server.js `├──` nginx/ `│ ├──` certs/ `│ │ ├──` app.daw.local.crt `│ │ └──` app.daw.local.key `│ └──` conf.d/ `│ └──` app.conf `└──` logs/ `└──` nginx/ `└──` app_access.json.log 

Unión Europea SEDE PORVENIR - VIAPOL: C/ Isabela, 1 - 41013 Sevilla SEDE CARTUJA: C/ Leonardo Da Vinci, 7 - 41092 Sevilla 

Página 4 de 21 

#### 4.2 Certificado digital TLS autofirmado con OpenSSL 

Genera localmente las claves criptográficas para el dominio virtual app.daw.local. El certificado debe ser RSA de 2048 bits, con una validez de 365 días y contener la extensión _Subject Alternative Name_ (SAN) necesaria para evitar advertencias de seguridad en navegadores modernos. 

Comando de referencia para la generación: 

Shell openssl req -x509 -nodes -days 365 -newkey rsa:2048 \ -keyout nginx/certs/app.daw.local.key \ -out nginx/certs/app.daw.local.crt \ -subj "/CN=app.daw.local/O=DAW/OU=DAW0614" \ -addext "subjectAltName=DNS:app.daw.local,DNS:localhost,IP:127.0.0.1" 

**Nota crítica de seguridad** . La clave privada _nginx/certs/app.daw.local.key_ bajo ningún concepto debe subirse al repositorio de Git. 

#### 4.3 Servidor de aplicaciones (app/) 

Desarrolla la aplicación en Node.js/Express e implántala mediante su Dockerfile. 

**Código de app/server.js** : 

JavaScript const express = require('express'); const os = require('os'); const app = express(); const PORT = process.env.PORT || 3000; app.set('trust proxy', 1); 

Unión Europea SEDE PORVENIR - VIAPOL: C/ Isabela, 1 - 41013 Sevilla SEDE CARTUJA: C/ Leonardo Da Vinci, 7 - 41092 Sevilla 

Página 5 de 21 

app.get('/api/health', (req, res) => { res.status(200).json({ status: 'UP', timestamp: new Date().toISOString(), uptime: process.uptime() }); }); app.get('/api/info', (req, res) => { res.status(200).json({ modulo: '0614 - Despliegue de Aplicaciones Web', entorno: 'Laboratorio Integrador', hostname: os.hostname(), protocolo_recibido: req.protocol, ip_cliente_propagada: req.ip, headers: { host: req.headers['host'], 'x-forwarded-for': req.headers['x-forwarded-for'] || null, 'x-forwarded-proto': req.headers['x-forwarded-proto'] || null } }); }); app.listen(PORT, () => { 

Unión Europea 

SEDE PORVENIR - VIAPOL: C/ Isabela, 1 - 41013 Sevilla SEDE CARTUJA: C/ Leonardo Da Vinci, 7 - 41092 Sevilla 

Página 6 de 21 

console.log(`Servidor de aplicaciones ejecutándose en puerto ${PORT}`); }); 

##### **Código de app/package.json** : 

JSON { "name": "daw-app-backend", "version": "1.0.0", "description": "Backend de diagnóstico DAW 0614", "main": "server.js", "scripts": { "start": "node server.js" }, "dependencies": { "express": "^4.19.2" } } 

##### **Código de app/Dockerfile** : 

JSON FROM node:20-alpine WORKDIR /usr/src/app COPY package*.json ./ RUN npm install --omit=dev COPY . . 





Página 7 de 21 

USER node EXPOSE 3000 HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \ CMD wget --no-verbose --tries=1 --spider http://localhost:3000/api/health || exit 1 CMD ["node", "server.js"] 

#### 4.4 Proxy inverso seguro y logs estructurados (nginx/conf.d/app.conf) 

Configura Nginx para actuar como término SSL, forzar HTTPS, aplicar cabeceras de protección e inyectar trazas en formato JSON. 

Shell log_format json_structured escape=json '{' '"time":"$time_iso8601",' '"remote_addr":"$remote_addr",' '"request_method":"$request_method",' '"request_uri":"$request_uri",' '"status":$status,' '"body_bytes_sent":$body_bytes_sent,' '"request_time":$request_time,' '"http_referrer":"$http_referer",' '"http_user_agent":"$http_user_agent",' '"upstream_addr":"$upstream_addr",' '"upstream_response_time":"$upstream_response_time",' 





Página 8 de 21 

'"upstream_status":"$upstream_status"' '}'; server { listen 80; server_name app.daw.local; return 301 https://$host$request_uri; } server { listen 443 ssl; http2 on; server_name app.daw.local; ssl_certificate /etc/nginx/certs/app.daw.local.crt; ssl_certificate_key /etc/nginx/certs/app.daw.local.key; ssl_protocols TLSv1.2 TLSv1.3; ssl_ciphers HIGH:!aNULL:!MD5; server_tokens off; 

add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always; 

add_header X-Content-Type-Options "nosniff" always; 





Página 9 de 21 

add_header X-Frame-Options "DENY" always; access_log /var/log/nginx/app_access.json.log json_structured; error_log /var/log/nginx/error.log warn; location / { proxy_pass http://app:3000; proxy_set_header Host $host; proxy_set_header X-Real-IP $remote_addr; proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; proxy_set_header X-Forwarded-Proto $scheme; } } 

4.5 Orquestación y segmentación de red ( _docker-compose.yml_ y _.gitignore_ ) 

Define la orquestación especificando la restricción de aislamiento de la red del backend. 

##### **Código de docker-compose.yml:** 

Shell version: '3.8' networks: frontend_net: driver: bridge 

Unión Europea SEDE PORVENIR - VIAPOL: C/ Isabela, 1 - 41013 Sevilla SEDE CARTUJA: C/ Leonardo Da Vinci, 7 - 41092 Sevilla 

Página 10 de 21 

backend_net: driver: bridge internal: true services: app: build: context: ./app dockerfile: Dockerfile container_name: daw0614_app restart: unless-stopped networks: - backend_net proxy: image: nginx:1.27-alpine container_name: daw0614_proxy restart: unless-stopped ports: - "80:80" - "443:443" volumes: - ./nginx/conf.d:/etc/nginx/conf.d:ro - ./nginx/certs:/etc/nginx/certs:ro 

Unión Europea SEDE PORVENIR - VIAPOL: C/ Isabela, 1 - 41013 Sevilla SEDE CARTUJA: C/ Leonardo Da Vinci, 7 - 41092 Sevilla 

Página 11 de 21 

- ./logs/nginx:/var/log/nginx networks: - frontend_net - backend_net depends_on: app: condition: service_healthy 

##### **Código de .gitignore** : 

None node_modules/ npm-debug.log nginx/certs/*.key logs/nginx/*.log .DS_Store 

#### 5. Protocolo obligatorio de verificación y evidencias 

Para dar por válida la práctica, debes ejecutar los siguientes 6 comandos de verificación desde la máquina anfitriona e incluir el resultado exacto obtenido dentro de la sección correspondiente de tu _README.md_ . 



<!-- Start of picture text -->
Prueba de  Resultado Esperado<br>ID  Comando a Ejecutar<br>Verificación  en la Salida<br>Estado y salud de  docker compose up -d  Contenedor<br>contenedores  --builddocker compose  daw0614_app<br>ps  mostrando estado Up<br>1<br>(healthy). Contenedor<br>daw0614_proxy en Up<br>mapeando únicamente<br><!-- End of picture text -->

Unión Europea 

SEDE PORVENIR - VIAPOL: C/ Isabela, 1 - 41013 Sevilla SEDE CARTUJA: C/ Leonardo Da Vinci, 7 - 41092 Sevilla 

Página 12 de 21 

|**ID**|**Prueba de**<br>**Verificación**|**Comando a Ejecutar**|**Resultado Esperado**<br>**en la Salida**|
|---|---|---|---|
||||0.0.0.0:80 y<br>0.0.0.0:443.|
|**2**|Redirección forzada<br>HTTP -> HTTPS|curl -I --resolve<br>app.daw.local:80:127.0<br>.0.1<br>http://app.daw.local/api<br>/health|Código de respuesta<br>HTTP/1.1 301 Moved<br>Permanently con<br>cabecera Location:<br>https://app.daw.local/a<br>pi/health.|
|**3**|Handshake TLS,<br>certificado y seguridad|curl -kIv --resolve<br>app.daw.local:443:127.<br>0.0.1<br>https://app.daw.local/a<br>pi/health|Negociación exitosa de<br>TLSv1.3 o TLSv1.2,<br>sujeto<br>CN=app.daw.local,<br>respuesta HTTP/2 200,<br>presencia de<br>cabeceras HSTS,<br>nosniff y DENY, y<br>server: nginx sin<br>versión.|
|**4**|Cooperación Proxy -><br>App|curl -ks --resolve<br>app.daw.local:443:127.<br>0.0.1<br>https://app.daw.local/a<br>pi/info|Objeto JSON con<br>"protocolo_recibido":<br>"https" y<br>"x-forwarded-proto":<br>"https", confirmando<br>correcta interpretación<br>del proxy.|
|**5**|Aislamiento de red y<br>usuario sin privilegios|curl -I<br>http://127.0.0.1:3000/a<br>pi/healthdocker exec<br>daw0614_app whoami|La petición a la IP<br>anfitriona devuelve<br>Connection refused<br>(puerto no publicado).<br>El comando whoami<br>dentro del contenedor<br>responde node.|
|**6**|Registros<br>estructurados en JSON|tail -n 5<br>logs/nginx/app_access.<br>json.log|Líneas de log en JSON<br>estricto con campos<br>request_time,<br>upstream_addr, status,|



Unión Europea SEDE PORVENIR - VIAPOL: C/ Isabela, 1 - 41013 Sevilla SEDE CARTUJA: C/ Leonardo Da Vinci, 7 - 41092 Sevilla 

Página 13 de 21 

|**ID**|**Prueba de**<br>**Verificación**|**Comando a Ejecutar**|**Resultado Esperado**<br>**en la Salida**|
|---|---|---|---|
||||etc., perfectamente<br>parseables.|



### 6. Instrucciones de entrega, repositorio GitHub e integridad académica 

1. **Repositorio en GitHub** . Debes crear un repositorio público o privado (con acceso concedido a la cuenta del docente). El historial de commits debe reflejar un desarrollo incremental real (ej. commit 1: estructura inicial, commit 2: dockerfile backend, commit 3: proxy nginx, commit 4: orquestación y evidencias). No se admitirán entregas con un único commit masivo. 

2. **Contenido del README.md** . Debe estructurarse con la siguiente información: 

   - Diagrama textual del flujo de red: Cliente -> HTTPS (443) -> Proxy (Nginx) -> Internal Net -> Backend (Node:3000). 

   - Instrucciones paso a paso para la generación de certificados y despliegue del entorno (docker compose up -d). 

   - Tabla explicativa de las 6 pruebas de verificación adjuntando los fragmentos de texto o capturas resultantes. 

   - Sección de Recomendaciones para Producción Real (sustitución por certificados Let's Encrypt / certbot, gestión de secretos mediante Docker Secrets / Vault y conexión del fichero JSON a Loki o ELK). 

3. **Higiene y Seguridad Git** . Se prohíbe explícitamente subir la clave privada .key, logs o la carpeta node_modules/. El uso de .gitignore es de carácter obligatorio. 

4. **Integridad Académica** . El profesorado podrá requerir de forma aleatoria una defensa oral de 3 minutos o una modificación en vivo del proyecto (ej. añadir una nueva cabecera HTTP o consultar un registro de log específico) para validar la autoría del trabajo entregado. 

### 7. Lista de comprobación previa a la entrega 

Antes de enviar la URL de tu repositorio en Google Classroom, verifica que cumples los 8 puntos clave: 

- Mi repositorio de Git no contiene en ningún _commit_ el archivo _nginx/certs/app.daw.local.key_ . 

Unión Europea S  - L     :     - L s  : - d lla 

Página 14 de 21 

- El servicio app no expone ningún puerto al host en el archivo _docker-compose.yml_ . 

   - La red _backend_net_ posee el parámetro _internal: true_ . 

- <mark>□□</mark> La red _backend_net_ posee el parámetro _internal: true_ . El contenedor de Nginx redirige automáticamente todo el tráfico HTTP (80) a HTTPS (443) con código 301. 

- Las cabeceras _Strict-Transport-Security_ , _X-Content-Type-Options_ y _X-Frame-Options_ están configuradas en _Nginx_ . 

- El endpoint _https://app.daw.local/api/info_ devuelve la IP real propagada y el protocolo HTTPS en el JSON. 

- El archivo de logs _logs/nginx/app_access.json.log_ contiene registros válidos en formato JSON. 

- El archivo _README.md_ contiene la documentación de las 6 pruebas y el historial de Git muestra al menos 4 commits de avance. 

Unión Europea SEDE PORVENIR - VIAPOL: C/ Isabela, 1 - 41013 Sevilla SEDE CARTUJA: C/ Leonardo Da Vinci, 7 - 41092 Sevilla 

Página 15 de 21 

### PARTE II: RÚBRICA ANALÍTICA DE EVALUACIÓN (4 NIVELES) 

### 8. Tabla de rúbrica analítica por criterios de evaluación 

|**Dimensión y peso**|**RA / CE evaluados**|**Insuficiente**<br>**(0 - 4,9)**|**Suficiente**<br>**(5,0 - 6,9)**|**Notable**<br>**(7,0 - 8,9)**|**Sobresaliente**<br>**(9,0 - 10)**|
|---|---|---|---|---|---|
|1. Orquestación y<br>segmentación de<br>red (Peso: 20%)|RA1 (CE5)RA2<br>(CE9)RA3 (CE9)|El archivo<br>docker-compose.y<br>ml no levanta el<br>entorno, presenta<br>errores de sintaxis<br>o publica el puerto<br>3000 del servidor<br>de aplicaciones al<br>host anulando el<br>aislamiento.|Levanta ambos<br>contenedores con<br>Docker Compose y<br>volumen funcional,<br>pero sin separar<br>redes (internal:<br>true) o sin<br>coordinar el<br>arranque mediante<br>condition:<br>service_healthy.|Define<br>correctamente las<br>dos redes<br>(frontend_net y<br>backend_net<br>interna), monta<br>volúmenes en solo<br>lectura (:ro) y aplica<br>depends_on con<br>healthcheck, con<br>leves omisiones<br>menores.|Orquestación<br>limpia, reproducible<br>y endurecida: red<br>interna aislada<br>verificada, montaje<br>:ro, políticas restart:<br>unless-stopped,<br>depends_on ligado<br>a service_healthy y<br>cero exposición<br>directa del<br>backend.|
|2. HTTPS, TLS y<br>endurecimiento<br>Nginx (Peso: 20%)|RA2 (CE1, CE3,<br>CE5, CE6, CE8)|Nginx no arranca,<br>no sirve HTTPS o<br>mantiene tráfico en<br>claro sin|Configura HTTPS<br>con certificado<br>autofirmado para<br>app.daw.local y|Configura Virtual<br>Host con certificado<br>con SAN,<br>redirección 301,|Configuración<br>completa y<br>endurecida: Virtual<br>Host exacto,|







Página 16 de 21 

|**Dimensión y peso**|**RA / CE evaluados**|**Insuficiente**<br>**(0 - 4,9)**|**Suficiente**<br>**(5,0 - 6,9)**|**Notable**<br>**(7,0 - 8,9)**|**Sobresaliente**<br>**(9,0 - 10)**|
|---|---|---|---|---|---|
|||redirección al<br>puerto 443.|redirección 301<br>desde puerto 80,<br>pero omite la<br>extensión SAN,<br>mantiene TLS<br>inseguro o falta de<br>cabeceras de<br>seguridad.|TLSv1.2/1.3,<br>HTTP/2 y al menos<br>dos cabeceras de<br>seguridad (HSTS,<br>nosniff,<br>X-Frame-Options),<br>con omisión menor<br>(p. ej.<br>server_tokens).|certificado con SAN<br>verificado,<br>redirección 301<br>impecable, HTTP/2,<br>TLSv1.2/1.3,<br>server_tokens off,<br>todas las<br>cabeceras de<br>seguridad<br>configuradas con<br>always.|
|3. Servidor de<br>aplicaciones y<br>proxy (Peso: 20%)|RA3 (CE3, CE4,<br>CE6)|La aplicación<br>Node.js/Express no<br>responde tras<br>Nginx, falla el<br>Dockerfile o ejecuta<br>como root sin<br>healthcheck.|El proxy reenvía<br>peticiones al<br>backend y<br>responde<br>/api/health y<br>/api/info, pero falta<br>propagación<br>completa de<br>cabeceras<br>X-Forwarded-*,<br>falta trust proxy o el|Cooperación fluida<br>Nginx-Node.js con<br>trust proxy y<br>cabeceras<br>propagadas<br>(protocolo_recibido:<br>https), ejecutando<br>bajo usuario node<br>sin privilegios y con<br>HEALTHCHECK<br>operativo.|Imagen Alpine<br>minimalista (npm<br>install --omit=dev),<br>ejecución verificada<br>bajo usuario node,<br>HEALTHCHECK<br>estable,<br>propagación<br>íntegra de<br>cabeceras proxy<br>(Host, X-Real-IP,|







Página 17 de 21 

|**Dimensión y peso**|**RA / CE evaluados**|**Insuficiente**<br>**(0 - 4,9)**|**Suficiente**<br>**(5,0 - 6,9)**|**Notable**<br>**(7,0 - 8,9)**|**Sobresaliente**<br>**(9,0 - 10)**|
|---|---|---|---|---|---|
||||proceso corre como<br>root.||X-Forwarded-For,<br>X-Forwarded-Proto)<br>y respuesta JSON<br>exacta.|
|4. Gestión de logs<br>para monitorización<br>(Peso: 10%)|RA2 (CE10)|No configura<br>registros accesibles<br>en volumen ni<br>evidencia lectura<br>de logs de Nginx.|Persiste los logs de<br>Nginx en el<br>volumen del host,<br>pero mantiene el<br>formato texto plano<br>por defecto sin<br>estructuración<br>JSON.|Configura<br>log_format en<br>JSON con<br>escape=json<br>montado en<br>volumen<br>compartido,<br>incluyendo la<br>mayoría de campos<br>clave (time,<br>method, uri, status,<br>upstream_addr).|Logs estructurados<br>en JSON válido y<br>verificado con<br>todos los<br>metadatos de<br>latencia y backend<br>(request_time,<br>upstream_addr,<br>upstream_status),<br>diferenciando<br>access_log y<br>error_log y<br>justificando su<br>integración.|
|5. Plan de pruebas<br>y evidencias (Peso:<br>15%)|RA1 (CE6)RA3<br>(CE7)|No adjunta<br>evidencias de<br>ejecución, aporta|Documenta entre 3<br>y 4 de las 6<br>verificaciones|Ejecuta y<br>documenta las 6<br>pruebas|Ejecuta, documenta<br>e interpreta con<br>precisión técnica|







Página 18 de 21 

|**Dimensión y peso**|**RA / CE evaluados**|**Insuficiente**<br>**(0 - 4,9)**|**Suficiente**<br>**(5,0 - 6,9)**|**Notable**<br>**(7,0 - 8,9)**|**Sobresaliente**<br>**(9,0 - 10)**|
|---|---|---|---|---|---|
|||capturas<br>ilegibles/incompleta<br>s o las salidas no<br>corresponden a su<br>entorno.|obligatorias con<br>salidas reales,<br>omitiendo<br>comprobaciones<br>críticas como<br>aislamiento de<br>puerto 3000 o<br>verificación TLS<br>detallada.|obligatorias con<br>salidas coherentes,<br>aunque con<br>interpretación breve<br>o incompleta de los<br>códigos y<br>cabeceras<br>obtenidos.|las 6 verificaciones<br>(salud, 301,<br>TLS/cabeceras,<br>propagación proxy,<br>aislamiento/no-root<br>y JSON logs),<br>demostrando<br>dominio diagnóstico<br>real.|
|6. Higiene y<br>seguridad del<br>repositorio Git<br>(Peso: 10%)|RA6 (CE5, CE6)|Entrega fuera de<br>GitHub, sin<br>.gitignore, con un<br>único commit sin<br>trazabilidad o<br>exponiendo claves<br>privadas (.key) o<br>node_modules/ en<br>el repositorio.|Repositorio<br>funcional en GitHub<br>con .gitignore<br>básico y sin claves<br>privadas activas,<br>aunque con<br>historial de commits<br>escaso o mensajes<br>poco descriptivos.|Repositorio limpio<br>sin secretos ni<br>artefactos<br>generados,<br>.gitignore completo<br>y commits<br>ordenados por<br>fases del<br>laboratorio.|Repositorio<br>profesional con<br>.gitignore estricto,<br>cero fugas de<br>secretos en todo el<br>historial Git,<br>estructura de<br>directorios<br>impecable y<br>commits atómicos,<br>progresivos y bien<br>descritos.|







Página 19 de 21 

|**Dimensión y peso**|**RA / CE evaluados**|**Insuficiente**<br>**(0 - 4,9)**|**Suficiente**<br>**(5,0 - 6,9)**|**Notable**<br>**(7,0 - 8,9)**|**Sobresaliente**<br>**(9,0 - 10)**|
|---|---|---|---|---|---|
|7. Documentación<br>técnica<br>(README.md)<br>(Peso: 5%)|RA1 (CE9)RA2<br>(CE7)RA3 (CE8)|Ausencia de<br>README.md o<br>texto meramente<br>copiado del<br>enunciado sin<br>instrucciones<br>reproducibles.|Incluye<br>instrucciones<br>básicas de<br>despliegue y listado<br>de archivos, pero<br>carece de esquema<br>de arquitectura o<br>recomendaciones<br>de seguridad para<br>producción.|README.md claro<br>y reproducible con<br>flujo de red, pasos<br>de generación de<br>certificado y puesta<br>en marcha,<br>evidencias<br>ordenadas y<br>recomendaciones<br>generales de<br>administración<br>segura.|Documentación<br>técnica rigurosa,<br>estructurada y<br>autónoma:<br>diagrama de flujo<br>de petición,<br>comandos<br>reproducibles paso<br>a paso, análisis de<br>evidencias y guía<br>concreta de paso a<br>producción.|







Página 20 de 21 

### 9. Criterios de corrección conservadores y control de integridad académica 

La evaluación de este laboratorio se regirá de forma estricta por las siguientes 3 reglas insubsanables: 

1. **Regla de Seguridad de Credenciales y Secretos** . Si el docente detecta que una clave privada ( _.key_ ) ha sido subida al repositorio público o privado en cualquiera de los _commits_ de su historial, la **Dimensión 6 calificará automáticamente con 0 puntos** , y la nota máxima global alcanzable en el laboratorio se **limitará a un 6,0** , exigiendo la inmediata limpieza del historial mediante _git filter-repo_ o el re-creado del repositorio. 

2. **Regla de Aislamiento Obligatorio de Red** . Si el servicio app expone su puerto interno (p. ej. 3000:3000) hacia el host anfitrión en el archivo _docker-compose.yml_ , la arquitectura perderá su condición de aislamiento en capas, por lo que la calificación en la **Dimensión 1 no podrá superar bajo ningún concepto el nivel Suficiente (5,0)** . 

3. **Regla de Autoría y Defensa Técnica Verificable** . Si existen indicios de plagio, copia entre parejas no autorizadas o _commits_ masivos sospechosos, el docente convocará al estudiante a una prueba práctica individual de 3 minutos en el equipo del aula. La incapacidad para explicar las directivas proxy, generar un certificado o verificar los logs en directo supondrá la calificación global de **Insuficiente (0,0)** por falta de evidencias de aprendizaje. 

Unión Europea S  - L     :     - L s  : - d lla 

Página 21 de 21 

