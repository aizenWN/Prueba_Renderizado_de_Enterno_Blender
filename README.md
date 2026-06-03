# Estudio de Renderizado Avanzado, Iluminación y Texturizado 3D

Este proyecto constituye una prueba técnica de concepto enfocada en el dominio de herramientas de renderizado fotorrealista, composición de entornos complejos y comportamiento físico de la luz y materiales. Cada objeto de la escena fue modelado individualmente desde cero.

## 🛠️ Especificaciones Técnicas y Herramientas
* **Software de Modelado y Renderizado:** Blender (Motor de renderizado: Cycles / Eevee)
* **Técnicas Clave:** Modelado poligonal, sistemas de partículas, mapeo de texturas (PBR) y configuración de iluminación de estudio.

## 💡 Áreas de Control Técnico Evaluadas

### 1. Modelado Individual y Composición de Escena
Desarrollo de modelos poligonales independientes (vajilla, elementos de panadería, jarras y piezas personalizadas con texto extruido). La composición integra múltiples objetos en un entorno controlado para evaluar la profundidad de campo y la interacción geométrica entre mallas.

### 2. Sistemas de Partículas y Texturizado PBR
* **Partículas:** Implementación de sistemas de partículas para la distribución matemática, aleatoria y realista de elementos superficiales (ej. ajonjolí/chispas sobre los modelos).
* **Texturas:** Aplicación de mapas de texturas con propiedades de rugosidad (Roughness) y relieve (Bump/Normal maps) para simular materiales realistas como cerámica, líquidos y mantelería textil cuadriculada.

### 3. Estudio de Iluminación y Entornos
Configuración de esquemas de iluminación dinámicos para analizar la proyección de sombras, reflejos especulares sobre superficies pulidas (como las letras metálicas verdes "ALEJANDRO") y la refracción sutil de la luz en entornos cerrados.

## 📂 Estructura del Repositorio
* `/Modelos`: Archivos `.blend` maestros con la geometría base.
* `/Renders`: Capturas en alta resolución desde diferentes ángulos de cámara y condiciones de luz.

---
*Proyecto desarrollado para validación de capacidades en renderizado y diseño digital fotorrealista.*
