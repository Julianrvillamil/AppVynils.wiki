**Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan.**

### Tareas:
1. **Diseño UX/UI del catálogo de álbumes:**
   - Crear wireframes de la pantalla principal que liste los álbumes.
   - Definir el layout en XML para mostrar una lista de álbumes (usando RecyclerView).
   - Implementar una vista atractiva para los elementos de la lista, incluyendo imágenes de los álbumes, nombres y pequeños descriptores ( si existen datos desde el API REST).
  
2. **Implementación de la API REST (Backend):**
   - Definir un modelo de datos en Kotlin para representar un álbum (nombre, imagen, descripción, etc.).
   - Configurar las dependencias para realizar peticiones REST (por ejemplo, usando Retrofit).
   - Implementar la lógica para hacer una llamada HTTP GET que obtenga el catálogo de álbumes desde el backend.
   - Manejar los estados de carga y errores (loading, success, error).

3. **Control de navegación:**
   - Configurar la navegación desde el catálogo al detalle de un álbum (para la HU02).
   - Definir una transición fluida entre las pantallas.

## Mockup
[HU01-Mockup](https://www.figma.com/design/fYpBbbGhOBTcCBnHxCcrII/Vinilos?node-id=19-710&t=G4BQvZohwxrU6u2e-4)