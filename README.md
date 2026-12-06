# Sistema de gestión de impresión concurrente mediante mecanismos de sincronización en Java

Proyecto final del curso de **Sistemas Operativos**. Simula un sistema de impresión compartida en el que varios usuarios envían documentos a un servidor, que los agrega a una cola de capacidad limitada, y una única impresora los procesa en orden FIFO. El objetivo es implementar y comparar los mecanismos de sincronización que usan los sistemas operativos para coordinar hilos que comparten un recurso.

## Mecanismos implementados

| Mecanismo | Dónde se usa |
|---|---|
| Semáforos | `ColaSemaforos` (espacios libres, trabajos disponibles y exclusión mutua) |
| Monitores | `ColaMonitor` (`synchronized`, `wait()` y `notifyAll()`) |
| Mutex | `ColaMutex` (`ReentrantLock` con dos `Condition`) |
| Spinlocks | `ColaSpinlock` (`AtomicBoolean` y `compareAndSet`) |
| Paso de mensajes | `MensajesImpresion` (canal entre usuarios y servidor) |
| Operaciones atómicas | `OperacionesAtomicas` (contadores con `AtomicInteger`) |

Las cuatro colas implementan la misma interfaz, `ColaImpresion`, y se comparan con la misma carga de trabajo.

## Cómo funciona

```
Usuarios (5 hilos) -> Canal de mensajes -> Servidor -> Cola de impresión -> Impresora
```

- Los **usuarios** generan documentos ficticios y envían solicitudes por el canal. No acceden a la cola.
- El **servidor** valida las solicitudes, descarta duplicados, crea los trabajos y los agrega a la cola. Es el único productor.
- La **impresora** retira los trabajos en orden FIFO y simula la impresión (500 ms por página). Es el único consumidor.
- El **hilo principal** configura la simulación, arranca los hilos, coordina el cierre y espera a que terminen.

Con la configuración predeterminada hay ocho hilos: cinco usuarios, el servidor, la impresora y el hilo principal.

**Cierre controlado:** cuando los usuarios terminan, el hilo principal envía el mensaje `FIN_USUARIOS`. El servidor procesa los mensajes anteriores, cierra la cola y la impresora termina los trabajos pendientes. No se usa `Thread.stop()`. Si hay una interrupción, el documento en curso queda en estado `FALLIDO` conservando las páginas procesadas, la impresora continúa con los pendientes y la prueba se marca como fallida.

## Requisitos

- **JDK 21** o superior. No requiere librerías externas.

Comprueba la versión con:

```bash
java -version
javac -version
```

## Estructura del proyecto

```
SistemaImpresion/
├── src/sistemaimpresion/
│   ├── modelo/           SolicitudImpresion, TrabajoImpresion, EstadoTrabajo, EstadoImpresora
│   ├── sistema/          ConfiguracionSimulacion, SistemaImpresion, ServidorImpresion, Usuario, Impresora
│   ├── sincronizacion/   ColaImpresion, ColaSemaforos, ColaMonitor, ColaMutex, ColaSpinlock,
│   │                     MensajesImpresion, MensajeImpresion, TipoMensaje, OperacionesAtomicas
│   ├── estadisticas/     Estadisticas, ResultadoPrueba, Registro
│   ├── pruebas/          GestorPruebas
│   └── principal/        Main (consola), VentanaPrincipal (interfaz gráfica Swing)
├── registros/            Archivos generados por las simulaciones
└── out/                  Archivos compilados
```

## Compilar y ejecutar

Desde la carpeta `SistemaImpresion`:

**Linux / macOS**

```bash
javac -d out $(find src -name "*.java")
java -cp out sistemaimpresion.principal.Main
```

**Windows (PowerShell)**

```powershell
javac -d out (Get-ChildItem -Recurse src -Filter *.java).FullName
java -cp out sistemaimpresion.principal.Main
```

Para abrir la **interfaz gráfica** en lugar del menú de consola:

```bash
java -cp out sistemaimpresion.principal.VentanaPrincipal
```

## Uso

### Menú de consola (`Main`)

1. **Configurar simulación:** modificar los parámetros o restablecer los valores predeterminados.
2. **Ejecutar simulación manual:** elegir uno de los seis mecanismos (los cuatro de cola admiten simular una interrupción).
3. **Ejecutar todas las pruebas:** las 12 simulaciones comparativas y las 2 pruebas complementarias.
4. **Consultar resultados:** resumen de la última ejecución.
5. **Salir.**

### Interfaz gráfica (`VentanaPrincipal`)

Ofrece las mismas funciones en cuatro pestañas (Configurar, Ejecución manual, Todas las pruebas y Resultados), con un área de registro y una tabla de resultados. Las simulaciones se ejecutan en un hilo aparte, por lo que la ventana no se congela.

## Configuración predeterminada

| Parámetro | Valor |
|---|---|
| Usuarios concurrentes | 5 |
| Documentos por usuario | 3 (15 trabajos en total) |
| Capacidad de la cola | 5 trabajos pendientes |
| Páginas por documento | de 1 a 5 |
| Tiempo por página | 500 ms |
| Repeticiones por mecanismo | 3 |
| Intervalo entre solicitudes | de 0 a 1000 ms |
| Impresoras | 1 (fija) |
| Semilla aleatoria | fija |

La configuración no se puede modificar mientras hay una simulación en ejecución. Una simulación con estos valores dura unos 23 segundos, y ejecutar todas las pruebas tarda alrededor de 5 minutos.

## Archivos generados

Cada simulación guarda sus archivos en `registros/simulaciones/SIM-001`, `SIM-002`, etc.:

- `registro_operaciones.txt`: eventos de la simulación, numerados y en orden.
- `resultados_pruebas.csv`: resultados de esa ejecución.

Además, `registros/resumen_comparativo.csv` guarda la comparación entre mecanismos.

> **Nota sobre Excel:** los CSV usan coma como separador y codificación UTF-8. Si Excel muestra todo en una sola columna, ábrelos con **Datos → Desde texto/CSV** y elige la coma como delimitador.

## Criterios de verificación

| Criterio | Qué verifica |
|---|---|
| CP01 | No existen trabajos perdidos |
| CP02 | No existen trabajos duplicados |
| CP03 | Se respeta la capacidad máxima de la cola |
| CP04 | Se garantiza la exclusión mutua (comprobación indirecta) |
| CP05 | Los estados de los trabajos se actualizan correctamente |
| CP06 | En un cierre normal se procesan todos los trabajos aceptados |
| CP07 | Los contadores reflejan correctamente las operaciones |

Una prueba solo es válida si cumple los criterios que le corresponden. Una prueba interrumpida siempre se marca como fallida. Las pruebas complementarias verifican el **paso de mensajes** (con un duplicado inyectado a propósito) y las **operaciones atómicas** (8 hilos × 10 000 incrementos por contador).

## Resultados

Ejecución completa con la configuración predeterminada (promedio de 3 repeticiones válidas por mecanismo):

| Mecanismo | Válidas | Fallidas | Tiempo total (s) | Espera promedio (ms) | Rendimiento (trabajos/s) | CPU (ms) | Cola máx. |
|---|---|---|---|---|---|---|---|
| Semáforos | 3 | 0 | 23.11 | 6143.74 | 0.65 | 10.42 | 5 |
| Monitores | 3 | 0 | 23.03 | 6136.45 | 0.65 | 20.83 | 5 |
| Mutex | 3 | 0 | 23.07 | 6145.52 | 0.65 | 15.63 | 5 |
| Spinlocks | 3 | 0 | 22.75 | 6038.86 | 0.66 | 760.42 | 5 |

- Las 12 simulaciones fueron válidas y las dos pruebas complementarias fueron correctas.
- El tiempo total, la espera y el rendimiento son casi iguales en los cuatro mecanismos: la impresora (500 ms por página) es el cuello de botella.
- La diferencia está en el uso de CPU: los spinlocks consumen mucho más por la espera activa. Los valores de los otros tres están al nivel de la resolución del reloj de CPU y no se distinguen entre sí.

## Limitaciones

- La semilla fija reproduce los datos de entrada, pero no el orden en que se intercalan los hilos, por lo que los tiempos varían entre ejecuciones.
- Los resultados dependen del equipo en que se ejecutan y se obtuvieron con solo 3 repeticiones por mecanismo.
- Los documentos son ficticios: no se procesan archivos reales.

## Autor

- **Estudiante:** Diego [completar apellidos]
- **Curso:** Sistemas Operativos
- **Docente:** [completar]
- **Universidad:** Universidad Nacional de San Agustín de Arequipa
