**Nombre:** Pari Charrez Dean Diego  
**Rol:** Backend

### Día 1 — Inicio y planificación del Backend
Buenos días. Por parte del Backend, hoy comenzaré preparando la estructura del proyecto y configurando las tecnologías que utilizaremos, como Python, Django y PostgreSQL. También revisaré cómo estará organizada la base de datos para los almacenes, productos e inventario.

Mi objetivo es dejar preparada la estructura inicial para comenzar con los primeros módulos. Por el momento, no tengo bloqueos, pero necesitaré coordinar con Frontend los datos que necesitarán consumir desde la API.

---

### Día 2 — Productos y consulta de stock
Ayer avancé con la configuración del proyecto y la estructura de la base de datos. Hoy continuaré con el módulo de productos y almacenes, implementando las operaciones para registrar, consultar y actualizar productos.

También trabajaré en las consultas de stock, para que el sistema pueda mostrar las cantidades físicas, reservadas y disponibles de cada producto. Necesitaré coordinar con Frontend los endpoints y con QA las validaciones de estas operaciones.

---

### Día 3 — Entradas y salidas de inventario
Ayer avancé con el registro de productos y las consultas de stock. Hoy trabajaré en la lógica de los movimientos de inventario, principalmente las entradas y salidas de productos.

Desde el Backend implementaré las validaciones para evitar que se realicen salidas cuando no existe stock disponible. También coordinaré con Frontend el envío de los datos de los movimientos y con QA las pruebas de estos procesos.

---

### Día 4 — Pruebas del stock y el Kardex
Ayer avancé con los movimientos de inventario y sus validaciones. Hoy me enfocaré en comprobar que cada entrada y salida actualice correctamente el stock y el Kardex.

También revisaré los cálculos de costos utilizando los métodos de promedio ponderado y FIFO o PEPS. Coordinaré con QA las pruebas para verificar que las cantidades y los costos sean correctos. Si encontramos algún error, lo revisaré para corregirlo antes de la demostración.

---

### Día 5 — Revisión y demostración
Ayer realizamos las pruebas del stock y el Kardex, y revisamos los errores encontrados. Hoy terminaré de revisar los endpoints del Backend y verificaré que las operaciones principales funcionen correctamente.

También coordinaré con Frontend para comprobar que las pantallas puedan comunicarse correctamente con la API y con QA para confirmar los resultados de las pruebas. Como resultado, tendremos una primera versión funcional del módulo de almacén para presentarla al Product Owner.

Como siguiente paso, quedaría continuar con funcionalidades complementarias, como las reservas avanzadas, las integraciones con otros módulos del ERP y la generación de archivos PLE para SUNAT.