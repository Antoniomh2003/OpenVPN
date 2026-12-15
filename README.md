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

Una vez verificados los datos, se pulsa en **Aplicar** para guardar el perfil y se activa la conexión desde el panel rápido de red de GNOME:

<div align="center">
  <img src="./img/estado-vpn-conectada-gnome.png" alt="Panel rápido de GNOME mostrando la VPN vpnbook-ca149-tcp443 activa" width="360">
  <p><em>Figura 3: Conexión VPN <code>vpnbook-ca149-tcp443</code> activada desde el menú rápido de Ubuntu (GNOME).</em></p>
</div>

---

## ✅ Pruebas y verificación

Al activar la conexión OpenVPN se producen dos cambios clave en el direccionamiento de red del equipo: cambia la **IP pública** con la que salimos a Internet y se crea una **nueva interfaz virtual** con una IP privada dentro del túnel VPN.

### 1. Cambio de dirección IP pública (antes y después)

Antes de activar la VPN, el equipo sale a Internet con la dirección IP pública real de la red local (**`80.31.44.195`**). Al conectar la VPN, esa dirección queda oculta y el tráfico pasa a salir con la IP del servidor **VPNBook CA149 (`144.217.253.149`)**, coincidiendo con la pasarela configurada en el perfil:

#### Antes de la VPN (`80.31.44.195`)

<div align="center">
  <img src="./img/ip-publica-antes-vpn.png" alt="IP pública real del equipo antes de activar la VPN: 80.31.44.195" width="750">
  <p><em>Figura 4: Dirección IP pública original antes de conectarse a la VPN (<code>80.31.44.195</code>).</em></p>
</div>

#### Después de la VPN (`144.217.253.149` 🇨🇦)

<div align="center">
  <img src="./img/ip-publica-vpn.png" alt="Verificación de la nueva IP pública asignada por la VPN: 144.217.253.149" width="750">
  <p><em>Figura 5: Nueva dirección IP pública de salida a través del servidor VPN 🇨🇦 (<code>144.217.253.149</code>).</em></p>
</div>

### 2. Comparativa antes y después en el equipo (`ip a`): `eno1` vs `tun1`

Al ejecutar `ip a` antes y después de activar la VPN, observamos cómo la interfaz física del equipo (`eno1`) mantiene su configuración en la red local, mientras que OpenVPN levanta una **nueva interfaz virtual punto a punto (`tun1`)** con una IP privada propia dentro del túnel VPN:

#### Antes de la VPN — Interfaz física (`eno1`)

<div align="center">
  <img src="./img/interfaz-eno1-antes-vpn.png" alt="Salida de ip a antes de activar la VPN mostrando la interfaz física eno1 con la IP 172.26.20.6/16" width="800">
  <p><em>Figura 6: Interfaz de red local <code>eno1</code> antes de conectarse a la VPN (<code>172.26.20.6/16</code>).</em></p>
</div>

#### Después de la VPN — Nueva interfaz virtual (`tun1`)

<div align="center">
  <img src="./img/interfaz-tun1-ip.png" alt="Salida del comando ip a mostrando la interfaz virtual tun1 con la IP 10.102.129.178" width="800">
  <p><em>Figura 7: Nueva interfaz virtual <code>tun1</code> creada por OpenVPN tras activar el túnel (<code>10.102.129.178</code>).</em></p>
</div>

| Característica | Antes de la VPN (`eno1`) | Con la VPN activa (`tun1`) |
| :--- | :--- | :--- |
| **Tipo de interfaz** | Ethernet física (`BROADCAST, MULTICAST`) | Túnel virtual de capa 3 (`POINTOPOINT, NOARP`) |
| **Dirección MAC** | `f4:b5:20:40:51:a4` | Ninguna (`link/none`, trabaja en capa 3) |
| **Dirección IPv4** | `172.26.20.6/16` (red local DHCP) | `10.102.129.178` (`peer 10.102.129.177/32`) |
| **Dirección IPv6 Link-Local** | `fe80::f6b5:20ff:fe40:51a4/64` | `fe80::535d:7c8d:e5cf:dacb/64` |
| **IP pública de salida** | `80.31.44.195` (ISP local 🇪🇸) | `144.217.253.149` (🇨🇦 VPNBook Canadá) |

### 3. Pruebas de conectividad y latencia (`ping`)

Para comprobar tanto la **resolución DNS** como la **conectividad directa por IP** a través del túnel VPN, se realizan dos pruebas de `ping`:

#### a) Conectividad con resolución de nombres (`google.es`)

<div align="center">
  <img src="./img/prueba-ping-vpn.png" alt="Prueba de conectividad con ping -c 4 google.es a través de la VPN" width="800">
  <p><em>Figura 8: Resultado de <code>ping -c 4 google.es</code> con la VPN 🇨🇦 activa.</em></p>
</div>

#### b) Conectividad directa por dirección IP (`1.1.1.1`)

<div align="center">
  <img src="./img/prueba-ping-1111.png" alt="Prueba de conectividad con ping -c 4 1.1.1.1 a través de la VPN" width="800">
  <p><em>Figura 9: Resultado de <code>ping -c 4 1.1.1.1</code> (Cloudflare DNS) con la VPN 🇨🇦 activa.</em></p>
</div>

| Destino | Paquetes (Env. / Rec.) | Pérdida | Latencia (`min / avg / max`) | Observación |
| :--- | :---: | :---: | :---: | :--- |
| `google.es` (`142.251.107.94`) | 4 / 3 | `25%` | `140.6 / 958.0 / 1872.0 ms` | Resolución DNS y salida a Internet correctas |
| `1.1.1.1` (Cloudflare) | 4 / 4 | `0%` | `822.2 / 2104.6 / 2904.6 ms` | Conectividad IP directa estable (`0%` pérdida) |

> [!NOTE]
> El aumento de latencia observado en ambas pruebas es el comportamiento esperado al enrutar el tráfico hasta un servidor público gratuito en 🇨🇦 Canadá a través de **TCP/443**, debido a la distancia geográfica, el cifrado del túnel y la carga compartida del servidor.

### 4. Geolocalización de la IP pública por terminal (`curl`)

Mediante `curl ifconfig.me` y `curl ipinfo.io` confirmamos desde la terminal tanto la IP pública de salida como su ubicación geográfica en 🇨🇦 **Canadá**:

<div align="center">
  <img src="./img/geolocalizacion-ipinfo-canada.png" alt="Comprobación de IP pública y geolocalización en Canadá mediante curl ifconfig.me y curl ipinfo.io" width="800">
  <p><em>Figura 10: Verificación de IP pública y geolocalización (Beauharnois, Quebec, 🇨🇦 CA) con <code>curl ifconfig.me</code> y <code>curl ipinfo.io</code>.</em></p>
</div>

| Campo (`ipinfo.io`) | Valor |
| :--- | :--- |
| **IP pública** | `144.217.253.149` |
| **Hostname** | `ns541368.ip-144-217-253.net` |
| **Ciudad / Región** | Beauharnois, Quebec |
| **País** | 🇨🇦 `CA` (Canadá) |
| **Proveedor / ASN** | `AS16276 OVH SAS` |
| **Zona horaria** | `America/Toronto` |

### 5. Análisis de la tabla de rutas (`ip route`)

Para comprobar a nivel de enrutamiento por qué todo el tráfico de Internet sale por el túnel VPN, ejecutamos `ip route` con la conexión activa:

<div align="center">
  <img src="./img/tabla-rutas-ip-route.png" alt="Salida del comando ip route mostrando la ruta por defecto prioritaria por tun1 con metric 50" width="800">
  <p><em>Figura 11: Tabla de enrutamiento del equipo (<code>ip route</code>) con la VPN 🇨🇦 activa.</em></p>
</div>

Las tres rutas clave que demuestran el funcionamiento del túnel son:

1. **`default via 10.102.129.105 dev tun1 proto static metric 50`**: nueva ruta por defecto creada por OpenVPN (`redirect-gateway`). Al tener una **métrica menor (`50`)** que la interfaz física, toma prioridad absoluta para todo el tráfico saliente hacia Internet.
2. **`default via 172.26.0.1 dev eno1 proto dhcp src 172.26.20.6 metric 100`**: ruta por defecto original de la red local, que se mantiene en segundo plano con menor prioridad (`metric 100`).
3. **`144.217.253.149 via 172.26.0.1 dev eno1 proto static metric 50`**: ruta específica hacia la IP pública del servidor VPNBook saliendo por `eno1`. Es imprescindible para **evitar bucles de enrutamiento**, permitiendo que los paquetes ya cifrados del túnel lleguen al servidor VPN a través de la red física.

---

## 📌 Conclusiones

- La importación del archivo `.ovpn` en **GNOME NetworkManager** simplifica la configuración al extraer automáticamente el certificado CA, el certificado de cliente y la clave privada para la autenticación **TLS**.
- Al establecer el túnel OpenVPN mediante **TCP/443**, todo el tráfico saliente se cifra (`AES-256-CBC`) y se enruta a través de la nueva interfaz virtual `tun1` (`10.102.129.178`), haciendo que la **IP pública visible en Internet** pase a ser la del servidor VPN (`144.217.253.149`).
- De esta forma se consigue proteger la privacidad de la conexión en redes no confiables y ocultar la dirección IP real del cliente.
