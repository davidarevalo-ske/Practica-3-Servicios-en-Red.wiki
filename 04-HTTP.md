<html>
<body>
<!--StartFragment--><h1><span>04 - Servidor Web HTTP Personalizado</span></h1><h2><span>01 Arquitectura y Requisitos</span></h2><ul><li><p><strong><span>Sistema operativo:</span></strong><span> CentOS Stream.</span></p></li><li><p><strong><span>Dirección IP del servidor:</span></strong><span> </span><code><span>192.168.100.145</span></code><span>.</span></p></li><li><p><strong><span>Servicio:</span></strong><span> HTTP mediante Apache (httpd).</span></p></li><li><p><strong><span>Puerto de comunicación:</span></strong><span> TCP 80.</span></p></li><li><p><strong><span>Modo de red:</span></strong><span> Adaptador puente (Bridge Adapter) en VirtualBox.</span></p></li><li><p><strong><span>Directorio web:</span></strong><span> </span><code><span>/var/www/html/</span></code><span>.</span></p></li></ul><p><span>El servidor HTTP permite publicar una página web personalizada y acceder a ella desde el equipo cliente Windows mediante un navegador web.</span></p><p><strong><span>Topología:</span></strong></p><pre><code><span>Equipo Windows
     |
     | Navegador web
     |
     v
Servidor CentOS Stream
IP: 192.168.100.145
Servicio: Apache (httpd)
Puerto: 80
     |
     v
/var/www/html/index.html</span></code></pre><h2><span>02 Despliegue y Configuración</span></h2><h3><span>Instalación del servicio Apache</span></h3><p><span>Se instala el servidor web y se habilita su inicio automático:</span></p><pre><code><span>sudo dnf install -y httpd
sudo systemctl enable --now httpd</span></code></pre><h3><span>Configuración del Firewall</span></h3><p><span>Se habilita el servicio HTTP en Firewalld:</span></p><pre><code><span>sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload</span></code></pre><h3><span>Personalización de la página web</span></h3><p><span>Se utiliza una imagen de evidencia llamada </span><code><span>evidencia.jpg</span></code><span>, que se debe subir primero al directorio </span><code><span>/tmp</span></code><span> del servidor.</span></p><p><span>Después se mueve al directorio web:</span></p><pre><code><span>sudo mv /tmp/evidencia.jpg /var/www/html/evidencia.jpg</span></code></pre><p><span>Se edita el archivo principal de Apache:</span></p><pre><code><span>sudo nano /var/www/html/index.html</span></code></pre><p><span>Se incorpora el siguiente contenido HTML:</span></p><pre><code><span>&lt;!DOCTYPE html&gt;
&lt;html lang="es"&gt;
&lt;head&gt;
  &lt;meta charset="UTF-8"&gt;
  &lt;title&gt;Práctica 3 - Sistemas Operativos I&lt;/title&gt;
&lt;/head&gt;
&lt;body style="font-family: Arial, sans-serif; text-align: center; margin-top: 40px;"&gt;
  &lt;h1&gt;Servidor Web Apache - CentOS Stream&lt;/h1&gt;
  &lt;h2&gt;Estudiante: TUS NOMBRES Y APELLIDOS&lt;/h2&gt;
  &lt;p&gt;Asignatura: Sistemas Operativos I - UCUENCA&lt;/p&gt;
  &lt;img src="evidencia.jpg" alt="Imagen de evidencia" width="450"&gt;
&lt;/body&gt;
&lt;/html&gt;</span></code></pre><p><span>Después de guardar el archivo, se asignan los permisos correspondientes y se restauran los contextos de seguridad de SELinux:</span></p><pre><code><span>sudo chmod 644 /var/www/html/index.html /var/www/html/evidencia.jpg
sudo restorecon -Rv /var/www/html/</span></code></pre><p><strong><span>Evidencias:</span></strong></p><ul><li><p><span>Captura 1: contenido del archivo </span><code><span>index.html</span></code><span> mostrando la página web personalizada.</span></p></li><li><p><span>Captura 2: resultado de </span><code><span>ls -laZ /var/www/html/</span></code><span> mostrando los permisos y contextos de seguridad de los archivos.</span></p></li></ul><h2><span>03 Aseguramiento Seguridad SELinux/Firewall</span></h2><p><span>Se habilita el servicio HTTP y se comprueba que el puerto correspondiente esté permitido:</span></p><pre><code><span>sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload</span></code></pre><p><span>Se verifica la configuración del cortafuegos:</span></p><pre><code><span>sudo firewall-cmd --list-all</span></code></pre><p><span>Para asegurar el acceso de lectura de los archivos web, se configuran los permisos y contextos SELinux:</span></p><pre><code><span>sudo chmod 644 /var/www/html/index.html /var/www/html/evidencia.jpg
sudo restorecon -Rv /var/www/html/</span></code></pre><p><strong><span>Puertos utilizados:</span></strong></p>
Puerto | Protocolo | Función
-- | -- | --
80 | TCP | Acceso al servidor web HTTP

<p><strong><span>Seguridad aplicada:</span></strong></p><ul><li><p><span>Firewalld permite el servicio HTTP.</span></p></li><li><p><span>Los archivos web tienen permisos </span><code><span>644</span></code><span>.</span></p></li><li><p><span>SELinux utiliza el contexto </span><code><span>httpd_sys_content_t</span></code><span> para el contenido web.</span></p></li></ul><p><strong><span>Evidencias:</span></strong></p><ul><li><p><span>Captura 3: resultado de </span><code><span>sudo firewall-cmd --list-all</span></code><span> mostrando el servicio HTTP habilitado.</span></p></li><li><p><span>Captura 4: resultado de </span><code><span>ls -laZ /var/www/html/</span></code><span> mostrando los permisos y el contexto SELinux.</span></p></li></ul><h2><span>04 Pruebas de Aceptación y Troubleshooting</span></h2><h3><span>Prueba desde la terminal</span></h3><p><span>Se ejecuta el siguiente comando en CentOS para comprobar la respuesta del servidor:</span></p><pre><code><span>curl -I http://192.168.100.145</span></code></pre><p><span>La respuesta esperada es:</span></p><pre><code><span>HTTP/1.1 200 OK</span></code></pre><h3><span>Prueba desde el navegador</span></h3><ol start="1"><li><p><span>Abrir el navegador web en Windows.</span></p></li><li><p><span>Ingresar la dirección </span><code><span>http://192.168.100.145</span></code><span>.</span></p></li><li><p><span>Comprobar que se muestre la página personalizada.</span></p></li><li><p><span>Verificar que aparezcan los nombres y apellidos del estudiante y la imagen de evidencia.</span></p></li></ol><p><strong><span>Evidencias:</span></strong></p><ul><li><p><span>Captura 5: terminal mostrando la respuesta </span><code><span>HTTP/1.1 200 OK</span></code><span>.</span></p></li><li><p><span>Captura 6: navegador mostrando la dirección IP del servidor, los nombres y apellidos completos y la imagen cargada correctamente.</span></p></li></ul><h3><span>Incidentes comunes y soluciones</span></h3><ol start="1"><li><p><strong><span>No se puede acceder a la página web:</span></strong><span> comprobar que Apache esté activo con </span><code><span>sudo systemctl status httpd</span></code><span> y verificar que el servicio HTTP esté permitido en Firewalld.</span></p></li><li><p><strong><span>Error 403 Forbidden:</span></strong><span> revisar los permisos de los archivos y ejecutar </span><code><span>sudo chmod 644 /var/www/html/index.html /var/www/html/evidencia.jpg</span></code><span> y </span><code><span>sudo restorecon -Rv /var/www/html/</span></code><span>.</span></p></li><li><p><strong><span>La imagen no aparece en la página:</span></strong><span> comprobar que </span><code><span>evidencia.jpg</span></code><span> se encuentre dentro de </span><code><span>/var/www/html/</span></code><span>, que el nombre coincida con la etiqueta </span><code><span>&lt;img&gt;</span></code><span> y que tenga permisos de lectura.</span></p></li></ol><!--EndFragment-->
</body>
</html>