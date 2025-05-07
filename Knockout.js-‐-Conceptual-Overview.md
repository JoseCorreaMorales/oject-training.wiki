Knockout.js utiliza el patrón de diseño Modelo-Vista-Modelo de Vista (MVVM), una variante del clásico patrón Modelo-Vista-Controlador (MVC).

<!-- ![*patrón de diseño Modelo-Vista-VistaModelo*](attachment:ea63957e-8939-4eed-8a4e-3c5dddccf5cc:image.png) -->

*patrón de diseño Modelo-Vista-VistaModelo*

## **Observables**

Knockout.js usa **observables** para rastrear las propiedades de un ViewModel. Conceptualmente, los observables funcionan como variables JavaScript normales, pero permiten que Knockout.js *observe* sus cambios y actualice automáticamente las partes relevantes de la vista.

![image](https://github.com/user-attachments/assets/23af21e7-5ad8-4b0c-b48b-9733e1c5b537)

 *observables para exponer propiedades de ViewModel*

## **Bindings**

Para conectar un componente de la interfaz de usuario de la vista a un observable específico, es necesario **vincularlo con** un elemento HTML. Tras vincular un elemento a un observable, Knockout.js está listo para mostrar automáticamente los cambios en el ViewModel.

<!--![image.png](attachment:7adec1ca-4e9c-4a57-b153-91f7c708518c:image.png) -->

# **Resumen**

El patrón de diseño Modelo-Vista-Modelo de Vista, los observables y los enlaces constituyen la base de la biblioteca Knockout.js. Una vez comprendidos estos conceptos, aprender Knockout.js se reduce simplemente a descubrir cómo acceder a los observables y manipularlos mediante los diversos enlaces integrados