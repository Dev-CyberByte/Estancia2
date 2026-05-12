# Manual Técnico — Configuración de VLANs en Switch Cisco SG200-18

> Parte del repositorio [estancia-redes-vlans](../README.md)  
> Basado en implementación real en entorno de producción — datos anonimizados

---

## Introducción

Este manual describe el procedimiento para configurar VLANs en un switch **Cisco Small Business SG200-18**. Este modelo no cuenta con puerto de consola serial, por lo que toda la administración se realiza mediante su **interfaz gráfica (GUI) vía navegador web**.

Está orientado a técnicos de TI que realizan actividades de segmentación de red, actualización de topologías, administración de accesos por área y verificación de conectividad.

---

## Requisitos previos

**Equipo necesario:**
- Switch Cisco SG200-18 (con o sin configuración previa)
- Computadora o laptop con tarjeta Ethernet
- Cable RJ-45 Cat5e o Cat6
- Navegador web (Chrome, Firefox o Edge)

**Parámetros de fábrica del switch:**

| Parámetro | Valor |
|-----------|-------|
| IP por defecto | `192.168.1.254` |
| Máscara | `255.255.255.0` |
| Usuario | `cisco` |
| Contraseña | `cisco` |

> ⚠️ Si el switch no responde en `192.168.1.254`, probablemente tiene configuración previa. Mantener el botón **RESET** presionado 10–15 segundos para restaurar valores de fábrica.

---

## 1. Acceso a la interfaz de administración

### 1.1 Conexión física

1. Conectar un extremo del cable Ethernet a la computadora.
2. Conectar el otro extremo a cualquiera de los **puertos 1–18** del switch.
3. Verificar que el LED del puerto quede encendido (link activo).

### 1.2 Configurar IP estática en la computadora

Asignar manualmente una IP en el mismo segmento que el switch:

| Campo | Valor |
|-------|-------|
| IP del equipo | `192.168.1.10` (o cualquier .x distinto de .254) |
| Máscara | `255.255.255.0` |
| Gateway | `192.168.1.254` (opcional) |

> No usar `.254` — está reservado para el switch.

### 1.3 Ingresar a la GUI

1. Abrir el navegador y acceder a: `http://192.168.1.254`
2. Iniciar sesión con las credenciales por defecto: `cisco / cisco`
3. En el primer acceso, el sistema solicitará **cambiar la contraseña obligatoriamente**.
   - Usar mínimo 8 caracteres con letras, números y símbolos.

> **¿Por qué cambiar la contraseña?** Evita accesos no autorizados a la interfaz de gestión del switch.

---

## 2. Módulo de administración de VLANs

Desde el panel principal, el módulo VLAN está disponible en:

**`VLAN Management`**

Submenús disponibles:

| Submenú | Función |
|---------|---------|
| Default VLAN Settings | Ver/editar VLAN nativa y parámetros por defecto |
| **Create VLAN** | Crear y nombrar nuevas VLANs |
| **Interface Settings** | Configurar modo de cada puerto (Access / Trunk) |
| **Port to VLAN** | Asignar puertos a VLANs manualmente |
| Port VLAN Membership | Ver pertenencia actual de puertos |
| Voice VLAN | Configurar VLAN para teléfonos IP / VoIP |

---

## 3. Creación de VLANs

Navegar a **`VLAN Management → Create VLAN`**

### Pasos

1. Hacer clic en **Add** o **Create**.
2. Ingresar los datos:
   - **VLAN ID:** número identificador (ej. `10`, `20`, `30`...)
   - **VLAN Name:** nombre descriptivo (ej. `ADMINISTRACION`, `DOCENTES`, `ALUMNOS`)
3. Hacer clic en **Apply** para guardar.
4. Repetir hasta registrar todas las VLANs del plan.

### Ejemplo de VLANs creadas

| VLAN ID | Nombre | Propósito |
|---------|--------|-----------|
| 10 | ADMINISTRACION | Personal administrativo |
| 20 | DOCENTES | Área de profesores |
| 30 | ALUMNOS | Salones y laboratorios |
| 40 | CCTV | Cámaras de videovigilancia |
| 50 | WIFI | Red inalámbrica institucional |
| 99 | NATIVA | VLAN nativa / administración |

**Buenas prácticas:**
- Usar nombres descriptivos y estandarizados (`VLAN-10_Admin`)
- Documentar ID, nombre y rango IP de cada VLAN
- Evitar usar VLAN 1 para tráfico de usuario; reservarla como nativa o para administración

---

## 4. Asignación de puertos a VLANs

Navegar a **`VLAN Management → Interface Settings`**

### Modos de puerto disponibles

**Modo Access**
- Conecta un solo dispositivo final (PC, impresora, cámara IP, AP)
- El puerto pertenece exclusivamente a **una VLAN**
- Uso: conexiones de usuarios finales

**Modo Trunk**
- Transporta tramas de **múltiples VLANs** en un solo enlace
- Uso: interconexión entre switches, o entre switch y router

### Configuración recomendada

| Puerto | Modo | VLAN |
|--------|------|------|
| Puerto 1 | Trunk | Todas las VLANs (uplink hacia switch core o router) |
| Puerto 2 | Access | VLAN 10 — Administración |
| Puerto 3 | Access | VLAN 20 — Docentes |
| Puerto 4 | Access | VLAN 30 — Alumnos |
| Puertos 5–7 | Access | VLAN 40 — CCTV |
| Puerto 8 | Trunk | VLAN 50 — AP con múltiples SSID |

> **Nota:** Los Access Points que transmiten múltiples SSID deben colocarse en **puertos Trunk**.

---

## 5. Configuración de Access Points

Cuando se reemplazan routers o se reconfiguran redes WiFi, es necesario actualizar las IPs de los Access Points.

**Pasos:**

1. Conectar el AP directamente a la laptop (sin switch intermedio).
2. Asignar IP estática en el rango del AP.
3. Acceder a la GUI del AP vía navegador.
4. Cambiar:
   - IP estática del AP
   - Máscara y gateway
   - VLAN de administración (si aplica)
5. Guardar configuración.
6. Reconectar el AP al switch en el **puerto VLAN correcto**.

---

## 6. Guardar la configuración permanentemente

> ⚠️ La configuración en "Running Config" se pierde al reiniciar el equipo si no se guarda.

Ir a: **`Administration → File Management → Copy/Save Configuration`**

- Seleccionar: **Running Configuration → Startup Configuration**
- Presionar **Apply**

Esto asegura que la configuración **persista tras un reinicio**.

---

## 7. Verificación y troubleshooting

### Validación de puertos

1. Revisar cada puerto en **`VLAN Management → Interface Settings`** — confirmar modo y VLAN asignada.
2. Revisar listado de VLANs en **`VLAN Management → Create VLAN`**.

### Pruebas de conectividad

1. Conectar una laptop al puerto que se desea verificar.
2. Configurar IP dentro del rango de la VLAN asignada.
3. Ejecutar:

```bash
ping [gateway de la VLAN]        # Verificar capa 3
ping [otra IP del mismo segmento] # Verificar capa 2
```

### Identificar qué puerto alimenta cada salón o área

Cuando se desconoce el mapeo físico de puertos:

1. Conectar laptop en el salón o área.
2. Revisar en **`Status → Port Status`** qué puerto aparece como "Up".
3. Documentar la ubicación física.
4. Repetir en todas las áreas hasta completar la topología.

### Cableado estructurado

- Usar cable Cat5e o superior.
- Seguir estándar **TIA/EIA-568B** para ponchado.
- Probar continuidad con tester de cable.
- Etiquetar los cables para facilitar futuras revisiones.

---

## Flujo resumido de configuración

```
1. Conectar laptop al switch
2. Configurar IP estática en la laptop (mismo segmento que el switch)
3. Acceder a GUI → http://192.168.1.254
4. Cambiar contraseña de acceso
5. VLAN Management → Create VLAN → Crear todas las VLANs
6. VLAN Management → Interface Settings → Asignar modos y VLANs a puertos
7. Administration → File Management → Guardar Running → Startup
8. Verificar conectividad con ping desde cada segmento
```

---

*Parte del proyecto: [Optimización de Red Institucional con VLANs](../README.md)*
