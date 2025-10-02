# SistemaRestaurante-SGR-PA03
Proyecto académico: Implementación de Pruebas Unitarias con TDD (Test Driven Development), resolución de problemas con Katas TDD y uso de ORM para la gestión eficiente de datos.
# Producto Académico 03 (PA03)  
**Pruebas Unitarias y TDD en el Sistema de Gestión para Restaurantes (SGR)**  

## Objetivo del Proyecto  
Desarrollar un sistema de software que implemente pruebas unitarias bajo el enfoque de **Desarrollo Guiado por Pruebas (TDD)**, aplicando Katas TDD para la resolución de problemas y utilizando un **ORM** para la gestión eficiente de datos.  

## Alcance  
El proyecto busca:  
- Diseñar pruebas unitarias que validen las funcionalidades principales del sistema.  
- Aplicar el ciclo **Red → Green → Refactor** del TDD.  
- Resolver problemas mediante **Katas TDD** de forma iterativa.  
- Implementar un **ORM** para gestionar pedidos, facturas y usuarios en una base de datos relacional.  

## Metodología  
1. **Pruebas Unitarias**  
   - Implementadas con un framework de testing (ej. JUnit, PyTest o NUnit).  
   - Validación de la lógica de negocio en el backend.  

2. **TDD (Red-Green-Refactor)**  
   - Red: escribir una prueba que falle.  
   - Green: implementar el código mínimo para que la prueba pase.  
   - Refactor: mejorar la calidad del código manteniendo la funcionalidad.  

3. **Katas TDD**  
   - Ejercicios pequeños e incrementales aplicados al sistema:  
     - Validación de pedidos.  
     - Cálculo automático de facturas.  
     - Reportes de ventas.  

4. **ORM (Mapeo Objeto-Relacional)**  
   - Uso de un ORM (ej. Hibernate, SQLAlchemy, Entity Framework).  
   - Persistencia de datos: usuarios, pedidos, facturas, reportes.  

## Ejemplo de Diagrama Simplificado (Flujo TDD)  
```text
+----------------+        +----------------+  
|  Escribir Test | -----> |  Ejecutar Test |  
|  (Falla - Red) |        |  (Rojo)        |  
+----------------+        +----------------+  
         |                          |  
         v                          v  
+----------------+        +----------------+  
| Implementar    | -----> | Ejecutar Test |  
| Código mínimo  |        | (Pasa - Green)|  
+----------------+        +----------------+  
         |  
         v  
+----------------+  
|   Refactorizar |  
|   (Mejorar)    |  
+----------------+  
