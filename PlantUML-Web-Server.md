# Integración de Diagramas UML en Markdown con PlantUML Web Server

## Introducción

Este documento proporciona una guía sobre cómo integrar diagramas UML en documentos Markdown usando el PlantUML Web Server. PlantUML es una herramienta que permite crear diagramas UML de manera rápida y sencilla, y su servidor web facilita integrar estos diagramas en documentos de Markdown.

## Creación de Diagramas UML

Para crear un diagrama UML:

1. Visita [PlantUML Web Server](https://www.plantuml.com/).
2. Escribe o pega el código PlantUML para tu diagrama.
3. El servidor web generará una URL que contiene tanto el diagrama como el código fuente.

## Integración en Markdown

Una vez que tienes tu diagrama UML, puedes integrarlo fácilmente en un documento Markdown de la siguiente manera:

### Incluir Imagen del Diagrama

- **URL de la Imagen**: Después de estilizar el diagrama, utiliza la URL del diagrama generado para insertarlo como una imagen en tu Markdown, solo agrega https: al principio de la URL.
 
![image](https://github.com/HGM-submissions/gestion-de-personal-docs/assets/33851978/7e8e6b4e-9f2a-45d9-9280-9eb2fb25203d)

  Ejemplo:  
  `![Diagrama UML](https://www.plantuml.com/plantuml/png/...codigo_del_diagrama...)`

### Vincular al Código Fuente del Diagrama

- **URL del PlantUML Web Server con Código**: Proporciona un enlace directo al PlantUML Web Server, donde otros pueden ver tanto el diagrama como el código fuente. Una vez generado el código de la URL para la imagen, sólo resta cambiar /png/ por /umla/ en la URL. 
 
![image](https://github.com/HGM-submissions/gestion-de-personal-docs/assets/33851978/69cc1303-568e-4771-9aff-f2d813dd88e0)
![image](https://github.com/HGM-submissions/gestion-de-personal-docs/assets/33851978/298ee221-2390-447a-93a3-ead8ed35d208)

  Ejemplo:  
  `[Ver Diagrama y Código](https://www.plantuml.com/plantuml/umla/...codigo_del_diagrama...)`

## Ejemplo

```markdown
![Diagrama UML](https://www.plantuml.com/plantuml/png/LSz13eCW40NG_PnYUW0MmBxn7iQ5hL29o10xhfhUlKn5enju7tu8qxovNtYT8znuTBF3H-oVavfIU8qCRUWWqU3mltm0CTF28M7M9vkJRJMjN7PzIUQIfEb3TEWrVA6b3Y2WKdTvkyBii92rIBhP7ABja8hC8LlbjqlvHEFIK4Ry0G00)

[Ver Diagrama y Código](https://www.plantuml.com/plantuml/uml/LSz13eCW40NG_PnYUW0MmBxn7iQ5hL29o10xhfhUlKn5enju7tu8qxovNtYT8znuTBF3H-oVavfIU8qCRUWWqU3mltm0CTF28M7M9vkJRJMjN7PzIUQIfEb3TEWrVA6b3Y2WKdTvkyBii92rIBhP7ABja8hC8LlbjqlvHEFIK4Ry0G00)
