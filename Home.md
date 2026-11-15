<html>
<body>
<!--StartFragment--><h1><span>PRÁCTICA 3: SERVICIOS EN RED EN CENTOS STREAM</span></h1><p><strong><span>Asignatura:</span></strong><span> Sistemas Operativos I - UCUENCA</span></p><p><strong><span>Tema:</span></strong><span> Implementación, configuración y seguridad de servicios de red en Linux.</span></p><h2><span>1. Introducción</span></h2><p><span>En esta práctica se realizará la instalación, configuración, aseguramiento y verificación de cuatro servicios de red en el sistema operativo CentOS Stream.</span></p><p><span>Los servicios implementados serán SSH, NTP, FTP y HTTP, utilizando herramientas de administración de Linux, reglas de Firewall y políticas de seguridad SELinux.</span></p><h2><span>2. Objetivos</span></h2><ul><li><p><span>Configurar el servicio SSH para permitir conexiones remotas seguras.</span></p></li><li><p><span>Implementar NTP mediante Chrony para sincronizar la hora.</span></p></li><li><p><span>Configurar un servidor FTP mediante vsftpd para transferir archivos.</span></p></li><li><p><span>Implementar un servidor web HTTP mediante Apache.</span></p></li><li><p><span>Aplicar medidas de seguridad utilizando Firewalld y SELinux.</span></p></li><li><p><span>Documentar las configuraciones y pruebas realizadas mediante evidencias.</span></p></li></ul><h2><span>3. Entorno de trabajo</span></h2><ul><li><p><span>Sistema operativo: CentOS Stream.</span></p></li><li><p><span>Virtualización: Oracle VM VirtualBox.</span></p></li><li><p><span>Tipo de red: Adaptador puente (Bridge Adapter).</span></p></li><li><p><span>Cliente: Windows.</span></p></li><li><p><span>Herramientas: MobaXterm, terminal Linux y navegador web.</span></p></li></ul><h2><span>4. Servicios implementados</span></h2>
Servicio | Tecnología | Puerto
-- | -- | --
SSH | OpenSSH | 22/TCP
NTP | Chrony | 123/UDP
FTP | vsftpd | 21/TCP
HTTP | Apache | 80/TCP

<h2><span>5. Documentación de la práctica</span></h2><p><span>La implementación de cada servicio se encuentra organizada en las siguientes páginas:</span></p><ul><li><p><a href="01-SSH"><span>01 - SSH</span></a></p></li><li><p><a href="02-NTP"><span>02 - NTP</span></a></p></li><li><p><a href="03-FTP"><span>03 - FTP</span></a></p></li><li><p><a href="04-HTTP"><span>04 - HTTP</span></a></p></li></ul><h2><span>6. Conclusión</span></h2><p><span>La práctica permitirá comprender la implementación y administración de servicios de red en CentOS Stream, aplicando configuraciones de seguridad, administración de puertos y pruebas de funcionamiento.</span></p><p><span>Se incluirán capturas de pantalla que evidencien cada procedimiento realizado en el laboratorio.</span></p><!--EndFragment-->
</body>
</html># PRÁCTICA 3: SERVICIOS EN RED EN CENTOS STREAM

**Asignatura:** Sistemas Operativos I - UCUENCA

**Tema:** Implementación, configuración y seguridad de servicios de red en Linux.

## 1. Introducción

En esta práctica se realizará la instalación, configuración, aseguramiento y verificación de cuatro servicios de red en el sistema operativo CentOS Stream.

Los servicios implementados serán SSH, NTP, FTP y HTTP, utilizando herramientas de administración de Linux, reglas de Firewall y políticas de seguridad SELinux.

## 2. Objetivos

- Configurar el servicio SSH para permitir conexiones remotas seguras.
- Implementar NTP mediante Chrony para sincronizar la hora.
- Configurar un servidor FTP mediante vsftpd para transferir archivos.
- Implementar un servidor web HTTP mediante Apache.
- Aplicar medidas de seguridad utilizando Firewalld y SELinux.
- Documentar las configuraciones y pruebas realizadas mediante evidencias.

## 3. Entorno de trabajo

- Sistema operativo: CentOS Stream.
- Virtualización: Oracle VM VirtualBox.
- Tipo de red: Adaptador puente (Bridge Adapter).
- Cliente: Windows.
- Herramientas: MobaXterm, terminal Linux y navegador web.

## 4. Servicios implementados

| Servicio | Tecnología | Puerto |
|---|---|---|
| SSH | OpenSSH | 22/TCP |
| NTP | Chrony | 123/UDP |
| FTP | vsftpd | 21/TCP |
| HTTP | Apache | 80/TCP |

## 5. Documentación de la práctica

La implementación de cada servicio se encuentra organizada en las siguientes páginas:

- [[01 - SSH](https://github.com/davidarevalo-ske/Practica-3-Servicios-en-Red/wiki/01-SSH)](01-SSH)
- [[02 - NTP](https://github.com/davidarevalo-ske/Practica-3-Servicios-en-Red/wiki/02-NTP)](02-NTP)
- [[03 - FTP](https://github.com/davidarevalo-ske/Practica-3-Servicios-en-Red/wiki/03-FTP)](03-FTP)
- [[04 - HTTP](https://github.com/davidarevalo-ske/Practica-3-Servicios-en-Red/wiki/04-HTTP)](04-HTTP)

## 6. Conclusión

La práctica permitirá comprender la implementación y administración de servicios de red en CentOS Stream, aplicando configuraciones de seguridad, administración de puertos y pruebas de funcionamiento.

Se incluirán capturas de pantalla que evidencien cada procedimiento realizado en el laboratorio.