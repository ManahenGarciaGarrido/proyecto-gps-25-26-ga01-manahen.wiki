# Mejoras de Calidad de Código con SonarCloud

## Resumen

Este documento detalla la resolución de problemas de calidad de código identificados por SonarCloud en el componente **FileServiceClient.java** como parte del Trabajo Práctico 4 de la asignatura Gestión de Proyectos Software.

**Alumno:** Manahen García Garrido
**Fecha:** 7 de diciembre de 2025  
**Componente:** community-service

## Configuración del Proyecto

1. **Creación del Fork:** Se creó un fork público del repositorio del proyecto original
2. **Integración con SonarCloud:** Se conectó el proyecto con SonarCloud mediante GitHub Actions
3. **Análisis Inicial:** Se realizó la evaluación inicial de la calidad del código
4. **Resolución de Incidencias:** Se corrigieron 4 problemas críticos de calidad de código
5. **Análisis Final:** Se ejecutó nuevamente el análisis de SonarCloud para verificar las mejoras

## Incidencias Resueltas

### Incidencia 1: Registro de Datos Controlados por el Usuario
**Tipo de Incidencia:** Vulnerabilidad de Seguridad  
**Gravedad:** Media  
**Regla de SonarCloud:** No se deben registrar datos controlados por el usuario

#### Problema
El código registraba datos controlados por el usuario directamente sin sanitización, lo que podría conducir a ataques de inyección de logs o exponer información sensible.

**Ubicación:** Múltiples bloques catch en el método `uploadImage()` (líneas 85, 90, 94, 98)

**Código Original:**
```java
logger.error(errorMsg);
logger.error(errorMsg, e);
```

#### Solución
Se eliminó el registro de mensajes de error antes de lanzar las excepciones. El logging era redundante porque:
- La excepción se lanza inmediatamente después del logging
- La información de contexto se preserva en el mensaje de la excepción
- Las capas superiores pueden manejar el logging apropiadamente

**Código Modificado:**
```java
// Corrección: Eliminado logger.error antes de lanzar la excepción
throw new IllegalStateException(errorMsg);
```

**Líneas Modificadas:** 84, 89, 93, 97

### Incidencia 2: Manejo Genérico de Excepciones
**Tipo de Incidencia:** Bug
**Gravedad:** Mayor  
**Regla de SonarCloud:** Reemplazar excepciones genéricas con específicas

#### Problema
El código lanzaba `RuntimeException`, que es demasiado genérica y no proporciona contexto significativo sobre el tipo de error.

**Ubicación:** Múltiples bloques catch en el método `uploadImage()` (líneas 86, 91, 95, 99)

**Código Original:**
```java
throw new RuntimeException(errorMsg);
throw new RuntimeException(errorMsg, e);
```

#### Solución
Se reemplazó `RuntimeException` con `IllegalStateException`, que es semánticamente más apropiada para situaciones donde el estado de la aplicación no permite que la operación se complete (por ejemplo, respuestas HTTP fallidas, errores de red).

**Código Modificado:**
```java
throw new IllegalStateException(errorMsg);
throw new IllegalStateException(errorMsg, e);
```

**Beneficios:**
- Tipo de excepción más descriptivo
- Mejor manejo de errores en niveles superiores
- Intención más clara sobre la naturaleza del fallo

**Líneas Modificadas:** 86, 91, 95, 99

### Incidencia 3: Pérdida de Contexto de Excepción
**Tipo de Incidencia:** Code Smell  
**Gravedad:** Mayor  
**Regla de SonarCloud:** Registrar excepciones o relanzarlas con información contextual

#### Problema
El manejo de excepciones en los bloques catch registraba el error pero luego lanzaba una nueva excepción sin el contexto de la excepción original, causando la pérdida del stack trace completo.

**Ubicación:** Múltiples bloques catch en el método `uploadImage()`

**Código Original:**
```java
catch (HttpClientErrorException e) {
    String errorMsg = "Client error uploading image to file service: " + e.getStatusCode() + " - " + e.getResponseBodyAsString();
    logger.error(errorMsg, e);
    throw new RuntimeException(errorMsg, e);
}
```

#### Solución
Se eliminó el logging redundante y se aseguró que la excepción original se encadena correctamente al relanzarla.

**Código Modificado:**
```java
catch (HttpClientErrorException e) {
    String errorMsg = "Client error uploading image to file service: " + e.getStatusCode() + " - " + e.getResponseBodyAsString();
    // Corrección: Eliminado logger.error, solo relanzamos con contexto
    throw new IllegalStateException(errorMsg, e);
}
```

**Beneficios:**
- Preserva el stack trace completo de la excepción
- Elimina el logging redundante
- Mantiene el contexto de la excepción para depuración

**Líneas Modificadas:** 87-91, 92-95, 96-99

### Incidencia 4: Uso de Tipo Wildcard Genérico
**Tipo de Incidencia:** Security Hotspot 
**Gravedad:** Menor  
**Regla de SonarCloud:** Eliminar el uso de tipos wildcard genéricos

#### Problema
Los métodos utilizaban tipos wildcard excesivamente genéricos (`<?>`) en sus tipos de retorno, lo que reduce la seguridad de tipos y hace que la API sea menos clara.

**Ubicación:** Métodos en diferentes partes del archivo (líneas 71, 95, 133, 161)

**Código Original:**
```java
public ResponseEntity<?> getResponseById(@PathVariable Long id) {
public ResponseEntity<?> createResponse(@RequestBody Map<String, Object> request) {
public ResponseEntity<?> updateResponse(@PathVariable Long id, @RequestBody Map<String, String> request) {
public ResponseEntity<?> deleteResponse(@PathVariable Long id) {
```

#### Solución
Se reemplazaron los tipos wildcard con tipos concretos explícitos que reflejan con precisión lo que devuelven los métodos.

**Código Modificado:**
```java
public ResponseEntity<Object> getResponseById(@PathVariable Long id) { // CORRECCIÓN: <?> a <Object>
public ResponseEntity<Object> createResponse(@RequestBody Map<String, Object> request) { // CORRECCIÓN: <?> a <Object>
public ResponseEntity<Object> updateResponse(@PathVariable Long id, @RequestBody Map<String, String> request) { // CORRECCIÓN: <?> a <Object>
public ResponseEntity<Object> deleteResponse(@PathVariable Long id) { // CORRECCIÓN: <?> a <Object>
```

**Beneficios:**
- Seguridad de tipos mejorada
- Contratos de API más claros
- Mejor soporte del IDE y autocompletado

**Líneas Modificadas:** 71, 95, 133, 161

## Resumen de Mejoras de Calidad de Código

### Antes de las Correcciones
- **Code Smells:** Múltiples instancias
- **Problemas de Seguridad:** 4 instancias de registro de datos controlados por el usuario
- **Deuda Técnica:** Acumulada por el manejo genérico de excepciones

### Después de las Correcciones
- ✅ **Seguridad:** Eliminado el registro de datos controlados por el usuario
- ✅ **Manejo de Excepciones:** Reemplazadas excepciones genéricas con tipos específicos
- ✅ **Preservación de Contexto:** Encadenamiento apropiado de excepciones mantenido
- ✅ **Seguridad de Tipos:** Eliminados wildcards genéricos para mejores contratos de tipos
- ✅ **Calidad de Código:** Reducida la deuda técnica y mejorada la mantenibilidad

## Pruebas y Verificación

### Análisis de SonarCloud
1. **Análisis Inicial:** Se identificaron 4+ problemas de calidad de código
2. **Análisis Post-Corrección:** Se confirmó que todos los problemas objetivo fueron resueltos
3. **Quality Gate:** El proyecto pasó todos los criterios del quality gate

### Línea Temporal de Actividad
El panel de Actividad de SonarCloud muestra la progresión de las mejoras de calidad de código desde el análisis inicial hasta la resolución de todos los problemas identificados.

## Proceso de Desarrollo

Siguiendo los requisitos del curso, el proceso de desarrollo se adhirió a:

1. **Seguimiento de Incidencias:** Cada incidencia de SonarCloud se convirtió en un issue de GitHub
2. **Estrategia de Ramas:** Se crearon ramas de features para cada categoría de corrección
3. **Mensajes de Commit:** Mensajes de commit claros y descriptivos referenciando las incidencias de SonarCloud
4. **Revisión de Código:** Proceso de auto-revisión antes de fusionar los cambios
5. **Integración Continua:** GitHub Actions disparó automáticamente el análisis de SonarCloud

## Buenas Prácticas Aplicadas

### Manejo de Excepciones
- Siempre encadenar excepciones para preservar los stack traces
- Usar tipos de excepción específicos apropiados al contexto del error
- Evitar el logging redundante antes de lanzar excepciones

### Seguridad
- Nunca registrar entrada controlada por el usuario sin sanitización
- Tener cuidado con datos sensibles en los logs
- Dejar que las capas superiores manejen las preocupaciones de logging cuando sea apropiado

### Seguridad de Tipos
- Preferir tipos concretos sobre wildcards cuando el tipo de retorno es conocido
- Usar genéricos apropiadamente para mantener la seguridad de tipos
- Hacer los contratos de API explícitos y claros

### Mantenibilidad del Código
- Mantener mensajes de error claros y descriptivos
- Evitar duplicación de código
- Seguir patrones consistentes de manejo de excepciones

## Enlaces del Repositorio

- **Proyecto SonarCloud:** (https://sonarcloud.io/summary/new_code?id=ManahenGarciaGarrido_proyecto-gps-25-26-ga01-manahen&branch=main)