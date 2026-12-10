# SATAJNIA — Othello 3D Tetraédrico (WebXR / VR)

Prototipo experimental de juego de estrategia tridimensional inspirado en Othello, diseñado sobre una red de crecimiento tetraédrico puro sin coordenadas cartesianas artificiales y gobernado por las leyes de la **perspectiva y visibilidad óptica**.

🔗 **Jugar ahora en Web / VR:** [https://satajnia.github.io/Othello3d/](https://satajnia.github.io/Othello3d/)

---

## Principios del Universo SATAJNIA

* **Geometría Tetraédrica Pura:** El tablero no existe de antemano. Nace de una esfera gris semilla y crece en el espacio mediante aristas y nodos en direcciones tetraédricas.
* **Principio de Existencia por Visibilidad:** Solo existe y es jugable aquello que entra limpiamente en el cono de visión desde tu **Punto de Vista** activo. Si una esfera queda eclipsada detrás de otra, deja de existir para esa jugada.
* **Recuento Óptico (Victoria por Perspectiva):** No gana quien acumula más fichas en total, sino quien logra que su punto de vista active contenga el **mayor número de fichas propias visibles**, eclipsando las del rival.

---

## Los 4 Actuadores y Controles

| Actuador | Pantalla / Ratón | Mandos VR (WebXR) | Función |
| :--- | :--- | :--- | :--- |
| **Construir** | Toca una esfera $\rightarrow$ elige dirección | Apunta con láser + **Gatillo** | Expande la red añadiendo un nuevo nodo tetraédrico. |
| **Ficha** | Toca esfera gris o ficha propia | Apunta con láser + **Gatillo** | Coloca o traslada una ficha y captura líneas rectas visibles. |
| **Pto. Vista** | Toca una esfera | Apunta con láser + **Gatillo** | Funda una estación de observación ("parada") a 4 aristas de distancia. |
| **Mover POV** | Toca o desplaza parada | Botón **B / Y** o láser + **Gatillo** | Cambia o orbita entre tus puntos de vista activos. |
| **Ancla Elástica** | Mantén pulsado el botón inferior | Mantén pulsado **Grip (lateral)** | Te sumerge al interior de la red y te devuelve elásticamente al soltar. |

---

## Cómo probarlo en Realidad Virtual (Meta Quest / WebXR)

1. Abre el navegador web dentro de tus gafas VR.
2. Entra en `https://satajnia.github.io/Othello3d/`.
3. Pulsa el botón **VR** en la barra superior para iniciar la sesión inmersiva.
