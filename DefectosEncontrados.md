# Defectos encontrados 


## 1. Defecto en mutante 1

**Descripción del caso de pruebas que reproduce el defecto:**
durante la navegación por la app al ingresar a la tercera pestaña "statistics" (estadísticas), inmediatamente se da click para navegar a esta pestaña se genera el error deteniendo la ejecución de la aplicación por un nullpointer execption

![evidencia1](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante1/evidencia1.JPG)
* [screen_kill_mutante1.png](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante1/screen_kill_mutante1.png)
* [evidencia2.JPG](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante1/evidencia2.JPG)


**APK en el que se encontró un defecto:**
el defecto se encontró en el apk del [Mutante 1](https://github.com/EduarDuarteS/regresionMovilMileage/tree/master/mutantes/com.evancharlton.mileage-mutant1)

**Script o código que reproduce el defecto:**
Se detecto el error corriendo los monkeys del adb con la semilla 1426091421426

[Script de ejecución de los Monkeys ejecMonkeys.sh](https://github.com/EduarDuarteS/regresionMovilMileage/blob/master/firmar/ejecMonkeys.sh)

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
Se genera un null pointer exception al invocar la tercera pestaña (estadisticas) java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.ListView.setAdapter


## 2. Defecto en mutante 2 

**Descripción del caso de pruebas que reproduce el defecto:**
Se corren los monkeys cumpliendo con las siguientes condiciones
1. Eliminar el apk MovilMileage (en caso de tener una versión anterior)
2. Instalar la nueva versión del apk MovilMileage previamente firmada con el mutante a probar
3. se corren los monkeys con 10000 ejecuciones
4. al detectar la falla se toma imagen del momento inmediatamente posterior al error.

* [screen_kill_mutante2.png](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante2/screen_kill_mutante2.png)
* [screen_mutante2.png](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante2/screen_mutante2.png)


**APK en el que se encontró un defecto:**
el defecto se encontró en el apk del [Mutante 2](https://github.com/EduarDuarteS/regresionMovilMileage/tree/master/mutantes/com.evancharlton.mileage-mutant2)

**Script o código que reproduce el defecto:**
Se detecto el error corriendo los monkeys del adb con la semilla 1426091421426

[Script de ejecución de los Monkeys ejecMonkeys.sh](https://github.com/EduarDuarteS/regresionMovilMileage/blob/master/firmar/ejecMonkeys.sh)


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
Se genera un null pointer exception para detalle ver [log_Seed_1426091421426.txt](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante2/log_Seed_1426091421426.txt)

## 3. Defecto en mutante 5 

**Descripción del caso de pruebas que reproduce el defecto:**
Se corren los monkeys cumpliendo con las siguientes condiciones
1. Eliminar el apk MovilMileage (en caso de tener una versión anterior)
2. Instalar la nueva versión del apk MovilMileage previamente firmada con el mutante a probar
3. se corren los monkeys con 10000 ejecuciones
4. al detectar la falla se toma imagen del momento inmediatamente posterior al error.

* [screen_mutante5.png](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante5/screen_mutante5.png)
* [screen_kill_mutante5.png](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante2/screen_kill_mutante5.png)



**APK en el que se encontró un defecto:**
el defecto se encontró en el apk del [Mutante 5](https://github.com/EduarDuarteS/regresionMovilMileage/tree/master/mutantes/com.evancharlton.mileage-mutant5)

**Script o código que reproduce el defecto:**
Se detecto el error corriendo los monkeys del adb con la semilla 1426091421426

[Script de ejecución de los Monkeys ejecMonkeys.sh](https://github.com/EduarDuarteS/regresionMovilMileage/blob/master/firmar/ejecMonkeys.sh)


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
Se genera un null pointer exception al invocar la tercera pestaña (estadisticas) java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.ListView.setAdapter

```
// CRASH: com.evancharlton.mileage (pid 11133)
// Short Msg: java.lang.NullPointerException
// Long Msg: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.LinearLayout.setVisibility(int)' on a null object reference
// Build Label: google/sdk_gphone_x86/generic_x86:8.0.0/OSR1.170901.043/4456315:user/release-keys
// Build Changelist: 4456315
// Build Time: 1510873337000
// java.lang.RuntimeException: Unable to start activity ComponentInfo{com.evancharlton.mileage/com.evancharlton.mileage.VehicleStatisticsActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.LinearLayout.setVisibility(int)' on a null object reference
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
// Caused by: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.LinearLayout.setVisibility(int)' on a null object reference
//      at com.evancharlton.mileage.VehicleStatisticsActivity.startCalculations(VehicleStatisticsActivity.java:251)
//      at com.evancharlton.mileage.tasks.VehicleStatisticsTask.onPreExecute(VehicleStatisticsTask.java:39)//      at android.os.AsyncTask.executeOnExecutor(AsyncTask.java:648)
//      at android.os.AsyncTask.execute(AsyncTask.java:595)
//      at com.evancharlton.mileage.VehicleStatisticsActivity.calculate(VehicleStatisticsActivity.java:208)//      at com.evancharlton.mileage.VehicleStatisticsActivity.recalculate(VehicleStatisticsActivity.java:170)
//      at com.evancharlton.mileage.VehicleStatisticsActivity.onCreate(VehicleStatisticsActivity.java:131) 
//      at android.app.Activity.performCreate(Activity.java:6975)
//      at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1213)
//      at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2770)
//      ... 16 more
//
** System appears to have crashed at event 150 of 10000 using seed 1426091421426
```

## 4. Defecto en mutante 6 

**Descripción del caso de pruebas que reproduce el defecto:**
Se corren los monkeys cumpliendo con las siguientes condiciones
1. Eliminar el apk MovilMileage (en caso de tener una versión anterior)
2. Instalar la nueva versión del apk MovilMileage previamente firmada con el mutante a probar
3. se corren los monkeys con 10000 ejecuciones
4. al detectar la falla se toma imagen del momento inmediatamente posterior al error.

* [screen_kill_mutante6.png](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante6/screen_kill_mutante6.png)
* [screen_mutante2.png](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante6/screen_mutante6.png)


**APK en el que se encontró un defecto:**
el defecto se encontró en el apk del [Mutante 6](https://github.com/EduarDuarteS/regresionMovilMileage/tree/master/mutantes/com.evancharlton.mileage-mutant6)

**Script o código que reproduce el defecto:**
Se detecto el error corriendo los monkeys del adb con la semilla 1426091421426

[Script de ejecución de los Monkeys ejecMonkeys.sh](https://github.com/EduarDuarteS/regresionMovilMileage/blob/master/firmar/ejecMonkeys.sh)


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
Se genera un NullPointerException en el evento 4 de la ejecución del monkey android.widget.Button.setText

```
// CRASH: com.evancharlton.mileage (pid 11218)
// Short Msg: java.lang.NullPointerException
// Long Msg: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.Button.setText(java.lang.CharSequence)' on a null object reference
// Build Label: google/sdk_gphone_x86/generic_x86:8.0.0/OSR1.170901.043/4456315:user/release-keys
// Build Changelist: 4456315
// Build Time: 1510873337000
// java.lang.RuntimeException: Unable to resume activity {com.evancharlton.mileage/com.evancharlton.mileage.Mileage}: java.lang.RuntimeException: Unable to resume activity {com.evancharlton.mileage/com.evancharlton.mileage.FillupActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.Button.setText(java.lang.CharSequence)' on a null object reference
//      at android.app.ActivityThread.performResumeActivity(ActivityThread.java:3645)
//      at android.app.ActivityThread.handleResumeActivity(ActivityThread.java:3685)
//      at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:2898)
//      at android.app.ActivityThread.-wrap11(Unknown Source:0)
//      at android.app.ActivityThread$H.handleMessage(ActivityThread.java:1593)
//      at android.os.Handler.dispatchMessage(Handler.java:105)
//      at android.os.Looper.loop(Looper.java:164)
//      at android.app.ActivityThread.main(ActivityThread.java:6541)
//      at java.lang.reflect.Method.invoke(Native Method)
//      at com.android.internal.os.Zygote$MethodAndArgsCaller.run(Zygote.java:240)
//      at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:767)
// Caused by: java.lang.RuntimeException: Unable to resume activity {com.evancharlton.mileage/com.evancharlton.mileage.FillupActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.Button.setText(java.lang.CharSequence)' on a null object reference
//      at android.app.ActivityThread.performResumeActivity(ActivityThread.java:3645)
//      at android.app.LocalActivityManager.moveToState(LocalActivityManager.java:179)
//      at android.app.LocalActivityManager.dispatchResume(LocalActivityManager.java:524)
//      at android.app.ActivityGroup.onResume(ActivityGroup.java:61)
//      at android.app.Instrumentation.callActivityOnResume(Instrumentation.java:1354)
//      at android.app.Activity.performResume(Activity.java:7079)
//      at android.app.ActivityThread.performResumeActivity(ActivityThread.java:3620)
//      ... 10 more
// Caused by: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.Button.setText(java.lang.CharSequence)' on a null object reference
//      at com.evancharlton.mileage.BaseFormActivity.onResume(BaseFormActivity.java:48)
//      at com.evancharlton.mileage.FillupActivity.onResume(FillupActivity.java:90)
//      at android.app.Instrumentation.callActivityOnResume(Instrumentation.java:1354)
//      at android.app.Activity.performResume(Activity.java:7079)
//      at android.app.ActivityThread.performResumeActivity(ActivityThread.java:3620)
//      ... 16 more
//
** System appears to have crashed at event 4 of 10000 using seed 1426091421426
```

## 5. Defecto en mutante 11

**Descripción del caso de pruebas que reproduce el defecto:**
Se corren los monkeys cumpliendo con las siguientes condiciones
1. Eliminar el apk MovilMileage (en caso de tener una versión anterior)
2. Instalar la nueva versión del apk MovilMileage previamente firmada con el mutante a probar
3. se corren los monkeys con 10000 ejecuciones
4. al detectar la falla se toma imagen del momento inmediatamente posterior al error.

* [screen_kill_mutante11.png](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante11/screen_kill_mutante11.png)
* [screen_mutante11.png](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante11/screen_mutante11.png)



**APK en el que se encontró un defecto:**
el defecto se encontró en el apk del [Mutante 11](https://github.com/EduarDuarteS/regresionMovilMileage/tree/master/mutantes/com.evancharlton.mileage-mutant11)

**Script o código que reproduce el defecto:**
Se detecto el error corriendo los monkeys del adb con la semilla 1426091421426

[Script de ejecución de los Monkeys ejecMonkeys.sh](https://github.com/EduarDuarteS/regresionMovilMileage/blob/master/firmar/ejecMonkeys.sh)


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
Se genera un NullPointerException en el evento 4551 utilizando la semilla 1426091421426

```
// CRASH: com.evancharlton.mileage (pid 12128)
// Short Msg: java.lang.NullPointerException
// Long Msg: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.ZoomControls.setOnZoomInClickListener(android.view.View$OnClickListener)' on a null object reference
// Build Label: google/sdk_gphone_x86/generic_x86:8.0.0/OSR1.170901.043/4456315:user/release-keys
// Build Changelist: 4456315
// Build Time: 1510873337000
// java.lang.RuntimeException: Unable to start activity ComponentInfo{com.evancharlton.mileage/com.evancharlton.mileage.charts.AverageCostChart}: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.ZoomControls.setOnZoomInClickListener(android.view.View$OnClickListener)' on a null object reference
//      at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2817)
//      at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:2892)
//      at android.app.ActivityThread.-wrap11(Unknown Source:0)
//      at android.app.ActivityThread$H.handleMessage(ActivityThread.java:1593)
//      at android.os.Handler.dispatchMessage(Handler.java:105)
//      at android.os.Looper.loop(Looper.java:164)
//      at android.app.ActivityThread.main(ActivityThread.java:6541)
//      at java.lang.reflect.Method.invoke(Native Method)
//      at com.android.internal.os.Zygote$MethodAndArgsCaller.run(Zygote.java:240)
//      at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:767)
// Caused by: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.ZoomControls.setOnZoomInClickListener(android.view.View$OnClickListener)' on a null object reference
//      at com.evancharlton.mileage.ChartActivity.onCreate(ChartActivity.java:40)
//      at android.app.Activity.performCreate(Activity.java:6975)
//      at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1213)
//      at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2770)
//      ... 9 more
//
** System appears to have crashed at event 4551 of 10000 using seed 1426091421426
```


## 6. Defecto en mutante 14 

**Descripción del caso de pruebas que reproduce el defecto:**
Se corren los monkeys cumpliendo con las siguientes condiciones
1. Eliminar el apk MovilMileage (en caso de tener una versión anterior)
2. Instalar la nueva versión del apk MovilMileage previamente firmada con el mutante a probar
3. se corren los monkeys con 10000 ejecuciones
4. al detectar la falla se toma imagen del momento inmediatamente posterior al error.

* [screen_kill_mutante14.png](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante14/screen_kill_mutante14.png)
* [screen_mutante14.png](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/mutante14/screen_mutante14.png)



**APK en el que se encontró un defecto:**
el defecto se encontró en el apk del [Mutante 14](https://github.com/EduarDuarteS/regresionMovilMileage/tree/master/mutantes/com.evancharlton.mileage-mutant14)

**Script o código que reproduce el defecto:**
Se detecto el error corriendo los monkeys del adb con la semilla 1426091421426

[Script de ejecución de los Monkeys ejecMonkeys.sh](https://github.com/EduarDuarteS/regresionMovilMileage/blob/master/firmar/ejecMonkeys.sh)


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
Se genera un NullPointerException al utilizar el checkBox esto sucedió en el evento 3972 del mokey usando la semilla 1426091421426

```
// CRASH: com.evancharlton.mileage (pid 12868)
// Short Msg: java.lang.NullPointerException
// Long Msg: java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.CheckBox.setChecked(boolean)' on a null object reference
// Build Label: google/sdk_gphone_x86/generic_x86:8.0.0/OSR1.170901.043/4456315:user/release-keys
// Build Changelist: 4456315
// Build Time: 1510873337000
// java.lang.NullPointerException: Attempt to invoke virtual method 'void android.widget.CheckBox.setChecked(boolean)' on a null object reference
//      at com.evancharlton.mileage.ImportActivity$2.onItemSelected(ImportActivity.java:102)
//      at android.widget.AdapterView.fireOnSelected(AdapterView.java:944)
//      at android.widget.AdapterView.dispatchOnItemSelected(AdapterView.java:933)
//      at android.widget.AdapterView.-wrap1(Unknown Source:0)
//      at android.widget.AdapterView$SelectionNotifier.run(AdapterView.java:898)
//      at android.os.Handler.handleCallback(Handler.java:789)
//      at android.os.Handler.dispatchMessage(Handler.java:98)
//      at android.os.Looper.loop(Looper.java:164)
//      at android.app.ActivityThread.main(ActivityThread.java:6541)
//      at java.lang.reflect.Method.invoke(Native Method)
//      at com.android.internal.os.Zygote$MethodAndArgsCaller.run(Zygote.java:240)
//      at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:767)
//
** System appears to have crashed at event 3972 of 10000 using seed 1426091421426
```


## 7. Demás mutantes matados

se lograron ejecutar pruebas sobre 1295 de los mutantes, en los cuales se lograron matar gran cantidad de los mutantes. aunque el script fue realizado para correr 6 veces con cada uno de los mutantes con seis semillas diferentes, la meta no se logró abarcar con el tiempo consumido por la maquina para ello, la ejecución de lo 1295 tomo 12 horas, nos dimos cuenta que mutantes que sobrevivían a una semilla no siempre sobrevivían a otra.

# Revisar los logs de los demás mutantes 

1. Se encuentra el detalle de los [Mutantes Matados en la Wiki](https://github.com/EduarDuarteS/regresionMovilMileage/wiki/Muntantes-Matados) y tambien podemos encontrar el [reporte autogenerado por el Script](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/monkeys/1426091421426.txt)

2. Se puede navegar a github al proyecto regresionMovilMileage y buscar la carpeta [Monkeys ](https://github.com/EduarDuarteS/regresionMovilMileage/tree/master/monkeys) donde se encuentran los resultados de cada uno de los monkeys ejecutados, allí se encuentran las imagenes capturadas, log de la ejecución y demás información útil sobre la ejecución del monkey

3. El log general sobre la ejecución global de los monkeys se puede revisar mirando [log General](https://raw.githubusercontent.com/EduarDuarteS/regresionMovilMileage/master/ejecucionAll.txt)

4. Estos monkeys se ejecutaron automáticamente con un script y se puede conocer más el detalle de este [aquí ejecMonkeys.sh](https://github.com/EduarDuarteS/regresionMovilMileage/blob/master/firmar/ejecMonkeys.sh)
