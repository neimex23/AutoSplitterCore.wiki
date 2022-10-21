# AutoSplitterCore Español
## Introducción
**AutoSplitterCore** es una Extensión para HitCounterManager que permite la posibilidad de pasar Split automáticamente cuando un suceso interno en el juego sucede.

## Características
 1. **AutoTimers**: HCM tiene un Timer interno y en el layout para Obs, podrá iniciar el contador automáticamente, cundo inicie la run, a su vez este se puede configurar para tomar valores de tiempo de juego (IGT)

 2. **AutoMods**: Para Sekiro y Elden Ring mediante Código en ejecución podrá disfrutar de mods sin la necesidad de instalar nada extra

	- Sekiro: No Tutoriales y No Intros

	- Elden Ring: No Intros
	
## Programa principal
![MainProgram](https://github.com/neimex23/HitCounterManager/blob/master/Images/Tutorial/Main.png)
 1.  **Seleccionador de Juego**: Aqui Seleccionas el juego para activar su AutoSplitter
 2.  **Modo Practica**: Si Se activa este modo **No** Pasara Split Automaticamente, aunque el juego este seleccionado, util para cuando se cargan partidas en run.
 3.  **Configuracion AutoSplitter:** Abre una nueva ventana con toda la configuracion disponible para el autosplit
 
 ## Nuevos Accesos Rápidos
![Settings1](https://github.com/neimex23/HitCounterManager/blob/master/Images/Tutorial/Settings1.png)

Para Configurarlos se debe chequear la palomita correspondiente para luego clicar dentro del rectángulo y asignar un acceso rápido para el evento en cuestión

 1. Activa o Desactiva el **Modo Practica** con un boton
 2. **Agrega un hit** en la columna "Boss" al anterior Split
 3. **Agrega un hit** en la columna "Way" al anterior Split
 4. **Quita un Hit** en la columna "Boss" al anterior Split
 5. **Quita un Hit** en la columna "Way" al anterior Split

## Principal Configuración
![MainSettings](https://github.com/neimex23/HitCounterManager/blob/master/Images/Tutorial/MainSettings.png)
1. Estos Botones Permiten abrir configuraciones especificas por juego y otros
2. Aquí podrás comprobar si tienes la última versión de AutoSplitterCore
	- **Current Version:** Muestra la versión actual de la extensión
	-  **Lastet avalible version**: Muestra la versión en Github.

	- **Check for New Version**: Puedes actualizar los valores de Current y Lastest versión y si existe una nueva versión muestra un mensaje para llevarte a la página de Github Releases para descargarla.

	- **Go to Download page**: Abre un navegador en Github Releases

	- **Check for updates on Startup**: Si existe una nueva versión de AutoSplitterCore este te mostrara un mensaje al abrir HitCounterManage, desactiva esta opción para que esto no ocurra más.

## Estructura Principal
Existen muchas formas de configurar los Splitters, iremos juego a juego mas adelante pero aqui sabras los principal.

![GeneralEstructure](https://github.com/neimex23/HitCounterManager/blob/master/Images/Tutorial/GeneralEstructure.png)
1. **Desactivar Todo**: Borra todos los ítems y configuración en el juego/pestaña actual
2. Muestra el **Estado del juego**, si está en ejecución
3. **Refresh**: Para Actualizar el Valor de Estado de juego
4. **When**: Aquí van a estar los principales eventos para que un Split pase automáticamente
	- Matar a un Boss
	- Activar una Posición
	- Activar un Ídolo / Fogata, etc.
	- Otros
5. **Añadir**; Una vez configurados los campos de arriba añadirás a la parte inferior el evento, si algún dato es erróneo se mostrará un mensaje.
6. **Lista**: Aquí aparecen todos los eventos que configuraste, puedes eliminar uno dando doble clic sobre el evento

## Sobre y Licencias
![Info](https://github.com/neimex23/HitCounterManager/blob/master/Images/Tutorial/About_Info.png)
![License](https://github.com/neimex23/HitCounterManager/blob/master/Images/Tutorial/About_License.png)

Aquí puedes ver Notas sobre los Splitters, se irán mencionando a largo de la wiki.

Para evitar problemas legales se muestran nombres y colaboraciones en el programa, aquí puedes consultar todas.

# Sekiro Splitter
### MuyPronto