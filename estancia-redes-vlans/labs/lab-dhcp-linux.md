# Lab — Servidor DHCP en Linux (ISC DHCP Server)

> Parte del repositorio [estancia-redes-vlans](../README.md)  
> Configuración de DHCP dinámico por VLAN en servidor Linux Ubuntu/Debian

---

## Introducción

Un servidor DHCP centraliza la asignación de direcciones IP a los dispositivos de la red. En entornos segmentados con VLANs, se configuran **alcances (pools) por VLAN**, de modo que cada segmento recibe IPs, gateway y DNS automáticamente.

En este lab se usa **ISC DHCP Server** sobre Linux, conectado a la red a través de la interfaz que da hacia el switch core.

---

## 1. Preparación del servidor

### 1.1 Cambiar el nombre del host

```bash
sudo hostnamectl set-hostname servidor-dhcp
# Ingresar contraseña cuando se solicite
```

### 1.2 Actualizar repositorios e instalar el servicio

```bash
sudo apt-get update
sudo apt-get install isc-dhcp-server -y
```

---

## 2. Verificar el estado del servicio

```bash
# Ver si el servicio está activo
service isc-dhcp-server status

# Ver logs del servicio en tiempo real
grep dhcp /var/log/syslog
```

---

## 3. Configurar la interfaz de red del servidor

Antes de editar la configuración, identificar el nombre de la tarjeta de red:

```bash
ip a
# Buscar la interfaz conectada al switch, por ejemplo: eth0, enp3s0, ens33
```

### 3.1 Hacer copia de seguridad del archivo original

```bash
sudo cp /etc/default/isc-dhcp-server /etc/default/isc-dhcp-server.bak

# Verificar que se creó la copia
ls /etc/default/isc-dhcp-server*
```

### 3.2 Editar el archivo de configuración de interfaz

```bash
sudo nano /etc/default/isc-dhcp-server
```

Dentro del archivo, establecer la interfaz de red en la línea `INTERFACESv4`:

```bash
# Reemplazar eth0 por el nombre real de la tarjeta
INTERFACESv4="eth0"
INTERFACESv6=""
```

Guardar con `Ctrl + O`, salir con `Ctrl + X`.

---

## 4. Configurar los alcances DHCP por VLAN

El archivo principal de configuración es `/etc/dhcp/dhcpd.conf`.

### 4.1 Hacer copia de seguridad

```bash
sudo cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak
```

### 4.2 Editar la configuración

```bash
sudo nano /etc/dhcp/dhcpd.conf
```

### 4.3 Configuración ejemplo — alcances por VLAN

```bash
# Configuración global
default-lease-time 86400;       # 24 horas en segundos
max-lease-time 172800;          # 48 horas máximo
authoritative;                  # Este servidor es el DHCP autorizado en la red

# ─── VLAN 10 — Administración ───────────────────────────────────────────────
subnet 10.0.10.0 netmask 255.255.255.0 {
    range 10.0.10.20 10.0.10.100;
    option routers 10.0.10.1;
    option domain-name-servers 8.8.8.8, 8.8.4.4;
    option domain-name "empresa.local";
    default-lease-time 86400;
}

# ─── VLAN 20 — Docentes ─────────────────────────────────────────────────────
subnet 10.0.20.0 netmask 255.255.255.0 {
    range 10.0.20.20 10.0.20.150;
    option routers 10.0.20.1;
    option domain-name-servers 8.8.8.8, 8.8.4.4;
    default-lease-time 86400;
}

# ─── VLAN 30 — Alumnos ──────────────────────────────────────────────────────
subnet 10.0.30.0 netmask 255.255.255.0 {
    range 10.0.30.20 10.0.30.200;
    option routers 10.0.30.1;
    option domain-name-servers 8.8.8.8, 8.8.4.4;
    default-lease-time 43200;   # 12 horas para usuarios temporales
}

# ─── VLAN 40 — CCTV ─────────────────────────────────────────────────────────
subnet 10.0.40.0 netmask 255.255.255.0 {
    range 10.0.40.20 10.0.40.50;
    option routers 10.0.40.1;
    option domain-name-servers 8.8.8.8;
    default-lease-time 604800;  # 7 días para dispositivos fijos
}

# ─── VLAN 50 — WiFi ─────────────────────────────────────────────────────────
subnet 10.0.50.0 netmask 255.255.255.0 {
    range 10.0.50.20 10.0.50.200;
    option routers 10.0.50.1;
    option domain-name-servers 8.8.8.8, 8.8.4.4;
    default-lease-time 3600;    # 1 hora para usuarios WiFi
}
```

---

## 5. Reiniciar y verificar el servicio

```bash
# Reiniciar el servicio
sudo systemctl restart isc-dhcp-server

# Verificar que esté activo y sin errores
sudo systemctl status isc-dhcp-server

# Ver asignaciones activas (leases)
cat /var/lib/dhcp/dhcpd.leases

# Ver logs en tiempo real
sudo tail -f /var/log/syslog | grep dhcp
```

---

## 6. Verificar que los clientes reciben IP

Desde una PC conectada en cada VLAN:

```bash
# Windows
ipconfig /release
ipconfig /renew
ipconfig

# Linux
sudo dhclient -r eth0
sudo dhclient eth0
ip a
```

Verificar que la IP asignada esté dentro del rango correcto para la VLAN del puerto.

---

## 7. Troubleshooting DHCP

| Síntoma | Posible causa | Acción |
|---------|---------------|--------|
| Cliente no recibe IP | Servicio caído | `systemctl status isc-dhcp-server` |
| IP fuera del rango esperado | Puerto en VLAN incorrecta | Verificar asignación en el switch |
| Error al iniciar el servicio | Error de sintaxis en `dhcpd.conf` | `dhcpd -t -cf /etc/dhcp/dhcpd.conf` |
| Conflicto de IPs | IP asignada manualmente coincide con el pool | Excluir IPs fijas del range |

```bash
# Validar sintaxis del archivo de configuración antes de reiniciar
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf

# Ver conflictos detectados por el servidor
grep -i "conflict\|DHCPNAK" /var/log/syslog
```

---

## Flujo resumido

```
1. Instalar isc-dhcp-server
2. Identificar interfaz de red del servidor
3. Configurar la interfaz en /etc/default/isc-dhcp-server
4. Definir alcances por VLAN en /etc/dhcp/dhcpd.conf
5. Reiniciar el servicio
6. Verificar desde clientes en cada VLAN
```

---

*Parte del proyecto: [Optimización de Red Institucional con VLANs](../README.md)*
