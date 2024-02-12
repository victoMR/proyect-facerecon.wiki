# Documentación del Código: Sistema de Reconocimiento Facial
## Objetivo General

El objetivo principal de este código es implementar un sistema de reconocimiento facial para gestionar la entrada y salida de alumnos en una universidad. Utiliza la biblioteca face_recognition junto con OpenCV para realizar el reconocimiento en tiempo real.
Librerías Utilizadas

*     face_recognition: Biblioteca de Python para el reconocimiento facial.
*     cv2 (OpenCV): Biblioteca de visión por computadora para el procesamiento de imágenes y video.
*     numpy: Biblioteca para operaciones matriciales y numéricas en Python.
*     time: Módulo para la manipulación de tiempo en Python.

## Cómo Usar el Código

    ### Requisitos previos:
        Asegúrate de tener Python instalado en tu sistema.
        Instala las dependencias ejecutando: pip install -r requirements.txt.

    ### Ejecución:
        Abre una terminal y navega al directorio del proyecto.
        Ejecuta el script principal faceRecon.py: python faceRecon.py.

   ###  Observaciones:
        Ajusta la cámara correctamente según la configuración de tu sistema.
        Las imágenes de los alumnos deben estar organizadas en el directorio img/.

## Explicación del Código
### Clase Node

    Propósito:
        Representa un nodo en el árbol binario utilizado para organizar las imágenes por persona.

    Atributos:
        name: Nombre asociado al nodo.
        images: Lista para almacenar las imágenes asociadas al nodo.
        left, right: Nodos izquierdo y derecho del árbol respectivamente.

### Función create_image_tree

    Propósito:
        Crea y organiza un árbol binario de imágenes según las personas.

    Procedimiento:
        Se crean nodos para cada persona.
        Se asignan imágenes a cada nodo según rangos específicos.
        Se construye y retorna el árbol binario.

### Función load_images

    Propósito:
        Carga imágenes y las asigna a un nombre específico.

    Parámetros:
        name: Nombre asociado a las imágenes.
        start, end: Números de la primera y última imagen respectivamente.

    Resultado:
        Retorna una lista de tuplas (imagen, nombre).

## Usabilidad

    Facilidad de Uso:
        El código es fácil de usar siguiendo las instrucciones proporcionadas.
        La modularidad del código facilita la incorporación de nuevas imágenes y personas.

    Consideraciones:
        Asegúrate de tener una cámara conectada y configurada correctamente.
        Organiza las imágenes de los alumnos en el directorio img/ de acuerdo con las especificaciones.

## Pros y Contras del Código
### Pros

    Reconocimiento en Tiempo Real:
        El sistema realiza el reconocimiento facial en tiempo real utilizando OpenCV y face_recognition.

    Organización Eficiente:
        Las imágenes se organizan en un árbol binario, facilitando la expansión del sistema a más personas.

    Facilidad de Mantenimiento:
        La modularidad y la estructura del código facilitan el mantenimiento y la adición de nuevas funcionalidades.

### Contras

    Dependencia de la Calidad de Imágenes:
        La precisión del reconocimiento puede depender de la calidad de las imágenes y la iluminación.

    Rendimiento en Raspberry Pi:
        En dispositivos con recursos limitados como Raspberry Pi, el rendimiento podría verse afectado con un gran número de imágenes.

## Conclusiones

Este código ofrece una solución funcional para el reconocimiento facial en un entorno universitario. La modularidad y la estructura del árbol binario permiten una fácil expansión y mantenimiento. Sin embargo, se deben considerar las limitaciones en términos de calidad de imágenes y rendimiento en dispositivos con recursos limitados.