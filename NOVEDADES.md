## 2026.12.06
- Nombres de carpeta y extensiones de archivo editables en la interfaz («Qué buscar»), guardados en ajustes.json. Las extensiones limitan lo que se cuenta del contenido.
- Las fechas de contenido se calculan después de terminar de listar las carpetas, en paralelo (8 hilos).
- La lista se redibuja como mucho una vez por segundo durante la búsqueda.

## 2026.11.07
- Ordenar por cualquier columna haciendo clic en su cabecera (carpeta, fecha de creación y de modificación, archivos, tamaño, fechas del contenido).
- Filtro por fecha del contenido: elige «creación» o «modificación», un rango (AAAA-MM-DD) y se muestran las carpetas con al menos un archivo dentro del rango. Atajos de últimos 7, 30 y 365 días.
- Columnas con fechas del contenido («desde → hasta») y archivos/tamaño, calculadas en segundo plano.
- Interfaz rediseñada: tarjetas por zona, barra de progreso, menú contextual (abrir, copiar ruta) y scroll horizontal.
- Primera versión: buscador recursivo de carpetas DCIM, Camara, Videos (y sus variantes) en los discos locales o en una carpeta concreta.
- Instalador para Windows sin permisos de administrador (trae su propio Python).
- Actualización automática desde la web del proyecto, con copia de la versión anterior y botón para revertir.
