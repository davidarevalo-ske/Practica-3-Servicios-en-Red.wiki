<html>
<body>
<!--StartFragment--><h1><span>04 - Servidor Web HTTP Personalizado</span></h1><h2><span>01 Arquitectura y Requisitos</span></h2><ul><li><p><strong><span>Sistema operativo:</span></strong><span> CentOS Stream.</span></p></li><li><p><strong><span>Dirección IP del servidor:</span></strong><span> </span><code><span>192.168.100.145</span></code><span>.</span></p></li><li><p><strong><span>Servicio:</span></strong><span> Servidor web Apache mediante httpd.</span></p></li><li><p><strong><span>Puerto:</span></strong><span> TCP 80.</span></p></li><li><p><strong><span>Modo de red:</span></strong><span> Adaptador puente (Bridge Adapter) en VirtualBox.</span></p></li><li><p><strong><span>Directorio web:</span></strong><span> </span><code><span>/var/www/html/</span></code><span>.</span></p></li></ul><p><span>El servidor HTTP permite publicar una página web personalizada y acceder a ella desde el equipo cliente Windows mediante un navegador web.</span></p><p><strong><span>Topología:</span></strong></p><pre><code><span>Equipo Windows
      |
      | Navegador web
      |
      v
Servidor CentOS Stream
IP: 192.168.100.145
Servicio: Apache (httpd)
Puerto: 80/TCP</span></code></pre><h2><span>02 Despliegue y Configuración</span></h2><h3><span>Paso 1: Instalación de Apache y apertura de Firewall</span></h3><p><span>Se instala el servidor web Apache y se habilita su inicio automático:</span></p><pre><code><span>sudo dnf install -y httpd
sudo systemctl enable --now httpd
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload</span></code></pre><h3><span>Paso 2: Personalización de index.html, imagen y políticas SELinux</span></h3><p><span>Se sube una imagen de evidencia llamada </span><code><span>evidencia.jpg</span></code><span> al directorio </span><code><span>/tmp</span></code><span> mediante MobaXterm y se mueve a la raíz web:</span></p><pre><code><span>sudo mv /tmp/evidencia.jpg /var/www/html/evidencia.jpg</span></code></pre><p><span>Se edita el archivo principal de Apache:</span></p><pre><code><span>sudo nano /var/www/html/index.html</span></code></pre><p><span>Se incorpora el siguiente contenido HTML:</span></p><pre><code><span>&lt;!DOCTYPE html&gt;
&lt;html lang="es"&gt;
&lt;head&gt;
    &lt;meta charset="UTF-8"&gt;
    &lt;title&gt;Práctica 3 - Sistemas Operativos I&lt;/title&gt;
&lt;/head&gt;
&lt;body style="font-family: Arial, sans-serif; text-align: center; margin-top: 40px;"&gt;
    &lt;h1&gt;Servidor Web Apache - CentOS Stream&lt;/h1&gt;
    &lt;h2&gt;Estudiante: Nombres y Apellidos Completos&lt;/h2&gt;
    &lt;p&gt;Asignatura: Sistemas Operativos I - UCUENCA&lt;/p&gt;
    &lt;img src="evidencia.jpg" alt="Imagen de evidencia" width="450"&gt;
&lt;/body&gt;
&lt;/html&gt;</span></code></pre><p><span>Se reemplazan los nombres de ejemplo por los nombres y apellidos completos del estudiante.</span></p><p><span>Se asignan los permisos de lectura y se restauran los contextos de seguridad de SELinux para evitar el error 403 Forbidden:</span></p><pre><code><span>sudo chmod 644 /var/www/html/index.html /var/www/html/evidencia.jpg
sudo restorecon -Rv /var/www/html/</span></code></pre><p><strong><span>CAPTURA 1:</span></strong><span> Salida de los comandos </span><code><span>ls -laZ /var/www/html/</span></code><span> (confirmando los permisos </span><code><span>-rw-r--r--</span></code><span> y el contexto </span><code><span>httpd_sys_content_t</span></code><span>) y </span><code><span>sudo firewall-cmd --list-all</span></code><span> (mostrando el servicio </span><code><span>http</span></code><span> habilitado) 

<img width="780" height="587" alt="http-1" src="https://github.com/user-attachments/assets/1eeb3509-09ed-4918-bc17-0ac600556cd1" />
.</span></p><h2><span>03 Aseguramiento Seguridad SELinux/Firewall</span></h2><p><span>Se habilita el servicio HTTP en Firewalld para permitir las conexiones desde otros equipos de la red:</span></p><pre><code><span>sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload</span></code></pre><p><span>Se comprueba la configuración del cortafuegos:</span></p><pre><code><span>sudo firewall-cmd --list-all</span></code></pre><p><span>También se verifican los permisos y contextos de seguridad de los archivos web:</span></p><pre><code><span>ls -laZ /var/www/html/</span></code></pre><p><strong><span>Puertos utilizados:</span></strong></p>
Puerto | Protocolo | Función
-- | -- | --
80 | TCP | Acceso al servidor web HTTP

<p><strong><span>Seguridad aplicada:</span></strong></p><ul><li><p><span>Firewalld permite el servicio HTTP.</span></p></li><li><p><span>Los archivos web utilizan permisos </span><code><span>644</span></code><span>.</span></p></li><li><p><span>SELinux utiliza el contexto </span><code><span>httpd_sys_content_t</span></code><span> para el contenido web.</span></p></li></ul><h2><span>04 Pruebas de Aceptación y Troubleshooting</span></h2><h3><span>Paso 1: Prueba de aceptación desde la terminal (CLI)</span></h3><p><span>Se ejecuta el siguiente comando en CentOS para verificar el estado de respuesta del servidor HTTP:</span></p><pre><code><span>curl -I http://192.168.100.145</span></code></pre><p><span>La respuesta esperada es:</span></p><pre><code><span>HTTP/1.1 200 OK</span></code></pre><p><strong><span>CAPTURA 2:</span></strong><span> Terminal mostrando la respuesta </span><code><span>HTTP/1.1 200 OK</span></code><span> del comando </span><code><span>curl -I http://192.168.100.145  
<img width="780" height="445" alt="http-2" src="https://github.com/user-attachments/assets/c27ea0f9-7530-4ef3-b1c7-ca469cfe0343" />
</span></code><span>.</span></p><h3><span>Paso 2: Prueba de aceptación desde el navegador</span></h3><p><span>Se abre el navegador web en Windows y se ingresa la dirección:</span></p><pre><code><span>http://192.168.100.145</span></code></pre><p><span>Se verifica que aparezca la página personalizada con los nombres y apellidos completos del estudiante y la imagen cargada correctamente.</span></p><p><strong><span>CAPTURA 3:</span></strong><span> Navegador web en Windows mostrando la barra de direcciones con la IP del servidor, los nombres y apellidos completos del estudiante y la imagen cargada correctamente. 
<img width="780" height="467" alt="http-3" src="https://github.com/user-attachments/assets/b8fba3e5-3943-4128-b522-af0a4eb2d5eb" />
</span></p><h3><span>Incidentes comunes y soluciones</span></h3><ol start="1"><li><p><strong><span>No se puede acceder a la página web:</span></strong><span> comprobar que Apache esté activo con </span><code><span>sudo systemctl status httpd</span></code><span> y verificar que el servicio HTTP esté permitido en Firewalld.</span></p></li><li><p><strong><span>Error 403 Forbidden:</span></strong><span> revisar los permisos de los archivos y ejecutar </span><code><span>sudo chmod 644 /var/www/html/index.html /var/www/html/evidencia.jpg</span></code><span> y </span><code><span>sudo restorecon -Rv /var/www/html/</span></code><span>.</span></p></li><li><p><strong><span>La imagen no aparece en el navegador:</span></strong><span> verificar que </span><code><span>evidencia.jpg</span></code><span> esté dentro de </span><code><span>/var/www/html/</span></code><span>, que el nombre coincida con la etiqueta </span><code><span>&lt;img&gt;</span></code><span> y que tenga permisos de lectura.</span></p></li></ol><!--EndFragment-->
</body>
</html>