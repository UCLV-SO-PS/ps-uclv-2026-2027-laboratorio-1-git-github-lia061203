# Monitor de procesos — Laboratorio 1

**Asignatura:** Programación de Sistemas.
**Estudiante:** Liannah Maria Perez Perez.
**Carrera:** Ciencias de la Computación, tercer año.
**Nota:** 5

## Objetivo

Practicar el seguimiento de cambios con Git mediante un monitor sencillo
para Linux. El programa muestra el usuario, el PID, el PID del proceso
padre y datos de memoria obtenidos mediante sysinfo().

## Compilación y ejecución

Se necesitan GCC y Make en Linux. Desde la carpeta del proyecto:

```bash
make
./process_monitor
```

Para eliminar el ejecutable generado:

```bash
make clean
```

El ejecutable y los archivos objeto se excluyen del seguimiento mediante
.gitignore. Los valores de memoria se expresan en MiB, teniendo en cuenta
mem_unit. La memoria utilizada se calcula como total menos libre; incluye
memoria que Linux puede emplear en cachés y no equivale a memoria no recuperable.

## Operaciones registradas

- Creación de la estructura inicial y primer commit del programa.
- Incorporación del usuario y los identificadores de procesos.
- Desarrollo de la consulta de memoria en feature-memoria y fusión en main.
- Comparación de cambios entre versiones y ramas con git diff.
- Creación de dos ramas desde la versión 1.0 y modificación de la misma línea.
- Fusión que produce un conflicto real y resolución conservando la versión entrante.
- Eliminación de las ramas una vez fusionadas.
- Registro de un cambio no deseado y reversión con git revert, conservando el historial.

El repositorio ya estaba clonado por Codespaces desde Classroom, por lo
que main y el remoto origin estaban configurados al comenzar. Las
operaciones de terminal se agruparon mediante un script de apoyo.

## Consultar el historial

```bash
git --no-pager log --oneline --graph --all --decorate
git status
```

El grafo permite localizar la fusión con dos padres. El commit de reversión
restaura la versión 2.0 sin borrar el cambio accidental del historial.
Los identificadores, la memoria y el usuario de Linux dependen del entorno;
en Codespaces el usuario mostrado por el programa suele ser codespace.
