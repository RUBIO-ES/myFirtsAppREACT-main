# React + Vite

Este proyecto utiliza **React** junto con **Vite** como entorno de desarrollo, ofreciendo una configuración ligera y rápida para trabajar con componentes modernos, Hot Module Replacement (HMR) y reglas básicas de ESLint.

Actualmente existen dos plugins oficiales para integrar React en Vite:

- **@vitejs/plugin-react**: utiliza Babel (o oxc en ciertos entornos) para habilitar Fast Refresh.
- **@vitejs/plugin-react-swc**: emplea SWC como compilador para ofrecer Fast Refresh con mayor rendimiento.

---

## React Compiler

El React Compiler no viene activado por defecto en esta plantilla, ya que puede afectar el rendimiento tanto en desarrollo como en producción.  
Si deseas habilitarlo, puedes consultar la documentación oficial de React para realizar su instalación e integración correctamente.

---

## Configuración avanzada de ESLint

Para aplicaciones orientadas a producción, se recomienda trabajar con **TypeScript** y habilitar reglas de linting con tipado.  

Puedes utilizar la plantilla oficial de React + TypeScript en Vite para integrar `typescript-eslint` y mejorar el control de calidad del código.

---

# Taller 2 - Aplicación en React

## Descripción General

Este proyecto corresponde al Taller 2 y consiste en una aplicación creada con React cuyo propósito es evidenciar el uso de componentes y props dentro de una estructura organizada.

La aplicación está compuesta por diferentes secciones visuales: un Header, una sección demostrativa de Props, un Content que simula un carrito de compras y un Footer con información adicional.  

Todos estos elementos se estructuran desde el componente principal `App.jsx`.

El desarrollo del proyecto permite aplicar conceptos fundamentales como:

- Componentes funcionales  
- Uso de props  
- Renderizado dinámico  
- Organización modular  

---

## Funcionalidades Principales

- Creación de componentes reutilizables.
- Envío de información entre componentes mediante props.
- Separación clara de cada sección en archivos independientes.
- Estructura limpia y organizada.
- Simulación básica de un carrito de compras.
- Ejemplo práctico basado en la documentación de React para explicar el uso de props.

---

## Diseño de la Interfaz

La interfaz está dividida en cuatro componentes principales:

### Header
Se encuentra en la parte superior de la página. Incluye el título y representa la identidad del proyecto.

### Props
Espacio dedicado a mostrar cómo funcionan las props en React.  
Aquí se envían datos desde un componente padre hacia un componente hijo para generar contenido dinámico.

### Content
Representa un carrito de compras simulado.  
Muestra productos, precios y una estructura similar a una tienda virtual.

### Footer
Ubicado en la parte inferior. Contiene referencias e información complementaria del proyecto.

Toda la estructura visual se organiza desde `App.jsx`, que actúa como componente raíz y renderiza cada sección.

---

## Estructura y Arquitectura

El proyecto sigue una arquitectura basada en componentes independientes.

El archivo `App.jsx` funciona como punto principal desde donde se importan y organizan:

- Header  
- Props  
- Content  
- Footer  

Cada componente está en su propio archivo, lo que facilita:

- Mejor mantenimiento del código.
- Mayor claridad en la estructura.
- Posibilidad de reutilización.
- Escalabilidad para futuras mejoras.

La comunicación entre componentes se realiza a través de props, garantizando un flujo de datos claro y ordenado.

---

## Ejemplo de Datos (Automóvil)

Dentro de la sección demostrativa se presentan datos relacionados con un automóvil, enviados desde un componente padre hacia un componente hijo mediante props.

Entre los datos que pueden mostrarse están:

- Marca  
- Modelo  
- Año  
- Color  
- Precio  

Este ejemplo permite entender cómo React renderiza información dinámica respetando que las props son de solo lectura y no deben modificarse directamente en el componente hijo.

---

## Conclusión

Este proyecto sirve como base práctica para comprender el funcionamiento esencial de React.

Se aplican conceptos clave como:

- Componentización  
- Uso de props  
- Modularidad  
- Organización del código  

Además, establece una estructura sólida que puede ampliarse en el futuro con estados, manejo de eventos y una lógica más avanzada.