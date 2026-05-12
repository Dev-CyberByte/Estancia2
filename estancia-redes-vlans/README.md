# Optimización de Red Institucional — Segmentación con VLANs en Switches Cisco

> Proyecto de infraestructura de red desarrollado durante Estancia Profesional II  
> Ingeniería en Tecnologías de la Información · 7° Cuatrimestre  
> **Autor:** Juan Pablo Olivares Pérez · [@Dev-CyberByte](https://github.com/Dev-CyberByte)

---

## 📌 Descripción del proyecto

Diseño e implementación de la segmentación lógica de red en una institución educativa, mediante la configuración de VLANs en switches Cisco, con el objetivo de:

- Fortalecer la **seguridad** aislando segmentos de red por área
- Mejorar el **desempeño** reduciendo dominios de broadcast
- Facilitar la **administración centralizada** de los recursos tecnológicos
- Implementar **direccionamiento dinámico (DHCP)** por VLAN

> ⚠️ **Nota de confidencialidad:** Los datos específicos de la institución (IPs reales, nombres de equipos, credenciales) han sido anonimizados. Los rangos de red y nombres de áreas son representativos del diseño implementado.

---

## 🏗️ Arquitectura de la red

### Topología jerárquica implementada

```
                    [ Router / Gateway ]
                           │
                    [ SW-CORE (Data Center) ]
                    Switch administrable central
                           │ (Enlace Trunk)
          ┌────────────────┼────────────────┐
          │                │                │
    [SW-DEPT-01]     [SW-DEPT-02]     [SW-DEPT-03 ... 07]
    Departamento A   Departamento B   Departamentos C–G
    (Puertos Access) (Puertos Access) (Puertos Access)
```

| Componente | Descripción |
|-----------|-------------|
| Switch core | 1 switch administrable Cisco SG200-18 (Data Center) |
| Switches de acceso | 7 switches por departamento/área |
| Enlace troncal | 1 enlace trunk entre core y switch de distribución |
| Usuarios aprox. | 50–150 dispositivos |
| Access Points | Configurados por VLAN en puertos trunk |

---

## 📋 Plan de VLANs

| VLAN ID | Nombre | Red | Propósito |
|---------|--------|-----|-----------|
| 10 | ADMINISTRACION | 10.0.10.0/24 | Personal administrativo |
| 20 | DOCENTES | 10.0.20.0/24 | Área de profesores |
| 30 | ALUMNOS | 10.0.30.0/24 | Salones y laboratorios |
| 40 | CCTV | 10.0.40.0/24 | Cámaras de seguridad |
| 50 | WIFI | 10.0.50.0/24 | Red inalámbrica |
| 99 | NATIVA | 10.0.99.0/24 | VLAN nativa / administración switch |

---

## 📁 Contenido del repositorio

```
estancia-redes-vlans/
├── README.md                          ← Este archivo
├── docs/
│   ├── manual-vlans-sg200.md          ← Manual técnico de configuración de VLANs
│   └── plan-direccionamiento.md       ← Plan de VLANs y subnetting
└── labs/
    └── lab-dhcp-linux.md              ← Configuración de servidor DHCP en Linux
```

---

## 🛠️ Tecnologías utilizadas

- Cisco SG200-18 (Switch Small Business — administración vía GUI web)
- Protocolo IEEE 802.1Q (VLANs y enlaces trunk)
- DHCP (ISC DHCP Server en Linux)
- Cableado estructurado Cat5e/Cat6 — estándar TIA/EIA-568B
- Herramientas: navegador web, tester de cable, ping/traceroute

---

## 📚 Fases del proyecto

| Fase | Actividad | Duración |
|------|-----------|----------|
| 1 | Examinación del rack de red existente | Semana 1 |
| 2–3 | Diagnóstico inicial y documentación de la red | Semanas 2–3 |
| 4 | Diseño del plan de segmentación | Semanas 4–5 |
| 5–6 | Planificación de DHCP por VLAN | Semanas 6–7 |
| 7 | Asignación de políticas de acceso entre VLANs | Semanas 7–8 |
| 8–9 | Configuración de switches Cisco | Semanas 9–10 |
| 10 | Asignación de puertos a cada VLAN | Semana 10 |
| 11 | Configuración de enlaces troncales | Semana 11 |
| 12 | Validación y pruebas de red | Semanas 11–12 |
| 13 | Documentación y entrega final | Semanas 12–13 |

---

## ✅ Resultados

- Red segmentada en 6 VLANs funcionales con aislamiento por área
- Configuración de enlaces trunk entre switches
- Servidor DHCP activo con alcances por VLAN
- Access points configurados en puertos trunk con SSID por VLAN
- Topología documentada completamente
- Reducción del dominio de broadcast por segmento

---

*Juan Pablo Olivares Pérez · Ingeniería en TI · 2025*
