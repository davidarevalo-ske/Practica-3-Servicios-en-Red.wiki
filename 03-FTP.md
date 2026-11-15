<html>
<body>
<!--StartFragment--><h1><span>03 - Servidor FTP con Usuario Restringido</span></h1><h2><span>01 Arquitectura y Requisitos</span></h2><ul><li><p><strong><span>Sistema operativo:</span></strong><span> CentOS Stream.</span></p></li><li><p><strong><span>Dirección IP del servidor:</span></strong><span> </span><code><span>192.168.100.145</span></code><span>.</span></p></li><li><p><strong><span>Servicio:</span></strong><span> FTP mediante vsftpd.</span></p></li><li><p><strong><span>Usuario FTP:</span></strong><span> </span><code><span>ftp_estudiante</span></code><span>.</span></p></li><li><p><strong><span>Modo de red:</span></strong><span> Adaptador puente (Bridge Adapter) en VirtualBox.</span></p></li><li><p><strong><span>Puerto de control:</span></strong><span> TCP 21.</span></p></li><li><p><strong><span>Rango de puertos pasivos:</span></strong><span> TCP 40000-40100.</span></p></li></ul><p><span>El servidor FTP permite transferir archivos entre el equipo cliente Windows y el servidor CentOS. Se utiliza un usuario restringido para evitar que tenga acceso a una terminal del sistema.</span></p><p><strong><span>Topología:</span></strong></p><pre><code><span>Equipo Windows
     |
     | MobaXterm - FTP
     |
     v
Servidor CentOS Stream
IP: 192.168.100.145
Servicio: vsftpd
Usuario: ftp_estudiante</span></code></pre><h2><span>02 Despliegue y Configuración</span></h2><h3><span>Instalación del servicio</span></h3><pre><code><span>sudo dnf install -y vsftpd
sudo systemctl enable --now vsftpd</span></code></pre><h3><span>Creación del usuario restringido</span></h3><pre><code><span>sudo useradd -m -s /sbin/nologin ftp_estudiante
sudo passwd ftp_estudiante
grep -q "/sbin/nologin" /etc/shells || echo "/sbin/nologin" | sudo tee -a /etc/shells</span></code></pre><h3><span>Configuración de vsftpd</span></h3><p><span>Se edita el archivo:</span></p><pre><code><span>sudo nano /etc/vsftpd/vsftpd.conf</span></code></pre><p><span>Directivas de configuración:</span></p><pre><code><span>anonymous_enable=NO
local_enable=YES
write_enable=YES
chroot_local_user=YES
allow_writeable_chroot=YES
pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100</span></code></pre><p><span>Después de guardar los cambios:</span></p><pre><code><span>sudo systemctl restart vsftpd</span></code></pre><p><strong><span>Evidencias:</span></strong></p><ul><li><p><span>Creación del usuario y resultado de 
<img width="780" height="900" alt="ftp-1" src="https://github.com/user-attachments/assets/da85ec25-c86d-4b53-bfe2-cc4d35b2e026" />
</span><code><span>grep ftp_estudiante /etc/passwd</span></code><span>.</span></p></li><li><p><span>Configuración del archivo 
<img width="780" height="663" alt="ftp-2" src="https://github.com/user-attachments/assets/44ffa534-0be4-4b78-98fc-70fd612af4e0" />
 </span><code><span>vsftpd.conf</span></code><span>.</span></p></li></ul><h2><span>03 Aseguramiento Seguridad SELinux/Firewall</span></h2><p><span>Se habilitan los puertos necesarios en Firewalld:</span></p><pre><code><span>sudo firewall-cmd --add-service=ftp --permanent
sudo firewall-cmd --add-port=40000-40100/tcp --permanent
sudo firewall-cmd --reload</span></code></pre><p><span>Se habilita el booleano de SELinux indicado en la guía:</span></p><pre><code><span>sudo setsebool -P ftpd_full_access on</span></code></pre><p><span>Comandos de comprobación:</span></p><pre><code><span>sudo firewall-cmd --list-all
getsebool ftpd_full_access</span></code></pre><p><strong><span>Puertos utilizados:</span></strong></p>
Puerto | Protocolo | Función
-- | -- | --
21 | TCP | Conexión de control FTP
40000-40100 | TCP | Transferencias en modo pasivo

<p><strong><span>Evidencias:</span></strong></p><ul><li><p><span>Captura de Firewalld mostrando el servicio FTP y el rango pasivo.</span></p></li><li><p><span>Captura de </span><code><span>getsebool ftpd_full_access</span></code><span> mostrando el estado </span><code><span>on</span></code><span>.</span></p></li></ul><h2><span>04 Pruebas de Aceptación y Troubleshooting</span></h2><h3><span>Prueba de transferencia</span></h3><ol start="1"><li><p><span>Abrir MobaXterm.</span></p></li><li><p><span>Seleccionar </span><strong><span>Session → FTP</span></strong><span>.</span></p></li><li><p><span>Ingresar la IP </span><code><span>192.168.100.145</span></code><span>.</span></p></li><li><p><span>Introducir el usuario </span><code><span>ftp_estudiante</span></code><span> y su contraseña.</span></p></li><li><p><span>Transferir un archivo desde Windows hacia el servidor.</span></p></li></ol><h3><span>Prueba de restricción de terminal</span></h3><p><span>Intentar iniciar una conexión SSH con el usuario </span><code><span>ftp_estudiante</span></code><span>. El acceso a la terminal debe ser rechazado debido a que tiene asignado </span><code><span>/sbin/nologin</span></code><span>.</span></p><p><strong><span>Evidencias:</span></strong></p><ul><li><p><span>Sesión FTP mostrando el archivo transferido.
<img width="780" height="778" alt="ftp-3" src="https://github.com/user-attachments/assets/6503cf3a-beb0-431e-ab27-1d50ba20f0d0" />
</span></p></li><li><p><span>Intento de conexión SSH rechazado. 
<img width="780" height="782" alt="ftp-4" src="https://github.com/user-attachments/assets/2f3bed49-364f-4b61-ab18-9e4adba6ea61" />
</span></p></li></ul><h3><span>Incidentes comunes y soluciones</span></h3><ol start="1"><li><p><strong><span>No se puede conectar al servidor FTP:</span></strong><span> comprobar que vsftpd esté activo con </span><code><span>sudo systemctl status vsftpd</span></code><span> y verificar las reglas de Firewalld.</span></p></li><li><p><strong><span>No se pueden transferir archivos:</span></strong><span> comprobar </span><code><span>write_enable=YES</span></code><span>, el rango de puertos pasivos y los permisos del directorio del usuario.</span></p></li><li><p><strong><span>El usuario no puede autenticarse:</span></strong><span> verificar la contraseña y comprobar que </span><code><span>/sbin/nologin</span></code><span> esté registrado en </span><code><span>/etc/shells</span></code><span>.</span></p></li></ol><!--EndFragment-->
</body>
</html>