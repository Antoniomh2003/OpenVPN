<div align="center">

# 🔐 Configuración de Cliente OpenVPN con VPNBook 🇨🇦

![Asignatura](https://img.shields.io/badge/Asignatura-SAD%20(2%C2%BA%20ASIR)-blue?style=for-the-badge)
![Tecnología](https://img.shields.io/badge/VPN-OpenVPN-EA7E20?style=for-the-badge&logo=openvpn&logoColor=white)
![Servidor](https://img.shields.io/badge/Servidor-%F0%9F%87%A8%F0%9F%87%A6%20Canada%20Server%201%20(ca149)-D80621?style=for-the-badge)
![Sistema Operativo](https://img.shields.io/badge/OS-Ubuntu%20Linux-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Protocolo](https://img.shields.io/badge/Protocolo-TCP%20443%20%7C%20TLS-success?style=for-the-badge)

**Práctica de redes privadas virtuales (VPN) para la asignatura de Seguridad y Alta Disponibilidad (SAD).**  
Configuración de un cliente OpenVPN en entorno gráfico (GNOME NetworkManager) mediante perfiles de **VPNBook** con autenticación TLS y credenciales de usuario.

</div>

---

## 📋 Índice

1. [Descripción de la práctica](#-descripción-de-la-práctica)
2. [Objetivos](#-objetivos)
3. [Entorno y requisitos](#-entorno-y-requisitos)
4. [Descarga e importación del perfil OpenVPN](#-descarga-e-importación-del-perfil-openvpn)
5. [Configuración de la conexión en NetworkManager](#-configuración-de-la-conexión-en-networkmanager)
6. [Pruebas y verificación](#-pruebas-y-verificación)
7. [Conclusiones](#-conclusiones)

---

## 📝 Descripción de la práctica

Una **VPN (Virtual Private Network)** permite establecer un túnel cifrado sobre una red pública como Internet, protegiendo la confidencialidad e integridad del tráfico y enmascarando la dirección IP pública real del cliente.

En esta práctica se configura una conexión cliente **OpenVPN** en **Ubuntu** utilizando el servicio público **VPNBook** (🇨🇦 **Canada Server 1** — `ca149.vpnbook.com`), importando el archivo de configuración `.ovpn` desde el gestor de red del sistema y verificando el correcto enrutamiento del tráfico a través del túnel seguro.

---

## 🎯 Objetivos

- Comprender el funcionamiento básico de un túnel **OpenVPN** y el uso de certificados TLS.
- Importar y configurar un perfil `.ovpn` en **GNOME NetworkManager** (Ubuntu).
- Analizar los parámetros principales de la conexión (pasarela, puerto, protocolo, cifrado y certificados).
- Verificar el cambio de dirección IP pública y su geolocalización tras activar la VPN.

---

## 💻 Entorno y requisitos

| Componente | Detalle |
| :--- | :--- |
| **Sistema Operativo** | Ubuntu Linux (entorno de escritorio GNOME) |
| **Cliente VPN** | OpenVPN + `network-manager-openvpn-gnome` |
| **Proveedor VPN** | [VPNBook](https://www.vpnbook.com/) — 🇨🇦 **Canada Server 1** (`ca149.vpnbook.com`) |
| **Perfil utilizado** | `vpnbook-ca149-tcp443.ovpn` |

---

## 📥 Descarga e importación del perfil OpenVPN

1. Se selecciona el servidor 🇨🇦 **Canada Server 1** (`ca149.vpnbook.com`) y el protocolo **TCP 443** para descargar el archivo de configuración `.ovpn` (también disponible en el paquete `vpnbook-openvpn-ca149.zip` junto con `tcp80`, `udp53` y `udp25000`):

<div align="center">
  <img src="./img/seleccion-servidor-canada-ca149.jpg" alt="Selección del servidor Canada Server 1 (ca149.vpnbook.com) y protocolo TCP 443" width="800">
  <p><em>Figura 1: Selección del servidor 🇨🇦 <strong>Canada Server 1</strong> (<code>ca149.vpnbook.com</code>) y protocolo <strong>TCP 443</strong> para la descarga del perfil <code>.ovpn</code>.</em></p>
</div>

2. Se accede a **Configuración → Red → VPN (`+`) → Importar desde archivo…** y se selecciona `vpnbook-ca149-tcp443.ovpn`.

> [!TIP]
> Se utiliza el perfil **TCP puerto 443** porque emplea el mismo puerto que el tráfico HTTPS, lo que facilita atravesar cortafuegos restrictivos que bloquean otros puertos VPN habituales.

---

## ⚙️ Configuración de la conexión en NetworkManager

Al importar el archivo `.ovpn`, NetworkManager extrae automáticamente los certificados embebidos (`CA`, certificado de usuario y clave privada) en formato `.pem` y rellena los parámetros de conexión. A continuación se introducen las credenciales proporcionadas por VPNBook en la pestaña **Identidad**:

<div align="center">
  <img src="./img/configuracion-vpnbook-ca149-tcp443.png" alt="Configuración del perfil vpnbook-ca149-tcp443 en GNOME NetworkManager" width="800">
  <p><em>Figura 2: Configuración de identidad, pasarela y certificados TLS del perfil <code>vpnbook-ca149-tcp443</code>.</em></p>
</div>

### Parámetros configurados

| Campo | Valor | Descripción |
| :--- | :--- | :--- |
| **Perfil** | `vpnbook-ca149-tcp443` | Nombre de la conexión importada |
| **Pasarela (Gateway)** | `144.217.253.149:443` | Dirección IP del servidor VPN (🇨🇦 Canadá) y puerto TCP `443` |
| **Tipo de autenticación** | `Contraseña con certificados (TLS)` | Doble validación mediante certificados X.509 y usuario/contraseña |
| **Nombre de usuario** | `vpnbook` | Usuario público proporcionado por el servicio |
| **Contraseña** | `•••••••` | Contraseña vigente publicada en la web de VPNBook |
| **Certificado CA** | `vpnbook-ca149-tcp443-ca.pem` | Certificado de la Autoridad Certificadora del servidor |
| **Certificado Usuario** | `vpnbook-ca149-tcp443-cert.pem` | Certificado público del cliente |
| **Clave privada Usuario** | `vpnbook-ca149-tcp443-key.pem` | Clave privada del cliente |
| **Cifrado del túnel** | `AES-256-CBC` | Cifrado simétrico definido en el perfil `.ovpn` |
| **Interfaz virtual** | `tun` (Capa 3) | Interfaz de túnel con redirección de puerta de enlace (`redirect-gateway`) |

Una vez verificados los datos, se pulsa en **Aplicar** para guardar el perfil y dejarlo listo para conectarse.

---

## ✅ Pruebas y verificación

Al activar la conexión OpenVPN se producen dos cambios clave en el direccionamiento de red del equipo: cambia la **IP pública** con la que salimos a Internet y se crea una **nueva interfaz virtual** con una IP privada dentro del túnel VPN.

### 1. Cambio de dirección IP pública

Al consultar nuestra IP pública en Internet con la VPN activa, comprobamos que nuestra dirección real queda oculta y el tráfico sale con la IP del servidor **VPNBook CA149 (`144.217.253.149`)**, coincidiendo con la pasarela configurada en el perfil:

<div align="center">
  <img src="./img/ip-publica-vpn.png" alt="Verificación de la nueva IP pública asignada por la VPN: 144.217.253.149" width="750">
  <p><em>Figura 3: Comprobación de la IP pública de salida a través del servidor VPN 🇨🇦 (<code>144.217.253.149</code>).</em></p>
</div>

### 2. Asignación de IP privada en la interfaz virtual (`tun1`)

Ejecutando `ip a` en la terminal del equipo se verifica que OpenVPN ha levantado la interfaz virtual punto a punto **`tun1`** (`POINTOPOINT`, `UP`, `LOWER_UP`), asignando al PC una dirección IP privada propia dentro de la red VPN sin eliminar la IP local de la tarjeta física:

<div align="center">
  <img src="./img/interfaz-tun1-ip.png" alt="Salida del comando ip a mostrando la interfaz virtual tun1 con la IP 10.102.129.178" width="800">
  <p><em>Figura 4: Interfaz virtual <code>tun1</code> creada por OpenVPN en el equipo cliente.</em></p>
</div>

| Parámetro observado | Valor | Significado |
| :--- | :--- | :--- |
| **IP pública de salida** | `144.217.253.149` | Dirección IP pública del servidor VPNBook (🇨🇦 Canadá) |
| **Interfaz virtual** | `tun1` | Interfaz túnel de capa 3 (`POINTOPOINT`, MTU `1500`) |
| **IP privada del PC (VPN)** | `10.102.129.178` | Dirección IPv4 asignada dinámicamente a nuestro equipo dentro del túnel |
| **Peer (extremo remoto)** | `10.102.129.177/32` | Dirección del extremo del servidor VPN en el túnel punto a punto |
| **IPv6 Link-Local** | `fe80::535d:7c8d:e5cf:dacb/64` | Dirección de enlace local generada para la interfaz `tun1` |

---

## 📌 Conclusiones

- La importación del archivo `.ovpn` en **GNOME NetworkManager** simplifica la configuración al extraer automáticamente el certificado CA, el certificado de cliente y la clave privada para la autenticación **TLS**.
- Al establecer el túnel OpenVPN mediante **TCP/443**, todo el tráfico saliente se cifra (`AES-256-CBC`) y se enruta a través de la nueva interfaz virtual `tun1` (`10.102.129.178`), haciendo que la **IP pública visible en Internet** pase a ser la del servidor VPN (`144.217.253.149`).
- De esta forma se consigue proteger la privacidad de la conexión en redes no confiables y ocultar la dirección IP real del cliente.
