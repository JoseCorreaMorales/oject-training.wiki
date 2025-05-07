## El Modelo

ViewModel es una representación puramente JavaScript de los datos de tu modelo

```jsx
let personViewModel = {
       firstName: : "John",
       lastName: "Smith"
};        
```

Esto crea una “persona” llamada John Smith, y el método ko.applyBindings() le dice a Knockout.js que use el objeto como ViewModel para la página.

## Vinculación de la del Modelo con la Vista

El valor del atributo **data-bind** indica a Knockout.js qué mostrar en el elemento. En este caso, el enlace de texto indica a Knockout.js que muestre la propiedad firstName del ViewModel.

```html
<p><span  data-bind='text: firstName'></span> Carrito de compras</p>
```

## Propiedades de los observables

Esto se debe a que no hemos expuesto la propiedad firstName a Knockout.js. Cualquier propiedad que desee que Knockout.js rastree debe ser **observable.**

En lugar de asignar valores directamente a firstName y lastName , usamos ko.observable() para agregar las propiedades al rastreador automático 

```jsx
// ❌ Forma incrrecta
let personViewModel = {
            firstName: ko.observable("John"),
            lastName: ko.observable("Smith")
};
ko.applyBindings(personViewModel);
personViewModel.firstName =  "Ryan" ; ❌ No se asignara si se asigna luego del applyBindings

// 🆗 Forma correcta
let personViewModel =  {
      nombre: ko.observable ( "John" ) ,
      apellido: ko.observable ( "Smith" ) 
} ;
```

## Asignación y acceso

> los observables son funciones, **no variables**. Para obtener el valor de un observable, se llama sin argumentos, y para establecerlo, se pasa como argumento.
> 

```jsx
**Obtención/acceso**: **miObservable()
assignación: miObservable(valor) // 🆗

Manera erronea:
miObservable = "valor" //❌  Esto sobrescribirá el observable y hará que Knockout.js
											 // deje de actualizar la vista automáticamente.**
```

## Objecto Personalizado

Los ViewModels también pueden definir métodos para interactuar con sus datos. Por esta razón, los ViewModels suelen **definirse como clases** personalizadas en lugar de objetos genéricos de 

Esta es la forma canónica de definir un ViewModel y activar Knockout.js. Ahora, podemos agregar un método personalizado

```jsx
function PersonViewModel() {
		this.name = ko.observable("John");
		this.lastName = ko.observable("Doe");
		
		this.checkout = function() {
            alert("Checkout");
	}		
}
```

> **La combinación de datos y métodos en un solo objeto es una de las características que definen el patrón MVVM**.
> 

## Binding Intectivo

 En nuestro caso, llama al método checkout() de nuestro ViewModel y debería aparecer un mensaje de alerta

```html
<button data-bind="click: checkout">Checkout</button>
```

## Resumen

Configuración de una aplicación web basada en Knockout.js consta de tres pasos:

1. Creanción de un objecto (clase) y regsitrandolo
2. Vincunlación al elemento HTML con una  de las propiedades definidas 
3. Uso de observables para exponer propiedades a Knockout.js

Una vez configurada la plantilla, pudemos olvidarnos por completo del HTML y concentrarnos únicamente en los datos del ViewModel de la aplicación. **Este es el objetivo de Knockout.js.**