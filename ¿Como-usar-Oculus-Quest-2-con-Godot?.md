Para compatibilizar el desarrollo en Godot para un dispositivo quest existe un toolkit que se encuentra en [este repositorio](https://github.com/NeoSpark314/godot_oculus_quest_toolkit), en su wiki explican gran parte de lo que hay que hacer, pero trataré de incluir lo escencial acá, por ahora va a estar bien incompleto y extraño pero iré iterando para que quede más bonito <.<

Veré dos casos
* Desarrollar un programa para VR con una versión de godot ya compilada (es decir, sin utilizar modulos externos)
* Desarrollar un programa para VR compilando godot (para poder añadirle modulos externos)

# VR con godot pre-compilado

El toolkit que permite utilizar godot con Oculus Quest se encuentra actualizado hasta la versión 3.3 de Godot (Actualizaron que ahora debería soportar también la 3.4.5 pero no lo he comprobado personalmente <.<)

El primer paso es descargar godot 3.3, esto se puede hacer en [este link](https://downloads.tuxfamily.org/godotengine/3.3/)

Los visores Oculus son básicamente un dispositivo android, por lo que se debe configurar Godot para desarrollo en android, para esto se deben instalar _adb_ y _jarsinger_ en el ambiente de Godot

Para setear Godot para poder exportar a android se debe 