# Defectos encontrados 


## 1. Defecto en mutante 1

**Descripción del caso de pruebas que reproduce el defecto:**
durante la navegación por la app al ingresar a la tercera pestaña "statistics" (estadísticas), inmediatamente se da click para navegar a esta pestaña se genera el error deteniendo la ejecución de la aplicación por un nullpointer execption

* ![evidencia1](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante1/evidencia1.JPG)
* [screen_kill_mutante1.png](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante1/screen_kill_mutante1.png)
* [evidencia2.JPG](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante1/evidencia2.JPG)



**APK en el que se encontró un defecto:**
el defecto se encontró en el apk del [Mutante 1](https://github.com/EduarDuarteS/regresionMovilMileage/tree/master/mutantes/com.evancharlton.mileage-mutant1)

**Script o código que reproduce el defecto:**
Se detecto el error corriendo los monkeys del adb con la semilla 1426091421426

`
https://github.com/EduarDuarteS/regresionMovilMileage/blob/master/firmar/ejecMonkeys.sh
`

_Script_ 
```
if ./adb shell monkey -s $SEED -p com.evancharlton.mileage -v 10000 > $pathLog ; then
        echo "| Mutante$i | Alive | https://github.com/EduarDuarteS/regresionMovilMileage/tree/master/mutantes/com.evancharlton.mileage-mutant$i |" >> C:/Desarrollos/Testing/regresionMovilMileage/monkeys/$SEED.txt
    else
        # Capturar imagen 
        pathScreen="C:/Desarrollos/Testing/regresionMovilMileage/monkeys/mutante$i/screen_kill_mutante$i.png"
        ./adb exec-out screencap -p > $pathScreen
        echo "| Mutante$i | Killed | https://github.com/EduarDuarteS/regresionMovilMileage/tree/master/mutantes/com.evancharlton.mileage-mutant$i |" >> C:/Desarrollos/Testing/regresionMovilMileage/monkeys/$SEED.txt
    fi
```


**Descripción del error:**
Se genera un null pointer exception que 
(ej, null pointer exception, timeout, texto inválido, etc.)

```
// java.lang.RuntimeException: Unable to start activity ComponentInfo{com.evancharlton.mileage/com.evancharlton.mileage.VehicleStatisticsActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.ListView.setAdapter(android.widget.ListAdapter)' on a null object reference
//      at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2817)
//      at android.app.ActivityThread.startActivityNow(ActivityThread.java:2615)
//      at android.app.LocalActivityManager.moveToState(LocalActivityManager.java:136)
//      at android.app.LocalActivityManager.startActivity(LocalActivityManager.java:348)
//      at android.widget.TabHost$IntentContentStrategy.getContentView(TabHost.java:769)
//      at android.widget.TabHost.setCurrentTab(TabHost.java:423)
//      at android.widget.TabHost$2.onTabSelectionChanged(TabHost.java:167)
//      at android.widget.TabWidget$TabClickListener.onClick(TabWidget.java:546)
//      at android.view.View.performClick(View.java:6256)
//      at android.view.View$PerformClick.run(View.java:24701)
//      at android.os.Handler.handleCallback(Handler.java:789)
//      at android.os.Handler.dispatchMessage(Handler.java:98)
//      at android.os.Looper.loop(Looper.java:164)
//      at android.app.ActivityThread.main(ActivityThread.java:6541)
//      at java.lang.reflect.Method.invoke(Native Method)
//      at com.android.internal.os.Zygote$MethodAndArgsCaller.run(Zygote.java:240)
//      at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:767)
// Caused by: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.ListView.setAdapter(android.widget.ListAdapter)' on a null object reference
//      at com.evancharlton.mileage.VehicleStatisticsActivity.setAdapter(VehicleStatisticsActivity.java:200)
//      at com.evancharlton.mileage.VehicleStatisticsActivity.recalculate(VehicleStatisticsActivity.java:175)
//      at com.evancharlton.mileage.VehicleStatisticsActivity.onCreate(VehicleStatisticsActivity.java:131) 
//      at android.app.Activity.performCreate(Activity.java:6975)
//      at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1213)
//      at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2770)
//      ... 16 more
//
** System appears to have crashed at event 2 of 10000 using seed 1426091421426
```

## 2. Defecto 

**Descripción del caso de pruebas que reproduce el defecto:**

**APK en el que se encontró un defecto:**
el defecto se encontró en el apk del [Mutante 2](https://github.com/EduarDuarteS/regresionMovilMileage/tree/master/mutantes/com.evancharlton.mileage-mutant2)

**Script o código que reproduce el defecto:**


**Descripción del error:**



