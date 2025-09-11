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

##  Historias de Usuario

### Seguridad y registro
1. **Registro seguro**  
   Como **cliente**, quiero registrarme en la plataforma de manera segura para acceder a los servicios digitales.  

2. **Autenticación y login**  
   Como **cliente**, quiero iniciar sesión con usuario y contraseña de forma segura para proteger mi información.  

3. **Gestión de perfil**  
   Como **cliente**, quiero actualizar mis datos personales en el perfil para mantener mi información al día.  

---

### Consultas y operaciones
4. **Consulta de cuenta**  
   Como **cliente**, quiero consultar información esencial de mi cuenta (saldo, movimientos recientes) para tener control de mis finanzas.  

5. **Pagos simples**  
   Como **cliente**, quiero realizar pagos a servicios básicos desde la plataforma para mayor comodidad.  

6. **Transferencias simples**  
   Como **cliente**, quiero realizar transferencias rápidas entre cuentas para mover mi dinero fácilmente.  

---

### Notificaciones y confianza
7. **Notificaciones de operaciones**  
   Como **cliente**, quiero recibir notificaciones cada vez que realizo un pago o transferencia para tener confianza en mis transacciones.  

8. **Confirmaciones claras**  
   Como **cliente**, quiero visualizar confirmaciones claras en pantalla después de cada operación para estar seguro de que se realizó correctamente.  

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

## Sprint 0 (Fase Inicial)

### Objetivos
- Definir backlog inicial.  
- Establecer historia base y referencia de puntos.  
- Estimar velocidad del equipo.  
- Priorización con PlanIT Poker.  
- Preparación del entorno de desarrollo, repositorio Git y CI/CD inicial.  

### Entregables
- Wiki con planeación inicial (este documento).  
- Repositorio Git creado y estructurado.  
- Documentación de backlog inicial.  
- Configuración básica de ramas (main/dev/feature).  

---

**Nota final:** La priorización y estimaciones fueron realizadas mediante dinámica de **PlanIT Poker** y registradas en video como evidencia.  
