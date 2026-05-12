# Plan de Direccionamiento IP — Red Institucional Segmentada

> Parte del repositorio [estancia-redes-vlans](../README.md)  
> Diseño de subnetting y asignación de VLANs para red educativa — datos anonimizados

---

## Topología general

```
                         INTERNET
                             │
                      [ ROUTER/ISP ]
                      WAN: IP pública
                      LAN: 10.0.0.1/24
                             │
                   ┌─────────────────────┐
                   │   SW-CORE           │
                   │   Cisco SG200-18    │
                   │   (Data Center)     │
                   │   10.0.99.2/24      │
                   └──────────┬──────────┘
                              │ Enlace Trunk (802.1Q)
                              │ VLANs: 10,20,30,40,50,99
                   ┌──────────┴──────────┐
              [SW-DIST-01]          [SW-DIST-02]
              Distribución A        Distribución B
                    │                     │
         ┌──────────┘              ┌──────┘
   [SW-ACC-01]  [SW-ACC-02]  [SW-ACC-03] ... [SW-ACC-07]
   Área Admin   Docentes      Salones C–G
```

---

## Plan de VLANs y subnetting

| VLAN | Nombre | Red | Máscara | Gateway | DHCP Pool | Broadcast |
|------|--------|-----|---------|---------|-----------|-----------|
| 10 | ADMINISTRACION | 10.0.10.0 | /24 | 10.0.10.1 | 10.0.10.20–100 | 10.0.10.255 |
| 20 | DOCENTES | 10.0.20.0 | /24 | 10.0.20.1 | 10.0.20.20–150 | 10.0.20.255 |
| 30 | ALUMNOS | 10.0.30.0 | /24 | 10.0.30.1 | 10.0.30.20–200 | 10.0.30.255 |
| 40 | CCTV | 10.0.40.0 | /24 | 10.0.40.1 | 10.0.40.20–50 | 10.0.40.255 |
| 50 | WIFI | 10.0.50.0 | /24 | 10.0.50.1 | 10.0.50.20–200 | 10.0.50.255 |
| 99 | NATIVA | 10.0.99.0 | /24 | 10.0.99.1 | Estático | 10.0.99.255 |

---

## Asignación de puertos — SW-CORE

| Puerto | Modo | VLAN | Dispositivo conectado |
|--------|------|------|-----------------------|
| 1 | Trunk | 10,20,30,40,50,99 | Enlace hacia router |
| 2 | Trunk | 10,20,30,40,50,99 | SW-DIST-01 |
| 3 | Trunk | 10,20,30,40,50,99 | SW-DIST-02 |
| 4–6 | Access | 40 | Cámaras CCTV Data Center |
| 7 | Trunk | 50 | Access Point principal |
| 8 | Access | 99 | Administración switch |
| 9–18 | Sin asignar | — | Disponibles |

## Asignación de puertos — Switches de acceso (ejemplo SW-ACC-01)

| Puerto | Modo | VLAN | Dispositivo |
|--------|------|------|-------------|
| 1 | Trunk | todas | Uplink hacia SW-CORE |
| 2–10 | Access | 10 | PCs Administración |
| 11–16 | Access | 20 | PCs Docentes |
| 17 | Trunk | 50 | Access Point |
| 18 | Sin asignar | — | Disponible |

---

## IPs estáticas reservadas (fuera del pool DHCP)

| Dispositivo | IP | VLAN |
|------------|-----|------|
| Router/Gateway | 10.0.x.1 | Cada VLAN |
| SW-CORE | 10.0.99.2 | 99 |
| Servidor DHCP/DNS | 10.0.10.5 | 10 |
| Impresoras | 10.0.x.10–19 | Por área |
| Cámaras CCTV | 10.0.40.10–19 | 40 |

---

## Buenas prácticas aplicadas

- IPs `.1` reservadas para gateways en cada subred
- IPs `.2–.19` reservadas para infraestructura fija (servidores, impresoras, cámaras)
- Pool DHCP arranca en `.20` para evitar conflictos con dispositivos estáticos
- VLAN 99 usada como VLAN nativa y de administración de switches
- VLAN 1 no utilizada para tráfico de usuario (buena práctica de seguridad)
- Tiempos de lease diferenciados: dispositivos fijos (7 días), usuarios (24 hrs), WiFi (1 hr)

---

*Parte del proyecto: [Optimización de Red Institucional con VLANs](../README.md)*
