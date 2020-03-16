# Diferencias encontradas con pruebas exploratorias y análisis estático
* **Método**: mediante el análisis estático del código en el archivo resources.arsc se encontraron las siguientes diferencias en los strings:

## Diferencia # 1
* **Evidencia**:

[[imagenes/defectos/diferencia_string1.jpg]]

[[imagenes/defectos/diferencia_string1_movil.jpg]]

Como se observa en las anteriores imágenes, al ingresar a la aplicación nos aparece el siguiente mensaje:

> You are not currently logged in. You can access the account list by selecting **MISO4208** from the menu.

El mensaje que se observa es diferente del mensaje en la aplicación original.

## Diferencia # 2
* **Evidencia**:

[[imagenes/defectos/diferencia_string2.jpg]]

[[imagenes/defectos/diferencia_string2_movil.jpg]]

Como se observa en las anteriores imágenes, al mantener presionado cualquiera de los links en la pantalla principal de la aplicación, se muestra en la ventana emergente la opción:

> View in MISO4208 Browser

El mensaje que se observa es diferente del mensaje en la aplicación original.

## Diferencia # 3
* **Evidencia**:

[[imagenes/defectos/diferencia_03.png]]

Al escoger la opción "Página principal" en la página principal, esta lleva a la vista de "Todos los subreddits" en vez de llevar a la página de "Página principal" como sí sucede en la aplicación original.

## Diferencia # 4
* **Evidencia**:

[[imagenes/defectos/diferencia_04.png]]

Al escoger la opción "Todos los subreddits" en la página principal, esta lleva a la vista de "Página principal" en vez de llevar a la página de "Todos los subreddits" como sí sucede en la aplicación original.

## Diferencia # 5
* **Evidencia**:

[[imagenes/defectos/diferencia_05.png]]

Al ingresar a la opción de "Temas" del botón de configuraciones (3 puntos en la esquina superior derecha) se muestra el menú para agregar cuentas en vez del menú para modificar los temas como sí sucede en la aplicación original.


## Diferencia # 6
* **Evidencia**:

[[imagenes/defectos/diferencia_06.png]]

Al ingresar a la opción de "Cuentas" del botón de configuraciones (3 puntos en la esquina superior derecha) no se muestra ninguna opción y tampoco se genera alguna excepción, en la aplicación original permite escoger o agregar una cuenta.

# Defectos encontrados con pruebas exploratorias y análisis estático
* **Método**: análisis estático de código que permitió determinar que en la vista de preferencias y novedades había una diferencia entre las dos versiones del apk (la forma como se analizó el código se explica en mejor detalle en el [plan de pruebas](https://github.com/naty1610/Parcial-1-Practico/wiki/Estrategia-t%C3%A9cnica-de-pruebas#1-comparar-los-dos-archivos-apk)).
## Defecto # 1
* **Evidencia**:
[[imagenes/defectos/defecto_03.png]]


* **Mensaje de error**

`java.lang.ArithmeticException: divide by zero
//      at org.quantumbadger.redreader.settings.SettingsFragment$3.onPreferenceClick(SettingsFragment.java:172)
//      at android.preference.Preference.performClick(Preference.java:1165)
//      at android.preference.PreferenceScreen.onItemClick(PreferenceScreen.java:260)
//      at android.widget.AdapterView.performItemClick(AdapterView.java:330)
//      at android.widget.AbsListView.performItemClick(AbsListView.java:1190)
etc...
`


* **Pasos para reproducirlo:** 
1. Ingresar al settings
1. Ingresar a preferencias
1. Ingresar a la opción Acerca de
1. Ingresar a Novedades

Sobre a vantana "Acerca de" puede observarse además del error, una diferencia visual con la aplicación original en el orden de los botones:

[[imagenes/herramientas/apk_analizer_03.png]]

# Defectos encontrados usando monkeys con la aplicación anclada
* **Método**: ejecución de monkeys previamente habiendo desinstalado la aplicación y vuelto a instalarla para asegurar que el estado siempre es el mismo. Además de tener la aplicación anclada. Se usa la secuencia de comandos:

`adb uninstall org.quantumbadger.redreader`

`adb install RedReader-modificada.apk`

`adb shell monkey -p org.quantumbadger.redreader --pct-syskeys 0 -v 10000`

La bandera `--pct-syskeys 0` es para garantizar que no se lancen eventos del sistema como subir o bajar volumen.
## Defecto # 2

* **Evidencia**:

[[imagenes/defectos/defecto_02.png]]

* **Mensaje de error:** 


`java.lang.RuntimeException: Unable to resume activity {org.quantumbadger.redreader/org.quantumbadger.redreader.activities.CommentListingActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'android.content.Intent android.support.v7.app.App
CompatActivity.getIntent()' on a null object reference
//      at android.app.ActivityThread.performResumeActivity(ActivityThread.java:4205)
//      at android.app.ActivityThread.handleResumeActivity(ActivityThread.java:4237)
//      at android.app.servertransaction.ResumeActivityItem.execute(ResumeActivityItem.java:52)
//      at android.app.servertransaction.TransactionExecutor.executeLifecycleState(TransactionExecutor.java:176)
//      at android.app.servertransaction.TransactionExecutor.execute(TransactionExecutor.java:97)
//      at android.app.ActivityThread$H.handleMessage(ActivityThread.java:2016)
//      at android.os.Handler.dispatchMessage(Handler.java:107)
//      at android.os.Looper.loop(Looper.java:214)
//      at android.app.ActivityThread.main(ActivityThread.java:7356)
//      at java.lang.reflect.Method.invoke(Native Method)
//      at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:492)
//      at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:930)
// Caused by: java.lang.NullPointerException: Attempt to invoke virtual method 'android.content.Intent android.support.v7.app.AppCompatActivity.getIntent()' on a null object reference
//      at org.quantumbadger.redreader.common.General.recreateActivityNoAnimation(General.java:633)
//      at org.quantumbadger.redreader.activities.RefreshableActivity.doRefreshNow(RefreshableActivity.java:89)
//      at org.quantumbadger.redreader.activities.RefreshableActivity.onResume(RefreshableActivity.java:79)
//      at android.app.Instrumentation.callActivityOnResume(Instrumentation.java:1446)
//      at android.app.Activity.performResume(Activity.java:7939)
//      at android.app.ActivityThread.performResumeActivity(ActivityThread.java:4195)
//      ... 11 more
`

* **Pasos para reproducirlo:**
Ejecutar monkeys con la semilla: 1584068387647
## Defecto # 3
* **Evidencia**:
[[imagenes/defectos/defecto_04.png]]

* **Mensaje de error:** 

`java.lang.RuntimeException: Failure delivering result ResultInfo{who=@android:requestPermissions:, request=1, result=0, data=null} to activity {org.quantumbadger.redreader/org.quantumbadger.redreader.activities.ImageViewActivity}: java.lang.RuntimeException: Une
xpected permission result
//      at android.app.ActivityThread.deliverResults(ActivityThread.java:4845)
//      at android.app.ActivityThread.handleSendResult(ActivityThread.java:4886)
//      at android.app.servertransaction.ActivityResultItem.execute(ActivityResultItem.java:51)
//      at android.app.servertransaction.TransactionExecutor.executeCallbacks(TransactionExecutor.java:135)
//      at android.app.servertransaction.TransactionExecutor.execute(TransactionExecutor.java:95)
//      at android.app.ActivityThread$H.handleMessage(ActivityThread.java:2016)
//      at android.os.Handler.dispatchMessage(Handler.java:107)
//      at android.os.Looper.loop(Looper.java:214)
//      at android.app.ActivityThread.main(ActivityThread.java:7356)
//      at java.lang.reflect.Method.invoke(Native Method)
//      at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:492)
//      at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:930)
// Caused by: java.lang.RuntimeException: Unexpected permission result
//      at org.quantumbadger.redreader.activities.BaseActivity.onRequestPermissionsResult(BaseActivity.java:277)
//      at android.app.Activity.dispatchRequestPermissionsResult(Activity.java:8264)
//      at android.app.Activity.dispatchActivityResult(Activity.java:8114)
//      at android.app.ActivityThread.deliverResults(ActivityThread.java:4838)
//      ... 11 more
`
* **Pasos para reproducirlo:**
Ejecutar monkeys con la semilla: 1584051903160
## Defecto # 4
* **Evidencia**:
[[imagenes/defectos/defecto_05.png]]

* **Mensaje de error:** 

`java.lang.RuntimeException: Unable to resume activity {org.quantumbadger.redreader/org.quantumbadger.redreader.activities.PostListingActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'android.content.Intent android.support.v7.a
pp.AppCompatActivity.getIntent()`

* **Pasos para reproducirlo con monkeys:**

Ejecutar monkeys con la semilla: 1584042728022

* **Pasos para reproducirlo manualmente:**
1. Ingresar al settings de la aplicación desde la ventana principal (botón de 3 puntos)
1. Ingresar a preferencias
1. Ingresar a apariencia
1. Ingresar a color de la barra de navegación
1. Seleccionar cualquier opción
1. Regresar a la ventana anterior

En este punto la aplicación falla y arroja la excepción reportada por el monkey

## Defecto # 5
* **Evidencia**:
[[imagenes/defectos/defecto_06.png]]

* **Mensaje de error:** 

`java.lang.RuntimeException: Unable to resume activity {org.quantumbadger.redreader/org.quantumbadger.redreader.activities.CommentListingActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'android.content.Intent android.support.v7.app.App
CompatActivity.getIntent()' on a null object reference
//      at android.app.ActivityThread.performResumeActivity(ActivityThread.java:4205)
//      at android.app.ActivityThread.handleResumeActivity(ActivityThread.java:4237)
//      at android.app.servertransaction.ResumeActivityItem.execute(ResumeActivityItem.java:52)
//      at android.app.servertransaction.TransactionExecutor.executeLifecycleState(TransactionExecutor.java:176)
//      at android.app.servertransaction.TransactionExecutor.execute(TransactionExecutor.java:97)
//      at android.app.ActivityThread$H.handleMessage(ActivityThread.java:2016)
//      at android.os.Handler.dispatchMessage(Handler.java:107)
//      at android.os.Looper.loop(Looper.java:214)
//      at android.app.ActivityThread.main(ActivityThread.java:7356)
//      at java.lang.reflect.Method.invoke(Native Method)
//      at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:492)
//      at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:930)
// Caused by: java.lang.NullPointerException: Attempt to invoke virtual method 'android.content.Intent android.support.v7.app.AppCompatActivity.getIntent()' on a null object reference
//      at org.quantumbadger.redreader.common.General.recreateActivityNoAnimation(General.java:633)
//      at org.quantumbadger.redreader.activities.RefreshableActivity.doRefreshNow(RefreshableActivity.java:89)
//      at org.quantumbadger.redreader.activities.RefreshableActivity.onResume(RefreshableActivity.java:79)
//      at android.app.Instrumentation.callActivityOnResume(Instrumentation.java:1446)
//      at android.app.Activity.performResume(Activity.java:7939)
//      at android.app.ActivityThread.performResumeActivity(ActivityThread.java:4195)
//      ... 11 more
`

* **Pasos para reproducirlo:**
Ejecutar monkeys con la semilla: 1584065709848

## Defecto # 6
* **Evidencia**:
[[imagenes/defectos/defecto_11.png]]

* **Mensaje de error:** 


`java.lang.RuntimeException: Unable to resume activity {org.quantumbadger.redreader/org.quantumbadger.redreader.activities.MainActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'android.content.Intent android.support.v7.app.AppCompatActivity.getIntent()' on a null object reference
        at android.app.ActivityThread.performResumeActivity(ActivityThread.java:4205)
        at android.app.ActivityThread.handleResumeActivity(ActivityThread.java:4237)
        at android.app.servertransaction.ResumeActivityItem.execute(ResumeActivityItem.java:52)
        at android.app.servertransaction.TransactionExecutor.executeLifecycleState(TransactionExecutor.java:176)
        at android.app.servertransaction.TransactionExecutor.execute(TransactionExecutor.java:97)
        at android.app.ActivityThread$H.handleMessage(ActivityThread.java:2016)
        at android.os.Handler.dispatchMessage(Handler.java:107)
        at android.os.Looper.loop(Looper.java:214)
        at android.app.ActivityThread.main(ActivityThread.java:7356)
        at java.lang.reflect.Method.invoke(Native Method)
        at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:492)
        at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:930)`


* **Pasos para reproducirlo:**
1. Ingresar al settings (boton de 3 puntos)
1. Ingresar a "preferencias"
1. Ingresar a "apariencia"
1. Ingresar a "Tema"
1. Seleccionar cualquier tema
1. Clic en el botón de atrás


## Defecto # 7
* **Evidencia**:
[[imagenes/defectos/defecto_08.jpg]]

* **Mensaje de error:** 

`// java.lang.RuntimeException: Unable to resume activity {org.quantumbadger.redreader/org.quantumbadger.redreader.activities.MoreCommentsListingActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'android.content.Intent android.support.v7.app.AppCompatActivity.getIntent()' on a null object reference
//      at android.app.ActivityThread.performResumeActivity(ActivityThread.java:3645)
//      at android.app.ActivityThread.handleResumeActivity(ActivityThread.java:3685)
//      at android.app.ActivityThread$H.handleMessage(ActivityThread.java:1643)
//      at android.os.Handler.dispatchMessage(Handler.java:105)
//      at android.os.Looper.loop(Looper.java:164)
//      at android.app.ActivityThread.main(ActivityThread.java:6541)
//      at java.lang.reflect.Method.invoke(Native Method)
//      at com.android.internal.os.Zygote$MethodAndArgsCaller.run(Zygote.java:240)
//      at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:767)
// Caused by: java.lang.NullPointerException: Attempt to invoke virtual method 'android.content.Intent android.support.v7.app.AppCompatActivity.getIntent()' on a null object reference
//      at org.quantumbadger.redreader.common.General.recreateActivityNoAnimation(General.java:633)
//      at org.quantumbadger.redreader.activities.RefreshableActivity.doRefreshNow(RefreshableActivity.java:89)
//      at org.quantumbadger.redreader.activities.RefreshableActivity.onResume(RefreshableActivity.java:79)
//      at android.app.Instrumentation.callActivityOnResume(Instrumentation.java:1354)
//      at android.app.Activity.performResume(Activity.java:7079)
//      at android.app.ActivityThread.performResumeActivity(ActivityThread.java:3620)
//      ... 8 more`

* **Pasos para reproducirlo:**
Ejecutar monkeys con la semilla: 1584340206551


## Defecto # 8
* **Evidencia**:
[[imagenes/defectos/defecto_09.png]]

* **Mensaje de error:** 

`java.lang.RuntimeException: Tor not correctly enabled after preference change
//      at org.quantumbadger.redreader.settings.SettingsFragment$5$1.run(SettingsFragment.java:200)
//      at android.os.Handler.handleCallback(Handler.java:883)
//      at android.os.Handler.dispatchMessage(Handler.java:100)
//      at android.os.Looper.loop(Looper.java:214)
//      at android.app.ActivityThread.main(ActivityThread.java:7356)
//      at java.lang.reflect.Method.invoke(Native Method)
//      at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:492)
//      at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:930)
//
    // Injection Failed`

* **Pasos para reproducirlo:**
Ejecutar monkeys con la semilla: 1584379907760

## Defecto # 9
* **Evidencia**:
[[imagenes/defectos/defecto_10.png]]

* **Mensaje de error:** 

`java.lang.NullPointerException: Attempt to invoke virtual method 'java.lang.String org.quantumbadger.redreader.reddit.things.
RedditSubreddit.getCanonicalName()' on a null object reference
//      at org.quantumbadger.redreader.activities.PostListingActivity.onPin(PostListingActivity.java:330)
//      at org.quantumbadger.redreader.activities.OptionsMenuUtility$16.onMenuItemClick(OptionsMenuUtility.java:416)
//      at android.support.v7.view.menu.MenuItemImpl.invoke(MenuItemImpl.java:154)
//      at android.support.v7.view.menu.MenuBuilder.performItemAction(MenuBuilder.java:991)
//      at android.support.v7.view.menu.MenuPopup.onItemClick(MenuPopup.java:128)
//      at android.widget.AdapterView.performItemClick(AdapterView.java:330)
//      at android.widget.AbsListView.performItemClick(AbsListView.java:1190)
//      at android.widget.AbsListView$PerformClick.run(AbsListView.java:3198)
//      at android.widget.AbsListView$3.run(AbsListView.java:4116)
//      at android.os.Handler.handleCallback(Handler.java:883)
//      at android.os.Handler.dispatchMessage(Handler.java:100)
//      at android.os.Looper.loop(Looper.java:214)
//      at android.app.ActivityThread.main(ActivityThread.java:7356)
//      at java.lang.reflect.Method.invoke(Native Method)
//      at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:492)
//      at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:930)
`

* **Pasos para reproducirlo:**
Ejecutar monkeys con la semilla: 1584484524209

# Defectos encontrados con la aplicación desanclada
En este modo el monkey puede hacer acciones como quitar/poner el wifi)
* **Método**: ejecución de monkeys previamente habiendo desinstalado la aplicación y vuelto a instalarla para asegurar que el estado siempre es el mismo. Para estas pruebas no se ancla la aplicación , por lo que el monkey puede bajar la barra de status y cambiar cosas como el wifi, activar modo avion, quitar los datos, etc. Se usa la secuencia de comandos:

`adb uninstall org.quantumbadger.redreader`

`adb install RedReader-modificada.apk`

`adb shell monkey -p org.quantumbadger.redreader --pct-syskeys 0 -v 10000`

La bandera `--pct-syskeys 0` es para garantizar que no se lancen eventos del sistema como subir o bajar volumen.

## Hallazgos
Durante estas pruebas se encuentran los mismos defectos reportadas en el apartado anterior, no se logró identificar nuevos errores