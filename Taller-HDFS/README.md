# Taller de Configuración y Pruebas - Clúster Hadoop HDFS & Spark

[cite_start]**Autor:** Jesús Alberto Puenayan Quiceno [cite: 2]
[cite_start]**Institución:** Pontificia Universidad Javeriana [cite: 2]
[cite_start]**Materia:** Computación de Alto Desempeño [cite: 2]

[cite_start]Este repositorio contiene la documentación y las pruebas de funcionamiento de un clúster distribuido utilizando el Sistema de Ficheros Distribuido Hadoop (HDFS)[cite: 4]. [cite_start]El entorno está configurado bajo un modelo de maestro y esclavo (NameNode y múltiples DataNodes) para el almacenamiento y procesamiento de altos volúmenes de datos[cite: 8, 9]. Además, se incluye la validación de integración con Apache Spark mediante PySpark.

---

## Consideraciones Críticas: Dependencias de Java y Versiones de HDFS

[cite_start]Al desplegar versiones recientes de Hadoop (como la versión 3.5.0 utilizada en este taller [cite: 92]), la gestión de dependencias de Java requiere un cuidado especial. Las versiones modernas de HDFS y Spark son estrictas respecto al entorno de ejecución (JVM):

* [cite_start]**Transición a Java 17:** En este clúster, la ejecución se configuró utilizando la versión de Java 17 (`java-17-openjdk-17.0.19.0.18-2.el9_1.x86_64`) en lugar de versiones más antiguas[cite: 96, 161].
* [cite_start]**Configuración del Entorno (`hadoop-env.sh`):** Es necesario que la variable `JAVA_HOME` apunte a la ruta exacta del JDK dentro del archivo `/Hadoop/etc/hadoop/hadoop-env.sh` para evitar fallos en la ejecución[cite: 93, 94].
* **Librerías Nativas:** Las versiones de HDFS requieren la vinculación de sus librerías nativas. [cite_start]Esto se configuró mediante las variables `HADOOP_OPTS` y `HADOOP_COMMON_LIB_NATIVE_DIR` apuntando a `$HADOOP_HOME/lib/native`[cite: 60, 61].
* [cite_start]**Gestión de Memoria (Garbage Collection):** Se implementó ParallelGC asignando un máximo de 4 GB de memoria de heap para el NameNode (`-XX:+UseParallelGC -Xmx4g`) para garantizar la estabilidad del servicio maestro[cite: 56, 62].

---

## Arquitectura y Configuración del Clúster

[cite_start]El clúster está diseñado para proveer alta tolerancia a fallos mediante la replicación de información en varios equipos[cite: 10, 65]. 

### Nodos Configurados
[cite_start]La información del clúster se asignó utilizando directamente los nombres de red de cada equipo[cite: 151]:
* [cite_start]**Master (NameNode):** `cadhead02` [cite: 155][cite_start], `cadclient02` [cite: 154]
* [cite_start]**Workers (DataNodes):** `cad02-w000` a `cad02-w004` [cite: 156, 157, 158, 159, 160]

### Parámetros Principales (`hdfs-site.xml`)
* [cite_start]**Replicación (`dfs.replication`):** Configurado en `2`, lo que significa que cada bloque de datos tendrá dos copias físicas en el clúster[cite: 68, 74].
* [cite_start]**Permisos (`dfs.permissions`):** Desactivado (`false`) para facilitar el entorno de prácticas[cite: 40, 74].
* [cite_start]**WebHDFS (`dfs.webhdfs.enabled`):** Habilitado (`true`) para permitir interacciones mediante servicios web[cite: 68, 74].

---

## Pruebas de Integración (Hadoop + Spark)

Para validar el clúster, se diseñó un script en Jupyter Notebook que inicializa una sesión de Spark y realiza operaciones de lectura/escritura directamente sobre el sistema HDFS.

1.  **Sesión en Memoria (Spark):** Se genera un DataFrame de prueba con el estado de las tecnologías.
2.  **Escritura Física (Hadoop):** Se escribe el DataFrame en formato `.parquet` en la ruta distribuida `hdfs:///user/estudiante/test_integracion`.
3.  **Lectura:** Se recuperan los datos escritos para confirmar que los bloques fueron guardados correctamente por el NameNode.

---

## Cheat Sheet: Comandos Básicos de HDFS

A continuación, se documentan los comandos operativos ejecutados durante el taller:

* [cite_start]**Explorar (`hdfs dfs -ls /`):** Lista el contenido del directorio raíz, validando la estructura del NameNode[cite: 296, 299].
* [cite_start]**Explorar Recursivo (`hdfs dfs -ls -R /nombreA`):** Lista todo el árbol de directorios y archivos de forma recursiva, ideal para auditar estructuras complejas[cite: 301, 302].
* [cite_start]**Crear Directorio (`hdfs dfs -mkdir /nombreA`):** Genera un directorio de primer nivel[cite: 303, 306]. [cite_start]Al utilizar el parámetro `-p` se crean árboles de directorios completos automáticamente[cite: 309, 311].
* [cite_start]**Subir Archivos (`hdfs dfs -put local /dest/`):** Transfiere un archivo desde el sistema local al clúster HDFS[cite: 314, 317].
* [cite_start]**Leer Archivos (`hdfs dfs -cat /fichero`):** Muestra el contenido de un archivo alojado en el clúster directamente en la salida estándar[cite: 323, 324].
* [cite_start]**Descargar (`hdfs dfs -get /origen /local`):** Realiza la operación inversa, extrayendo archivos o directorios completos desde HDFS hacia el disco local[cite: 332, 333].
* [cite_start]**Copiar Internamente (`hdfs dfs -cp /dirA /dirB`):** Copia archivos o directorios exclusivamente dentro del sistema HDFS, sin tráfico hacia el sistema local[cite: 341, 342].
* [cite_start]**Eliminar (`hdfs dfs -rm`):** Se utiliza para la limpieza de datos y la eliminación de carpetas[cite: 365].

---

## Conclusiones

* [cite_start]Se logró configurar correctamente el entorno de Hadoop HDFS para el almacenamiento distribuido de datos[cite: 350].
* [cite_start]La creación de directorios y la asignación de permisos permitieron preparar el clúster para administrar archivos[cite: 351].
* [cite_start]El uso de réplicas en HDFS mejora la disponibilidad de la información y reduce el riesgo de pérdida de datos[cite: 354].
* [cite_start]La integración y ejecución exitosa valida que el entorno configurado opera de forma correcta[cite: 357, 359].
* Para evitar reprocesos futuros es buena idea revisar las dependencias de las nuevas versiones de hdfs, esto pues entre versiones pueden dejar de soportar diferentes versiones de Java, tal como paso al momento de configurar el cluster actual.