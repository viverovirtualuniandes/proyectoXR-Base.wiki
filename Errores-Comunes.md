<h1 align="center">
<img src="https://github.com/user-attachments/assets/93a61d72-c548-4c19-acf5-ee96edca85d9" alt="Banner" style="width:100%;"/>
</h1>

## 🎇 Introducción ##

En esta sección se recogen algunos de los errores más comunes que pueden surgir al iniciar un proyecto XR en Unity utilizando XR Plugin Management, OpenXR, y XR Interaction Toolkit (versión 3.0.1). Estos problemas pueden variar desde configuraciones incorrectas de los perfiles de interacción con los Oculus Touch Controllers hasta incompatibilidades con ciertos dispositivos o versiones de software. Esta guía tiene como objetivo proporcionar soluciones rápidas y recomendaciones para resolver estos errores, facilitando así el proceso de desarrollo y asegurando una experiencia más fluida al utilizar este proyecto como base para aplicaciones de realidad extendida (XR).


## ⚙️ Errores y su solución ##

A lo largo del curso, se proporcionan módulos descargables, que contienen paquetes de Unity necesarios para cada módulo. A continuación, se describen los módulos y sus contenidos:

### Despliegues en los dispositivos de realidad virtual 🥽
|Despliegue con problemas en la visualización |
|:-:|
|Problema|
|En este caso las imagenes dentro del dispositivo de realidad virtual no terminan de renderizar bien o se apaga constantemente.|
| <img src="https://github.com/user-attachments/assets/946af57a-7ef1-4b70-859e-f8529dfc1695" width="400"> | 
|Solución|
|En estos casos es problable que al hacer la construcción de la aplicación haya quedado activo el componente XR Device Simulator. Este componente solo debe estar activo al momento de hacer pruebas en Unity, pues como su nombre lo indica, es un simulador de dispositivo. Este simulador nos ayuda a emular las interacciones que tendría un dispositivo de realidad virtual desde Unity. Al hacer la construcción de la aplicación ya no es necesario un emulador pues ya se tiene el dispositivo receptor.|
| <img src="https://github.com/user-attachments/assets/b6fae599-bb0d-472e-8ebe-39504bef088e" width="570"> | 





&#xa0;

