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

En el panel "SDK Platforms" (a la izquierda del de "SDK Tools" se debe elegir alguno de los dispositivos android que estan disponibles

Si se posee Windows 7, 8 o 10 no tendrán problemas con las configuraciones, si tienen Windows 11, deben asegurarse de que el toggle "Memory integrity" del menú de configuración "Core Isolation" esté apagado.

El siguiente paso es crear una "debug.keystore". Android necesita una _debug keystore_ para instalar y distribuir las APKs en los dispositivos. Para crear una de estas llaves se debe ejecutar el siguiente comando 

_keytool-keyalgRSA-genkeypair-aliasandroiddebugkey-keypassandroid-keystoredebug.keystore-storepassandroid-dname"CN=Android Debug,O=Android,C=US"-validity9999-deststoretypepkcs12_

Este comando va a crear un archivo debug.keystore, guarden la ubicación en donde quedó este archivo ya que será necesario para el siguiente paso.

Ahora deben abrir godot en el proyecto que deseen utilizar para VR (o creen uno si no tenían uno ya creado) y en las opciones que se encuentran en la parte superior del editor ingresan a _Editor -> Editor Settings_
![Imagen sin título](https://user-images.githubusercontent.com/53621825/202116960-ba9c67fe-64bb-4143-8847-90f3cbae8b62.png)

Una vez en esa configuración al final de las subcarpetas, hay una que se llama "Export"

![Imagen sin título2](https://user-images.githubusercontent.com/53621825/202117338-91913ff0-72fa-48b0-ab12-058a696953d9.png)

En esta se deben rellenar los campos de Android Sdk Path y de Debug Keystore con los path respectivos. El path del Sdk se puede obtener desde el Sdk Manager dentro de Android Studio 

Luego en _Proyecto -> Exportar_ hay que cliquear en crear nuevo, seleccionar que sea android y ponerle un nombre, en mi caso le puse oculus:
![godot windows tools 64_OBAvJ4bvTi](https://user-images.githubusercontent.com/53621825/202120571-2e16ef82-f476-473c-80d0-05d580056760.png)

Al crearlo a la derecha aparecen una serie de opciones que se pueden rellenar, las que son importantes son
* Setear en XR Features el XR mode en Oculus mobile vr
* Setear los "Degrees of freedom" en "3DOF and 6DOF"
![Imagen sin título4](https://user-images.githubusercontent.com/53621825/202125071-91102861-d236-47d2-9bf0-d6dec70d7c3f.png)

En caso de que el editor reclame que no posee alguna de las dos arquitecturas hay que desmarcar su toggle en el menu de exportación en donde nos encontramos ahora

![Imagen sin título5](https://user-images.githubusercontent.com/53621825/202125069-a81750db-402e-4966-bd43-4ca9e2b2411d.png)

Yap

Teniendo esto listo es hora de setear el visor para poder ser usado en desarrollo (y no unicamente para ejecutar aplicaciones ya establecidas)

Para hacer esto se puede seguir la documentación oficial de Oculus que se encuentra [acá](https://developer.oculus.com/documentation/native/android/mobile-device-setup/ )

Si todo está seteado correctamente, al conectar el visor, debería aparecer un icono de Android en la esquina superior derecha de Godot

![Imagen sin título3](https://user-images.githubusercontent.com/53621825/202119223-98941cc6-4fa4-4836-9253-10e129a7584e.png)

Al hacer clic en ese icono se buildeará la apk, se instalará en el visor y se ejecutará. 

no creo realmente que lo que viene quede bien aquí, TODO: reordenar




# Oculus Quest Toolkit

Para utilizar el toolkit el primer paso es clonar el repositorio: [https://github.com/NeoSpark314/godot_oculus_quest_toolkit](https://github.com/NeoSpark314/godot_oculus_quest_toolkit)

En el repositorio se encuentra tanto el toolkit en si como distintas escenas demostrativas que pueden servir de guía

# Compilando godot

Para compilar godot se necesita:
- Python 3.5 o más
- Scons 3.0 o más ([https://scons.org/pages/download.html](https://scons.org/pages/download.html), luego de descargar scons hay que ubicarse en el directorio en donde se encuentre y hacer _python setup.py install_

Se deben setear distintas variables de entorno 
ANDROID_SDK_ROOT en la carpeta donde se encuente el android sdk
ANDROID_HOME en la carpeta donde se encuentre el android sdk
ANDROID_NDK_ROOT en la carpeta donde se encuentre el android ndk
ANDROID_NDK_HOME en la carpeta donde se encuentre el android ndk

Alguno de estos paths permite que scons reconozca android como una opción valida para compilar, si no se poseen estas variables de entorno se podrá compilar godot unicamente para windows, por lo que no se podría ejecutar el programa en el visor de VR

Luego se debe ir al path del sdk y ejecutar:

_.\sdkmanager --licenses_

Esto es para aceptar las licencias necesarias para trabajar con dispositivos android

Despues en la misma ubicación ejecutar:

_.\sdkmanager "platform-tools" "build-tools;30.0.3" "platforms;android-29" "cmdline-tools;latest" "cmake;3.10.2.4988404"

Luego en la carpeta donde se posee el código fuente de godot hacer:

_scons platform=android target=template_release android_arch=armv7_
_scons platform=android target=template_release android_arch=arm64v8_
_scons platform=android target=template_debug android_arch=armv7_
_scons platform=android target=template_debug android_arch=arm64v8_
_cd platform/android/java_

_.\gradlew generateGodotTemplates_

esto para generar los templates de exportación de godot, luego si se desea remover estos templates hay que hacer

_.\gradlew cleanGodotTemplates_

Para compilar el editor para correrlo con Windows sería simplemente:

_scons platform=windows_

Para poder ejecutar este ultimo comando se necesita tener algun compilador de c++ instalado en el computador, si no se posee uno la manera más simple de adquirir uno y que se seteen automaticamente las variables de entorno y esas cosas, es descargar visual studio, este se va a encargar de hacer todo al instalarse (hay que seleccionar las opciones que dicen c++ al momento de descargarlo)

Tanto el ejecutable para windows como las apk para android se encontrarán en la carpeta bin dentro de la carpeta donde se posee godot

Para compilar con modulos personalizados se debe agregar el parametro "modules" luego de scons 
con el siguiente formato

_custom_modules="../modules,/abs/path/to/modules,~/src/godot_modules"_

Y eso :) 



