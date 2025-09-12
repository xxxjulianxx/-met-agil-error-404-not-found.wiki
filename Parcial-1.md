# Sprint 0 – Planeación Inicial del Proyecto de Plataforma Digital

##  Objetivo
Definir el backlog inicial, estimar capacidad del equipo, determinar la velocidad, priorizar historias de usuario y construir el plan de entregas de la **primera versión de la plataforma digital**.

---

##  Equipo de Desarrollo
- **1 Senior Developer** – 60% dedicación  
- **2 Mid Developers** – 80% dedicación cada uno  
- **1 Junior Developer** – 100% dedicación  

**Capacidad relativa del equipo (por sprint de 2 semanas):**
- Senior: 0.6  
- Mid 1: 0.8  
- Mid 2: 0.8  
- Junior: 1.0  

**Total capacidad = 3.2 (equivalente a 3,2 FTE)**  

---

##  Historias de Usuario - Plataforma Digital

| ID   | Historia de Usuario                                                                 | Criterios de Aceptación                                                                                                                                                                                                                                       | Prioridad |
|------|--------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| HU1  | Como usuario, quiero registrarme en el portal para acceder a mis productos y servicios. | - Valida correo único.<br>- Contraseña segura.<br>- Envía correo de confirmación.                                                                                                                                                                               | Alta      |
| HU2  | Como usuario, quiero iniciar sesión de forma segura para proteger mis datos.          | - Autenticación en 2 pasos utilizando el correo con el que se realizó el registro.<br>- Bloqueo tras 3 intentos fallidos.<br>- Permite recuperar contraseña.<br>- Permite cambiar el correo.                                                                  | Alta      |
| HU3  | Como usuario, quiero actualizar mis datos personales para mantener mi información al día. | - Cambios reflejados en la base de datos.<br>- Se enviará una notificación por correo de cambios guardados (como el correo o el número de teléfono).                                                                                                           | Media     |
| HU4  | Como usuario, quiero consultar mi saldo y últimos movimientos para conocer el estado de mi cuenta. | - Muestra saldo actualizado y 10 últimos movimientos.<br>- Cada movimiento incluye fecha, hora, concepto y monto.                                                                                                                                              | Alta      |
| HU5  | Como usuario, quiero realizar pagos en línea para agilizar mis transacciones.         | - Permite ingresar monto y destino.<br>- Genera comprobante descargable en PDF.<br>- Envía notificación en tiempo real (SMS o push) al confirmar pago.<br>- Muestra resumen de la transacción antes de confirmar (monto, origen, destino, concepto).          | Alta      |
| HU6  | Como usuario, quiero transferir fondos a cuentas frecuentes para ahorrar tiempo.      | - Permite guardar cuentas como "frecuentes".<br>- Muestra resumen de la transferencia antes de confirmar (monto, origen, destino, concepto).                                                                                                                  | Alta      |
| HU7  | Como usuario, quiero recibir notificaciones de mis operaciones para tener mayor confianza. | - Notificaciones visibles en el portal y por correo.<br>- Incluyen fecha y monto.                                                                                                                                                                             | Media     |
| HU8  | Como usuario, quiero acceder a soporte en línea para resolver dudas rápidamente.      | - Chat o formulario de tickets.<br>- El sistema muestra un tiempo estimado de respuesta.<br>- Si el contacto es fuera de horario, se dirige automáticamente al formulario de tickets.                                                                          | Alta      |
| HU9  | Como usuario, quiero ver el estado de mis incidentes reportados para conocer su progreso. | - Lista de tickets con estado y fecha de última actualización.<br>- Posibilidad de ver historial completo de conversaciones.<br>- Cada ticket muestra estado actual (Abierto, En progreso, Resuelto, Cerrado).                                                 | Media     |
| HU10 | Como administrador, quiero ver la base de usuarios registrados para monitorear la plataforma. | - Tabla con filtros por estado (activo, inactivo, bloqueado) y rango de fechas.<br>- Cada fila muestra nombre, correo, fecha de registro y estado actual.                                                                                                     | Media     |
| HU11 | Como administrador, quiero bloquear o reactivar cuentas para mantener la seguridad.  | - Registra actividad administrativa.<br>- Si una cuenta es bloqueada, el sistema envía notificación al usuario afectado.<br>- El administrador puede revertir el bloqueo o la reactivación.                                                                  | Alta      |
| HU12 | Como administrador, quiero generar reportes de actividad para tomar decisiones rápidas. | - Exportar reportes en PDF y Excel.<br>- Filtros por rango de fechas.<br>- Los reportes incluyen gráficas y tablas para facilitar análisis.                                                                                                                    | Baja      |



---

### Soporte y seguimiento
9. **Canal de soporte en línea**  
   Como **cliente**, quiero abrir tickets de soporte en línea para resolver mis inquietudes sin ir a una oficina.  

10. **Seguimiento de incidentes**  
   Como **cliente**, quiero consultar el estado de mis tickets para dar seguimiento a mis solicitudes.  

---

### Administración interna
11. **Gestión de usuarios**  
   Como **administrador**, quiero revisar la base de usuarios registrados para mantener control sobre la plataforma.  

12. **Acciones rápidas**  
   Como **administrador**, quiero poder suspender, habilitar o resetear cuentas de clientes para responder ante incidentes o fraudes.  

---

## Mapas de Historias de Usuario

### Mapa 1 – Cliente (Enfoque en autoservicio)
- Registro  
- Login  
- Gestión de perfil  
- Consulta de cuenta  
- Pagos simples  
- Transferencias simples  

### Mapa 2 – Cliente (Enfoque en confianza y soporte)  
- Notificaciones de operaciones  
- Confirmaciones claras  
- Canal de soporte en línea  
- Seguimiento de incidentes  

### Mapa 3 – Administrador  
- Gestión de usuarios  
- Acciones rápidas  

### Mapa Consolidado
**Ejes:**  
1. **Onboarding y seguridad** → Registro, Login, Perfil  
2. **Operaciones básicas** → Consulta, Pagos, Transferencias  
3. **Confianza y soporte** → Notificaciones, Confirmaciones, Tickets y Seguimiento  
4. **Administración interna** → Gestión de usuarios, Acciones rápidas  

---

## Velocidad del Equipo

- Capacidad total = **3,2 FTE por sprint**  
- Si estimamos que **1 FTE equivale a 20 puntos de historia por sprint**, entonces:  

\[
Velocidad del equipo = 3,2 \times 20 = 64 \, puntos/sprint
\]  

**Velocidad estimada = 64 puntos por sprint.**

---

##  Historia Base
Se define como historia base:  

**"Registro seguro"** (HU-1).  

 Justificación:  
- Es la entrada principal al sistema.  
- Marca la complejidad mínima de seguridad y persistencia de datos.  
- Todas las demás funcionalidades dependen de que el usuario pueda registrarse y autenticarse.  

---

## Priorización (PlanIT Poker)

Se utilizó **PlanIT Poker** para estimar las historias con base en la historia de referencia (Registro seguro = 5 puntos).  

| Historia | Estimación (puntos) | Prioridad |
|----------|----------------------|-----------|
| HU-1 Registro seguro | 5 | Alta |
| HU-2 Autenticación/login | 5 | Alta |
| HU-3 Gestión de perfil | 8 | Media |
| HU-4 Consulta de cuenta | 8 | Alta |
| HU-5 Pagos simples | 13 | Alta |
| HU-6 Transferencias simples | 13 | Alta |
| HU-7 Notificaciones de operaciones | 5 | Media |
| HU-8 Confirmaciones claras | 3 | Media |
| HU-9 Canal de soporte | 8 | Media |
| HU-10 Seguimiento de incidentes | 5 | Media |
| HU-11 Gestión de usuarios (admin) | 8 | Media |
| HU-12 Acciones rápidas (admin) | 8 | Media |

**Total estimado backlog = 89 puntos.**

---

## Número de Sprints
- Velocidad = 64 puntos/sprint  
- Backlog = 89 puntos  

\[
\text{Sprints necesarios} = \lceil 89 / 64 \rceil = 2
\]

**Se requieren 2 sprints para materializar la primera versión.**  

Justificación:  
- En el primer sprint se entregarán funcionalidades críticas (registro, login, perfil, consulta, pagos, notificaciones básicas).  
- En el segundo sprint se completará con transferencias, soporte en línea y módulo de administración.  

---

### Explicación del cálculo de Sprints

1. **Velocidad del equipo**  
   - El equipo tiene una **velocidad de 64 puntos por sprint**, calculada a partir de la capacidad de sus integrantes y sus niveles de dedicación.  
   - Esta velocidad representa la cantidad de esfuerzo (en puntos de historia) que el equipo puede completar en un sprint de 2 semanas.

2. **Backlog total estimado**  
   - Todas las Historias de Usuario suman **89 puntos** según la estimación realizada con PlanIT Poker.  
   - Este valor corresponde al esfuerzo total necesario para desarrollar la primera versión de la plataforma digital.

3. **Cálculo de los sprints necesarios**  
   - Se divide el backlog total entre la velocidad del equipo:  
     \[
     \text{Sprints necesarios} = \lceil \frac{89}{64} \rceil = 2
     \]  
   - Como el resultado es **1.39**, se redondea hacia arriba, por lo tanto son necesarios **2 sprints**.

4. **Interpretación del resultado**  
   - **Sprint 1**: se desarrollarán las funcionalidades críticas (registro, login, gestión de perfil, consulta de cuentas, pagos y notificaciones).  
   - **Sprint 2**: se completará la primera versión con transferencias, soporte en línea y el módulo de administración.  







