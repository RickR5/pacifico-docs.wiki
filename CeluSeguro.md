# 📱 CeluSeguro

> **Core:** Monokera | **Estado:** `Producción`

---

### 1. Identificación y Enrutamiento
* **Identificador (`nomplat`):** `identificador_poliza`
* **URL generada:** `https://pacificoqa.sybven.com:8182/...`
* **Base de datos:** `DB_Seguros`
* **Tabla:** `Tabla_Celu`

**Reglas de Negocio:**
1. El JSON de la petición debe incluir obligatoriamente el campo `nomplat`.
2. El valor de *Póliza madre* debe coincidir exactamente con `numerocertificado`.

---

### 2. Responsables
| Rol | Nombre y Área |
| :--- | :--- |
| **Responsable Técnico (PDF)** | Área de Arquitectura / Integraciones |
| **Responsable Funcional (Carga)** | Área de Operaciones y Emisión |

---

### 3. Estructura de Datos (JSON)

```json
{
  "nomplat": "CeluSeguro",
  "numeroDocumento": "12345678",
  "numeroCertificado": "POL-998877",
  "monto": 150.00,
  "fechaEmision": "2026-11-06"
}# 📱 CeluSeguro

> **Core:** Monokera | **Estado:** `Producción`

---

### 1. Identificación y Enrutamiento
* **Identificador (`nomplat`):** `identificador_poliza`
* **URL generada:** `https://pacificoqa.sybven.com:8182/...`
* **Base de datos:** `DB_Seguros`
* **Tabla:** `Tabla_Celu`

**Reglas de Negocio:**
1. El JSON de la petición debe incluir obligatoriamente el campo `nomplat`.
2. El valor de *Póliza madre* debe coincidir exactamente con `numerocertificado`.

---

### 2. Responsables
| Rol | Nombre y Área |
| :--- | :--- |
| **Responsable Técnico (PDF)** | Área de Arquitectura / Integraciones |
| **Responsable Funcional (Carga)** | Área de Operaciones y Emisión |

---

### 3. Estructura de Datos (JSON)

```json
{
  "nomplat": "CeluSeguro",
  "numeroDocumento": "12345678",
  "numeroCertificado": "POL-998877",
  "monto": 150.00,
  "fechaEmision": "2026-11-06"
}