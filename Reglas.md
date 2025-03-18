## Reglas de Funcionamiento del Equipo

Para asegurar un ambiente de trabajo colaborativo y eficiente, se establecen las siguientes reglas:

1.  **Reuniones Semanales:** Asistencia obligatoria los sábados a las 8:00 PM (Colombia) vía Discord. Se revisarán avances y se planificarán actividades.
2.  **Comunicación Oficial:** Se realizará a través de los canales de Discord y el grupo de WhatsApp.
3.  **Notificación de Ausencia:** Informar con un mínimo de 2 horas de anticipación la imposibilidad de asistir a una reunión programada.
4.  **Actualización de Repositorios:** Mantener los repositorios actualizados con commits descriptivos y realizar push al menos una vez por semana, demostrando un avance constante.
5.  **Cumplimiento de Plazos:** Cumplir con las fechas límite establecidas para las tareas asignadas o comunicar cualquier impedimento con 24 horas de anticipación.
6.  **Ambiente de Respeto y Colaboración:** Fomentar un ambiente de respeto mutuo, aceptando críticas constructivas y aportando soluciones.
7.  **Reuniones Extraordinarias:** En caso de ser necesario, se convocará a reuniones extraordinarias a través de los canales oficiales, con la participación de los miembros disponibles.
8.  **Consecuencias por Incumplimiento:** La acumulación de 5 ausencias no notificadas a las reuniones obligatorias o el incumplimiento de 3 entregas programadas sin justificación resultará en la expulsión del equipo, sin derecho a apelación.

## Estándares de Documentación y Código

### Principios Generales

*   Se seguirán los principios **SOLID** en todo el desarrollo:

    *   Single Responsibility Principle
    *   Open/Closed Principle
    *   Liskov Substitution Principle
    *   Interface Segregation Principle
    *   Dependency Inversion Principle
*   Se aplicarán los principios:

    *   **DRY** (Don't Repeat Yourself)
    *   **KISS** (Keep It Simple, Stupid)
*   Cada clase será definida en su propio archivo.
*   Se mantendrá una estructura de directorios clara y organizada.

### Nomenclatura

*   Todo el código (variables, clases, métodos, etc.) debe estar en **inglés**.
*   La documentación debe estar en **inglés**.
*   Usar `camelCase` para variables y métodos.
*   Usar `PascalCase` para clases.
*   Usar `SNAKE_CASE` para constantes.

### Documentación de Código

Cada archivo debe incluir:

```java
/**
 * @author      Nombre del desarrollador
 * @version     Número de versión (ej: 1.0)
 * @date        Fecha de última modificación
 * @description Breve descripción de la funcionalidad
 */
```

Cada clase debe documentar:

*   Propósito general
*   Dependencias principales
*   Patrones de diseño utilizados (si aplica)

Cada método debe especificar:

*   Descripción de la funcionalidad
*   Parámetros de entrada
*   Valor de retorno
*   Excepciones que puede lanzar
*   Ejemplos de uso (si son complejos)

### Control de Versiones

*   Los commits deben seguir el formato: `tipo(alcance): descripción`
*   Tipos de commits:

    *   `feat`: Nuevas características o funcionalidades
    *   `fix`: Corrección de errores o bugs
    *   `docs`: Cambios en documentación
    *   `style`: Cambios de formato, espacios, punto y coma (no afectan código)
    *   `refactor`: Restructuración de código sin cambiar funcionalidad
    *   `test`: Añadir o modificar pruebas
    *   `chore`: Tareas de mantenimiento, actualizaciones de dependencias
*   Mensajes en español y descriptivos.