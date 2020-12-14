# Estrategia de pruebas


## Contexto 
### Objetivo
Realizar Pruebas exploratorias sobre la aplicación movil [Mileage](https://play.google.com/store/apps/details?id=com.evancharlton.mileage&hl=en&gl=US) para conocer cuales son sus principales funcionalidades.
Evaluar la [Calidad de la Suite de pruebas](https://github.com/EduarDuarteS/regresionMovilMileage/wiki/Calidad-Suite-de-pruebas) usando un proceso de Mutation Testing.
Evaluar la tolerancia a fallos de la aplicación realizando un proceso de Random Testing (Monkeys) sobre los mutantes generados, de esta manera se logrará medir la capacidad funcional de la aplicación con defectos inyectados.


Automatizar escenarios básicos que no estén contemplados en la suite de pruebas y que pueden ser incluidos
Construir una aplicación que automatice la prueba sobre los mutantes

## Niveles y tipos de prueba
Sistema

Se realizará un proceso de Random Testing sobre el APK instalado en un dispositivo Android emulado probando la aplicación como un sistema completo.
Aceptación

Durante el proceso de exploración se realizara una prueba de aceptación en un dispositivo Android real de forma manual.
Infraestructura de pruebas
Hardware:

Computador De escritorio con sistema operativo Windows, 32GB RAM, 512GB estado solido, core i9.
Celular Galaxy Note 9 con sistema operativo Android.
Emulador Nexus 5, API 26, Android 8.0, 12GB
![emulador](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/assets/img/devices.JPG)

Software:

Android Studio
adb
* Mileage original APK provista como la versión estable de la aplicación.
* Mileage APK's [4500 mutantes](https://drive.google.com/open?id=1yeo2DD7QA_8xWiz7MwYopmu6hFJHLFOW) provistos.
* Aplicación original descargada y compilada desde el repositorio base.

Recursos Humanos:

2 desarrolladores trabajando 5 horas diarias durante 2 días continuos.

Calendario e integración con desarrollo
No va a existir integración con desarrollo aunque de ser posible issues pueden ser reportados en el repositorio de código fuente de la aplicación.

El proceso de pruebas comienza el día 12/12/2020 a las 8:00 y acaba el día 13/12/2020 a las 23:55.

El proceso a seguir para encontrar los defectos detectados en los mutantes es:

* Ejecutar [Script](https://github.com/EduarDuarteS/regresionMovilMileage/blob/master/firmar/ejecMonkeys.sh) con pruebas de random testing
* Ejecutar pruebas vrt
* Ejecutar pruebas unitarias
