<html>
<body>
<!--StartFragment--><h1><span>02 - IMPLEMENTACIÓN DEL SERVICIO NTP</span></h1><h2><span>1. Arquitectura y requisitos</span></h2><h3><span>Objetivo</span></h3><p><span>Implementar un servidor de sincronización horaria mediante Chrony en CentOS Stream para proporcionar la hora correcta a un equipo cliente Windows.</span></p><h3><span>Entorno de trabajo</span></h3><ul><li><p><span>Servidor: CentOS Stream.</span></p></li><li><p><span>Cliente: Windows.</span></p></li><li><p><span>Virtualización: Oracle VM VirtualBox.</span></p></li><li><p><span>Servicio: Chrony.</span></p></li><li><p><span>Dirección IP del servidor: 192.168.100.145.</span></p></li><li><p><span>Puerto: 123/UDP.</span></p></li></ul><h3><span>Topología</span></h3><p><span>El servidor CentOS proporciona el servicio de sincronización horaria al equipo Windows mediante la red local.</span></p><h2><span>2. Despliegue y configuración</span></h2><h3><span>2.1 Instalación de Chrony</span></h3><pre><code><span>sudo dnf install -y chrony</span></code></pre><h3><span>2.2 Configuración del servicio</span></h3><p><span>Editar el archivo:</span></p><pre><code><span>sudo nano /etc/chrony.conf</span></code></pre><p><span>Configurar las directivas correspondientes:</span></p><pre><code><span>allow 192.168.100.0/24
local stratum 10</span></code></pre><h3><span>2.3 Activar el servicio</span></h3><pre><code><span>sudo systemctl enable --now chronyd
sudo systemctl restart chronyd</span></code></pre><h3><span>2.4 Configuración del Firewall</span></h3><pre><code><span>sudo firewall-cmd --add-service=ntp --permanent
sudo firewall-cmd --reload</span></code></pre><h3><span>2.5 Verificación</span></h3><pre><code><span>date
chronyc sources -v
sudo firewall-cmd --list-all</span></code></pre><h3><span>2.6 Configuración del cliente Windows</span></h3><p><span>Abrir CMD como administrador y ejecutar:</span></p><pre><code><span>w32tm /config /manualpeerlist:"192.168.100.145" /syncfromflags:manual /reliable:YES /update</span></code></pre><p><span>Después:</span></p><pre><code><span>net stop w32time
net start w32time
w32tm /resync</span></code></pre><h3><span>Evidencias</span></h3><ul><li><p><span>Reloj de Windows alterado. 
<img width="780" height="485" alt="ntp-1" src="https://github.com/user-attachments/assets/adbe8263-54b4-4c2b-848a-158d90dc63d6" />
</span></p></li><li><p><span>Configuración de Chrony y Firewall en CentOS.
<img width="780" height="438" alt="ntp-2" src="https://github.com/user-attachments/assets/506bcc20-58d3-48fe-a536-6998d058e98e" />
</span></p></li><li><p><span>Sincronización correcta desde Windows.  
<img width="780" height="453" alt="ntp-3" src="https://github.com/user-attachments/assets/133be372-ef01-45b2-98e7-34f8250e19c5" />
</span></p></li></ul><h2><span>3. Aseguramiento: Seguridad SELinux y Firewall</span></h2>
Elemento | Configuración
-- | --
Servicio | Chrony
Puerto | 123/UDP
Firewall | Servicio NTP permitido
Acceso | Subred local autorizada
Configuración | allow 192.168.100.0/24

<p><span>Se configuró el acceso al servicio NTP para permitir consultas desde la red local.</span></p><h2><span>4. Pruebas de aceptación y Troubleshooting</span></h2><h3><span>4.1 Prueba de aceptación</span></h3><p><span>Se verificó la sincronización horaria entre el servidor CentOS y el cliente Windows mediante el comando:</span></p><pre><code><span>w32tm /resync</span></code></pre><p><span>Resultado esperado: mensaje de sincronización completada correctamente.</span></p><h3><span>4.2 Problemas comunes y soluciones</span></h3><p><strong><span>Problema 1: El servicio Chrony no inicia.</span></strong></p><pre><code><span>sudo systemctl restart chronyd
sudo systemctl status chronyd</span></code></pre><p><strong><span>Problema 2: El cliente Windows no puede sincronizar.</span></strong></p><p><span>Verificar Firewall:</span></p><pre><code><span>sudo firewall-cmd --list-all</span></code></pre><p><strong><span>Problema 3: No se puede contactar al servidor NTP.</span></strong></p><p><span>Verificar la dirección IP, la conectividad y la directiva allow del archivo chrony.conf.</span></p><h3><span>Conclusión</span></h3><p><span>Se implementó el servicio NTP mediante Chrony en CentOS Stream para proporcionar sincronización horaria al equipo cliente Windows.</span></p><!--EndFragment-->
</body>
</html>