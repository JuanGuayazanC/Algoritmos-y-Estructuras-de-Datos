# Algoritmos y Estructuras de Datos (AYED)

Material de apoyo del curso organizado por tema: arenas, controles de lectura, informes, laboratorios, parciales, preparciales, prácticas en clase, recursos y el proyecto.

Cada submódulo es un repositorio independiente con su propio historial de commits y README. Para saber cómo aprovechar este repositorio, ver [Cómo usar este repositorio](#cómo-usar-este-repositorio).

## Autor

[JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)  
Escuela Colombiana de Ingeniería Julio Garavito

Estudiante del curso en 2024-1, cuando se llamaba Algoritmos y Estructuras de Datos (AYED), y monitor de Diseño de Datos y Algoritmos (DDYA) en 2025-2 y 2026-2. Con la renovación del plan de estudios la materia pasó de AYED a DDYA; por eso conviven en este repositorio los sufijos `-AYED` (2024-1) y `-DDYA` (plan nuevo).

## Estructura del proyecto

```
Algoritmos-y-Estructuras-de-Datos/
├── 00_Fundamentos_de_Programacion/
│   ├── Area-de-Efecto-en-Matriz-AYED/
│   ├── Clase-Estudiante-AYED/
│   ├── Decoding-the-Message-AYED/
│   ├── Decoding-the-Message-Cascaron-DDYA/
│   ├── Encapsulamiento-Estudiante-DDYA/
│   ├── Laboratorio-Introduccion-a-Jupyter-DDYA/
│   ├── Numeros-Primos-AYED/
│   ├── Taller-Estructuras-Basicas-Python-DDYA/
│   └── Taller-Programacion-Python-DDYA/
├── 01_Analisis_y_Estrategia_Incremental/
│   ├── Analisis-de-Complejidad-AYED/
│   ├── Autoestudio-Estrategia-Incremental-DDYA/
│   ├── Insertion-Sort-AYED/
│   ├── Insertion-Sort-Descendente-AYED/
│   ├── Insertion-Sort-Estrategia-Incremental-DDYA/
│   ├── Presentacion-Estrategia-Incremental-DDYA/
│   └── Taller-Invariantes-y-Analisis-Asintotico-DDYA/
├── 02_Recursion/
│   ├── Busqueda-Binaria-Recursiva-DDYA/
│   ├── Ejercicio-Recursion-Digitos-Pares-DDYA/
│   ├── Laboratorio-Recursion-DDYA/
│   ├── Presentacion-Recursion-DDYA/
│   ├── Recursion-sobre-Arreglos-AYED/
│   ├── Seleccion-Recursivo-DDYA/
│   ├── Taller-Recursion-AYED/
│   └── The-Power-Sum-AYED/
├── 03_Dividir_y_Conquistar/
│   ├── Autoestudio-Dividir-y-Conquistar-DDYA/
│   ├── Dividir-y-Conquistar-AYED/
│   ├── Ejercicio-Teorema-Maestro-Contar-Mayores-DDYA/
│   ├── Merge-Sort-vs-Insertion-Sort-DDYA/
│   ├── Parcial-Divide-y-Venceras-AYED/
│   └── Presentacion-Dividir-y-Conquistar-DDYA/
├── 04_Programacion_Dinamica/
│   ├── Autoestudio-Programacion-Dinamica-DDYA/
│   ├── Cut-Rod-Memorizado-DDYA/
│   ├── Fibonacci-AYED/
│   ├── Fibonacci-Memorizado-DDYA/
│   ├── Laboratorio-Memorizacion-DDYA/
│   ├── Power-Sum-Recursivo-y-Memorizado-AYED/
│   └── Presentacion-Programacion-Dinamica-DDYA/
├── 05_Estructuras_Lineales/
│   ├── Autoestudio-Estructuras-Lineales-DDYA/
│   ├── Control-Estructuras-Lineales-AYED/
│   ├── Control-de-Lectura-Estructuras-Lineales-DDYA/
│   ├── Laboratorio-Listas-Enlazadas-DDYA/
│   ├── Lista-Enlazada-Basica-AYED/
│   ├── Lista-Enlazada-con-Reversa-y-Union-AYED/
│   ├── Listas-Pilas-y-Colas-Enlazadas-AYED/
│   ├── Parcial-Estructuras-Enlazadas-AYED/
│   ├── Parentesis-Balanceados-AYED/
│   ├── Presentacion-Estructuras-Lineales-DDYA/
│   └── Throwing-Cards-Away-AYED/
├── 06_Arboles/
│   ├── Arbol-Binario-AYED/
│   ├── Arboles-con-Rotacion-AYED/
│   ├── Autoestudio-Arboles-DDYA/
│   ├── Clase-Base-BinaryTree-DDYA/
│   ├── Control-de-Lectura-Arboles-DDYA/
│   └── Presentacion-Arboles-DDYA/
├── 07_Grafos/
│   ├── Autoestudio-Caminos-Mas-Cortos-DDYA/
│   ├── Autoestudio-Grafos-DDYA/
│   ├── Bicoloring-AYED/
│   ├── Ejercicio-Cableado-de-Oficinas-DDYA/
│   ├── Grafos-Adyacencia-y-Recorridos-AYED/
│   ├── Grafos-BFS-DFS-y-Bellman-Ford-AYED/
│   └── Presentacion-Grafos-DDYA/
├── 08_Montones_y_Colas_de_Prioridad/
│   ├── Control-de-Lectura-Montones-DDYA/
│   ├── Ejercicio-Error-en-el-Monton-DDYA/
│   ├── Heap-AYED/
│   ├── Laboratorio-Montones-Colas-de-Prioridad-DDYA/
│   ├── Montones-Binarios-AYED/
│   └── Presentacion-Montones-y-Colas-de-Prioridad-DDYA/
├── 09_Tablas_Hash_y_Conjuntos_Disyuntos/
│   ├── Caracter-Frecuente-y-Palindromo-AYED/
│   ├── Caracter-Mas-Frecuente-en-Cadena-AYED/
│   ├── Conexiones-AYED/
│   ├── Control-de-Lectura-Tablas-Hash-y-Disyuntos-DDYA/
│   ├── Disjoint-Sets-AYED/
│   ├── Hash-Tables-AYED/
│   ├── HashTable-y-Disjuntos-AYED/
│   └── Snipping-Tool-Print-Job-AYED/
├── 10_Proyecto/
│   └── Patinaje-AYED/
├── 11_Evaluaciones_Integradoras/
│   ├── Arenas-Tercio-1-DDYA/
│   ├── Arenas-Tercio-2-DDYA/
│   ├── Arenas-Tercio-3-DDYA/
│   ├── Formato-de-Soluciones-DDYA/
│   ├── Parcial-Final-Practico-DDYA/
│   ├── Preparcial-1-Teorico-DDYA/
│   └── Preparcial-2-DDYA/
└── Microcurriculo-DDYA.md
```

El microcurrículo oficial de DDYA está en [Microcurriculo-DDYA.md](Microcurriculo-DDYA.md).

## Temas del curso

- Análisis de complejidad algorítmica (temporal y espacial).
- Recursión: casos base, recursión de cola, ramificación y poda.
- Dividir y conquistar (merge sort, conjetura de Collatz).
- Estructuras lineales: listas simplemente y doblemente enlazadas, pilas y colas.
- Estructuras jerárquicas: árboles binarios, árboles balanceados por rotación.
- Grafos: representación por matriz/lista de adyacencia, recorridos BFS y DFS, caminos más cortos (Bellman-Ford).
- Tablas hash y manejo de colisiones (encadenamiento, búsqueda binaria, redimensionamiento).
- Montículos binarios (heaps) y heapsort.
- Conjuntos disjuntos (Disjoint Sets / Union-Find).

## Cosas a tener en cuenta

- Cada repositorio corresponde a una actividad puntual (arena, control de lectura, informe, laboratorio, parcial, preparcial o práctica en clase); el tipo de actividad está indicado en la descripción de cada repositorio, no en su nombre.
- Cuando dos archivos eran versiones sucesivas de un mismo ejercicio (el segundo extendía al primero con nueva funcionalidad), se conservaron en un solo repositorio con dos commits secuenciales para mantener la trazabilidad de esa evolución, en vez de crear repositorios separados.
- El proyecto del curso (`Patinaje-AYED`) tiene una estructura de README distinta a la del resto de actividades académicas, ya que corresponde a un proyecto de software y no a una entrega puntual.

## Herramientas

- Python 3
- Lectura de entrada estándar (`stdin`) para la resolución de problemas de jueces en línea (arenas)

## Profesor

Sebastian Camilo Martinez Reyes.

## Cómo usar este repositorio

Este repositorio no contiene código directamente: es una colección de repositorios independientes, uno por actividad, organizados por tema (`00_Fundamentos_de_Programacion/`, `01_Analisis_y_Estrategia_Incremental/`, … `11_Evaluaciones_Integradoras/`). Cada carpeta es un submódulo de git que apunta al repositorio real de esa actividad.

- **Para estudiar un tema**: entra a su carpeta; el README de cada tema lista las actividades y su tipo.
- **Para consultar una actividad puntual**: entra directamente a su carpeta en GitHub (o navega el submódulo) y revisa su propio README.
- **Para tener todo el contenido en tu máquina**:

```bash
git clone --recurse-submodules https://github.com/JuanGuayazanC/Algoritmos-y-Estructuras-de-Datos.git
```

Si ya clonaste el repositorio sin submódulos:

```bash
git submodule update --init --recursive
```
