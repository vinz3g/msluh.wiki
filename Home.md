Materia: Utilidades y herramientas de software libre.

Proyecto final

Documentación del proyecto

Este proyecto desarrolla el ejercicio Getting Started with Rails disponible en http://guides.rubyonrails.org/getting_started.html

Es una guía para aprender como:

Cómo instalar rails, crear una aplicación Rails nueva, y conectar su aplicación a una base de datos.
El diseño general de una aplicación Rails.
Los principios básicos de la MVC (Modelo, Vista, Controlador) y el diseño de RESTfUL.
Cómo generar rápidamente el arranque de una aplicación Rails.

En las instrucciones del proyecto se recomienda el uso de la plataforma Openshift de Red Hat para el host de la aplicación, porque al ser un hosting gratuito nos evita el tener que pagar.

Sin embargo mi experiencia personal no fue satisfactoria con esta plataforma.

Aunque es una plataforma que ofrece ventajas como la instalación de un solo clic y que funcionan bien, por citar un ejemplo, con Wordpress; en el caso de Ruby on Rails tuve muchos  problemas.

Primero que solo se instala la parte de Ruby y no la de Rails , no es difícil de instalar pero desequilibra que no este documentado, segundo que los permisos necesarios para correr Rails no funcionan correctamente y la aplicación solamente logra crear el proyecto pero no correr las gemas adecuadamente.

Por todo lo anterior decidí migrar a la plataforma de DigitalOcean en donde probé con una maquina virtual de 512 M de memoria pre instalada y funciono bien, sin embargo a la hora de correr las gemas estas fallaron, mostrándome falta de memoria. Aumente la capacidad de la máquina a 1 gb y corrió perfectamente la aplicación.

En cuanto al desarrollo del ejercicio no tuve mayores complicaciones en configurar Git para que se enlazará con Github y en el desarrollo del proyecto.

Sin embargo es un ejercicio que peca de didáctico se hace muy largo y enredado por momentos.

Mi conclusión es que Ruby on Rails es un framework con muchas ventajas para crear aplicaciones por su modelo de desarrollo, pero con la desventaja que es un sistema que tiene su versión más madura en 1.9.3 y la 2.0 y las más actuales presentan incompatibilidad con muchos proyectos.

Además de que es programa que presenta muchos problemas con su permiso de seguridad.