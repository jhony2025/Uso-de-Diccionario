# Uso-de-Diccionario
Aplicaion de diccionario 
# Traductor Básico Inglés – Español en C#
# Descripción del Proyecto

Este proyecto consiste en el desarrollo de una aplicación de consola en C# que funciona como un traductor básico entre los idiomas inglés y español.

El programa utiliza la estructura de datos Dictionary<string, string> como elemento principal para almacenar pares clave–valor, donde:

# Clave (Key) → palabra en inglés

# Valor (Value) → traducción en español

El sistema permite traducir frases completas y agregar nuevas palabras dinámicamente al diccionario.

# Objetivo

Desarrollar una aplicación que:

Utilice diccionarios como estructura principal.

Permita traducir frases completas.

Permita agregar nuevas palabras al diccionario.

Incluya un menú interactivo en consola.

Implemente control básico de flujo mediante estructuras condicionales y repetitivas.

# Tecnologías Utilizadas

# Lenguaje: C#

# Plataforma: .NET SDK

Editor: Visual Studio Code

Control de versiones: Git y GitHub

Estructura Principal del Código

El programa utiliza:

Dictionary<string, string> diccionario

Esta estructura permite:

Búsqueda rápida de palabras.

Asociación directa entre palabra en inglés y su traducción.

Inserción dinámica mediante el método Add().

# Funcionamiento del Programa

El sistema presenta un menú interactivo en consola, el cual permite al usuario seleccionar una opción.

==================== MENÚ ====================
1. Traducir una frase
2. Agregar palabras al diccionario
0. Salir
Seleccione una opción:

# Opción 1 – Traducir una frase

# El usuario ingresa una frase.

El programa divide la frase en palabras usando Split(" ").

Cada palabra es buscada en el diccionario mediante ContainsKey().

Solo se traducen las palabras registradas.

Las palabras no encontradas permanecen iguales.

# Ejemplo:

Entrada:

time and life in the world

Salida:

tiempo and vida in the mundo

# Opción 2 – Agregar palabras al diccionario

El usuario ingresa una palabra en inglés.

Luego ingresa su traducción en español.

El sistema verifica si la palabra ya existe.

Si no existe, la agrega mediante:

diccionario.Add(ingles, espanol);

# Opción 0 – Salir

Finaliza la ejecución del programa.

# Lógica del Menú

El menú funciona mediante un ciclo do-while, el cual permite que el sistema se ejecute repetidamente hasta que el usuario seleccione la opción 0.

do
{
   // Mostrar menú
   // Leer opción
   // Ejecutar acción
} while (opcion != 0);

Esto garantiza que el programa sea interactivo.

# Cómo Ejecutar el Proyecto

Abrir terminal en la carpeta del proyecto.

# Ejecutar:

dotnet run

Evidencias

El proyecto incluye capturas de pantalla donde se demuestra:

# Ejecución del menú.

# Traducción de frases.

# Inserción de nuevas palabras.

Funcionamiento correcto del programa.

# Conclusión

El uso del diccionario como estructura de datos permite una búsqueda eficiente y organizada de información. Este proyecto demuestra cómo aplicar estructuras de datos en un entorno práctico, fortaleciendo la comprensión de programación orientada a objetos y manipulación de colecciones en C#.

Atta. Johnny Vera 
## Universidad Estatal Amazónica (UEA)
## CARRERA TECNOLOGÍA DE INFORMACIÓN
