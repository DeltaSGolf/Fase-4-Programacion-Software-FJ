# Sistema Integral de Gestión - Software FJ

## 1. Información académica

- Universidad: Universidad Nacional Abierta y a Distancia (UNAD).
- Escuela: Ciencias Básicas, Tecnología e Ingeniería.
- Programa: Ingeniería de Sistemas.
- Curso: Programación.
- Código: 213023.
- Actividad: Fase 4 - Componente práctico - Prácticas simuladas.
- Estudiante: Samuel Felipe Gómez Martínez.
- Modalidad de desarrollo: Individual.
- Año: 2026.

## 2. Descripción del proyecto

Software FJ es un sistema integral desarrollado en Python
para gestionar clientes, servicios especializados y reservas,
aplicando los principios de la programación orientada a
objetos y el manejo avanzado de excepciones.

El sistema utiliza objetos y listas internas para administrar
la información, sin recurrir a motores de bases de datos.
Los eventos y errores se registran mediante un archivo de logs.

## 3. Objetivo general

Implementar una aplicación orientada a objetos que permita
gestionar clientes, servicios y reservas de manera estable,
mediante validaciones y mecanismos de manejo de excepciones.

## 4. Funcionalidades

- Registro y validación de clientes.
- Creación de servicios especializados.
- Reserva de salas.
- Alquiler de equipos.
- Contratación de asesorías.
- Cálculo de costos, impuestos y descuentos.
- Confirmación de reservas.
- Cancelación de reservas.
- Procesamiento de reservas.
- Validación de disponibilidad.
- Registro de eventos y errores.

## 5. Programación orientada a objetos

El proyecto implementa los siguientes conceptos:

| Concepto | Aplicación |
|---|---|
| Abstracción | Clases abstractas Entidad y Servicio. |
| Encapsulación | Protección y validación de atributos. |
| Herencia | Clases especializadas derivadas de Servicio. |
| Polimorfismo | Comportamientos específicos de cada servicio. |
| Sobreescritura | Implementación de métodos especializados. |
| Sobrecarga | Variantes de cálculo mediante parámetros opcionales. |

## 6. Manejo avanzado de excepciones

El programa incorpora:

- Excepciones personalizadas.
- Bloques try y except.
- Bloques else y finally.
- Encadenamiento de excepciones.
- Validación de datos inválidos.
- Control de registros duplicados.
- Control de servicios no disponibles.
- Control de estados incorrectos.
- Registro de errores mediante logging.

Estos mecanismos permiten que las simulaciones continúen
ejecutándose después de detectar errores controlados.

## 7. Tecnologías utilizadas

- Python 3.
- Google Colab.
- Jupyter Notebook.
- GitHub.
- Biblioteca estándar de Python.
- Logging.
- ABC (Abstract Base Classes).

## 8. Estructura del repositorio

- Software_FJ.ipynb: código fuente del sistema.
- software_fj.log: registro de eventos y errores.
- README.md: documentación técnica.

## 9. Instrucciones de ejecución

1. Descargar el archivo Software_FJ.ipynb.
2. Ingresar a https://colab.research.google.com/.
3. Iniciar sesión con una cuenta de Google.
4. Seleccionar Archivo y Subir cuaderno.
5. Cargar el archivo Software_FJ.ipynb.
6. Conectar el entorno de ejecución.
7. Seleccionar Entorno de ejecución y Ejecutar todas.
8. Revisar los resultados de las simulaciones.
9. Consultar el archivo software_fj.log generado.

No se requiere instalar un motor de bases de datos.

## 10. Resultados de las simulaciones

| Indicador | Resultado |
|---|---:|
| Simulaciones realizadas | 27 |
| Operaciones exitosas | 15 |
| Errores controlados | 12 |
| Pruebas superadas | 27 |
| Pruebas no superadas | 0 |
| Cumplimiento de pruebas | 100% |

Los errores controlados corresponden a operaciones inválidas
realizadas intencionalmente para comprobar la estabilidad
del sistema y su capacidad de continuar funcionando.

## 11. Resultados de las reservas

| Reserva | Servicio | Estado | Valor COP |
|---|---|---|---:|
| R1 | Sala | Procesada | 107.100 |
| R2 | Equipo | Cancelada | 120.000 |
| R3 | Asesoría | Procesada | 192.000 |
| R4 | Sala | Cancelada | 50.000 |

Las tarifas utilizadas corresponden a valores simulados
para fines académicos.

## 12. Gestión de versiones

El proyecto se organiza mediante las siguientes ramas:

- main: versión principal.
- feat/sistema: incorporación del código fuente.
- test/simulaciones: incorporación de pruebas y logs.
- docs/documentacion: documentación técnica.

Se utilizan Issues, commits descriptivos y Pull Requests
para registrar y organizar los cambios del proyecto.

La gestión del repositorio corresponde al alcance
individual de la actividad.

## 13. Conclusiones

Las simulaciones permiten evidenciar la aplicación de la
programación orientada a objetos y del manejo avanzado de
excepciones en un sistema de gestión de servicios.

El registro de eventos facilita la identificación de errores
y la revisión del funcionamiento de la aplicación.

GitHub permite mantener la trazabilidad de los cambios y
organizar las diferentes etapas del proyecto.

## 14. Referencias de consulta

- Van Rossum, G., y Drake, F. L. (2024). El tutorial de Python.
  https://docs.python.org/es/3.12/tutorial/errors.html

- Cuevas Álvarez, A. (2016). Python 3: curso práctico.
  RA-MA Editorial.

- Mishra, P. (2024). Ultimate Git and GitHub for Modern
  Software Development. Orange Education.

- Silva, F. D. (2025). Basics of using GitHub.
  https://repository.unad.edu.co/handle/10596/75882

- Zambrano, J. P. (2025). Introducción al uso de GitHub.
  https://repository.unad.edu.co/handle/10596/75876

---

Proyecto académico - UNAD - 2026.
