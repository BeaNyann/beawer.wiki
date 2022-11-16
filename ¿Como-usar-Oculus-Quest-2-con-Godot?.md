Para compatibilizar el desarrollo en Godot para un dispositivo quest existe un toolkit que se encuentra en [este repositorio](https://github.com/NeoSpark314/godot_oculus_quest_toolkit), en su wiki explican gran parte de lo que hay que hacer, pero trataré de incluir lo escencial acá, por ahora va a estar bien incompleto y extraño pero iré iterando para que quede más bonito <.<

Veré dos casos
* Desarrollar un programa para VR con una versión de godot ya compilada (es decir, sin utilizar modulos externos)
* Desarrollar un programa para VR compilando godot (para poder añadirle modulos externos)

# VR con godot pre-compilado

El toolkit que permite utilizar godot con Oculus Quest se encuentra actualizado hasta la versión 3.3 de Godot (Actualizaron que ahora debería soportar también la 3.4.5 pero no lo he comprobado personalmente <.<)

El primer paso es descargar godot 3.3, esto se puede hacer en [este link](https://downloads.tuxfamily.org/godotengine/3.3/)

Los visores Oculus son básicamente un dispositivo android, por lo que se debe configurar Godot para desarrollo en android, para esto se deben instalar _adb_ y _jarsinger_ en el ambiente de Godot

Para setear Godot para poder exportar a android se debe instalar openjdk 11
eso se puede hacer con _winget install Azul.Zulu.11.JDK_

También se debe descargar android sdk, este viene en android studio, el que debe ser versión 4.1 o más, se puede descargar en [este link](https://developer.android.com/studio) 

Una vez instalado android studio, en la ventana de inicio debemos hacer clic en el desplegable "More Actions" y presionar la opción que dice "Sdk Manager" tal como se ve en la siguiente imagen:
![studio64_Y6mXXGqcET](https://user-images.githubusercontent.com/53621825/202103183-9a3c09e9-8862-4afe-980a-d0349f8f8456.png)

Luego dentro del Sdk Manager, en el panel "SDK Tools":
![studio64_ny9Pbb31tu](https://user-images.githubusercontent.com/53621825/202103178-89277916-edba-4259-9ff8-00d633887543.png)

Se deben seleccionar las siguientes opciones:
* Android SDK Platform-Tools
* Android SDK Build-Tools
* Android SDK Command-line Tools (latest)
* Cmake
* NDK
Al presionar Ok estas se descargarán e instalarán



