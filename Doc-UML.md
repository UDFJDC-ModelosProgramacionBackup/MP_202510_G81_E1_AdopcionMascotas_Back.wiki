
# Diagramas de Clase Individuales

## Juan Carlos Quintero Rubiano
<p align="center">
    <img src="https://imgur.com/518mjsZ.jpg" alt="Diagrama de Clase Individual" width="800" style="max-width: 100%; cursor: zoom-in;" onclick="window.open(this.src, '_blank')"/>
</p>

## Pablo Garzon Gomez
<p align="center">
    <img src="https://imgur.com/fxs4gI8.jpg" alt="Diagrama de Clase Individual" width="800" style="max-width: 100%; cursor: zoom-in;" onclick="window.open(this.src, '_blank')"/>
</p>

## Juan David Romero Morales
<p align="center">
    <img src="https://imgur.com/mZA8kGs.jpg" alt="Diagrama de Clase Individual" width="800" style="max-width: 100%; cursor: zoom-in;" onclick="window.open(this.src, '_blank')"/>
</p>

## Kevin Steven Lozano Duarte
<p align="center">
    <img src="https://imgur.com/vliFHkU.jpg" alt="Diagrama de Clase Individual" width="800" style="max-width: 100%; cursor: zoom-in;" onclick="window.open(this.src, '_blank')"/>
</p>

## Fabian Yesith Aguilar Jimenez
<p align="center">
    <img src="https://imgur.com/2bYRYeu.jpg" alt="Diagrama de Clase Individual" width="800" style="max-width: 100%; cursor: zoom-in;" onclick="window.open(this.src, '_blank')"/>
</p>

# Diagramas en Parejas

## Modelo Pareja 1 (2 integrantes)
- Juan David Romero Morales
- Pablo Garzon Gomez

<p align="center">
  <img src="https://imgur.com/X3MFyNf.jpg" alt="Diagrama de Pareja 1" width="800"/>
</p>

## Modelo Pareja 2 (3 integrantes)
- Kevin Steven Lozano Duarte
- Juan Carlos Quintero Rubiano
- Fabian Yesith Aguilar Jimenez

<p align="center">
  <img src="https://imgur.com/4mPoNOd.jpg" alt="Diagrama de Pareja 2" width="800"/>
</p>

# Modelo Conceptual Final

<p align="center">
  <img src="https://imgur.com/cAhdWbm.jpg" alt="Diagrama final" width="900"/>
</p>

# Glosario de Términos
## Sistema de Gestión de Refugios de Mascotas

### Entidades Principales

#### - Shelter
Representa una organización de refugio de mascotas que alberga animales en espera de adopción. Los refugios mantienen una colección de mascotas, emplean veterinarios y gestionan procesos de adopción.

#### - Pet
Representa un animal en el sistema del refugio. Las mascotas tienen especie, raza, tamaño, género y características de comportamiento. Cada mascota tiene un historial completo de eventos y puede pertenecer a un propietario si es adoptada.

#### - Person
Clase abstracta que representa a los individuos involucrados en el sistema, contiene información personal común.

#### - Owner
Una persona que puede adoptar o ha adoptado una mascota. Los propietarios tienen una dirección y tipo de casa que son importantes para determinar la idoneidad para la adopción de mascotas.

#### - Veterinarian
Un profesional médico responsable de la atención sanitaria de las mascotas, procesos de adopción y evaluaciones médicas. Cada veterinario tiene una especialidad y un horario de disponibilidad.

### Características de las Mascotas

#### - BehaviorProfile
Define los rasgos de comportamiento de una mascota, incluyendo compatibilidad con niños y otras mascotas, nivel de actividad, nivel de socialización y temperamento. Es crítico para emparejar mascotas con adoptantes adecuados.

#### - VacineCard
Registra el historial de vacunación y desparasitación de una mascota, esencial para mantener la salud y la adoptabilidad de la mascota.

### Sistema de Eventos

#### - Event
Clase abstracta que representa cualquier ocurrencia significativa en la línea de tiempo de una mascota.

#### - MedicalEvent
Eventos relacionados con la atención médica, supervisados por un veterinario.
- **Surgery**: Intervenciones quirúrgicas detalladas
- **Accident**: Incidentes que resultan en lesiones o requieren atención médica
- **Checkup**: Exámenes de salud rutinarios
- **Treatment**: Tratamientos médicos para condiciones específicas
- **EmergencyVisit**: Visitas médicas no planificadas que requieren atención urgente

#### - ShelterArrival
Registra cuando una mascota ingresa al refugio, incluyendo su condición y el veterinario que la recibe.

#### - Eventos del Proceso de Adopción
- **AdoptionApplication**: Solicitud inicial de un propietario para adoptar una mascota
- **AdoptionTest**: Período de prueba para evaluar la compatibilidad
- **Adoption**: Transferencia formal de una mascota a un propietario
- **AdoptionFollowUp**: Comprobaciones posteriores a la adopción para garantizar el bienestar de la mascota
- **PetReturn**: Documentación cuando una adopción fracasa y se devuelve una mascota

#### - ShelterEvent
Eventos organizados por el refugio, como recaudaciones de fondos o días de adopción.

### Elementos de Apoyo

#### - Multimedia
Clase abstracta para contenido digital (imágenes, videos, audio) asociado con mascotas o propietarios para documentar apariencias, condiciones o interacciones.

#### - Disponibility
Representa el horario de trabajo de un veterinario.

### Relaciones Clave

1. **Shelter-Pet**: Los refugios albergan y cuidan a las mascotas hasta su adopción.
2. **Owner-Pet**: Representa la propiedad de la mascota después de una adopción exitosa.
3. **Pet-Events**: Cada mascota tiene un historial cronológico de eventos que documenta su recorrido en el refugio.
4. **Pet-BehaviorProfile**: Define criterios de compatibilidad para adopciones exitosas.
5. **Veterinarian-MedicalEvent**: Vincula a profesionales médicos con la atención sanitaria de las mascotas.
6. **Owner-AdoptionApplication**: Rastrea el proceso de solicitud de adopción.
7. **Pet-Multimedia**: Documentación visual y auditiva de la condición y características de la mascota.

### Enumeraciones

Múltiples enumeraciones proporcionan valores estandarizados para clasificaciones, incluyendo:
- **MultimediaType**: Categoriza tipos de contenido digital
- **HouseType**: Clasifica arreglos de vivienda del adoptante
- **Species/Size/Gender**: Características básicas de las mascotas
- **Speciality**: Áreas de experiencia médica de veterinarios
- **ApplicationStatus/AdoptionStatus**: Rastrea el progreso a través del proceso de adopción
- **PetCondition**: Métricas estandarizadas de evaluación de salud

Este modelo permite un seguimiento integral de las operaciones del refugio, la atención médica y todo el ciclo de vida de la adopción, desde la solicitud hasta el seguimiento.

# Preguntas al Cliente

**¿Cuál es la estética general deseada para la aplicación (colores, estilo, experiencia de usuario)?**
> R./ Deben seguir lineamientos generales como las heurísticas de Nielsen, los patrones de diseño de interfaz de usuario (UI-Patterns), las leyes de experiencia de usuario, junto con aspectos relacionados con accesibilidad e internacionalización.

**¿Existen funcionalidades adicionales no descritas en el diagrama ni en el glosario que deberían incluirse?**
> R./ Sí.

**¿Qué especies de mascotas planea albergar el refugio?**
> R./ Debería estar abierto a cualquier tipo de mascota.

**¿Cuál es el volumen de usuarios esperados (tanto adoptantes como personal del refugio)?**
> R./ Se esperan datos masivos, por ejemplo, un millón de usuarios, 500.000 mascotas, varias transacciones por segundo.

**¿Se requiere integración con plataformas de redes sociales para promocionar adopciones?**
> R./ Sí, incluso con otras APIs (e.g., geolocalización, pasarlas de pago, modelos de IA).

**¿Existen requisitos específicos para reportes y análisis de datos de operaciones del refugio?**
> R./ Es decisión de diseño del equipo.

**¿Hay preferencias sobre el sistema de notificaciones (email, SMS, notificaciones push)?**
> R./ El diseño debería permitir la abstracción de cualquier sistema de notificaciones.