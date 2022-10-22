
# AutoSplitterCore Español
## Introducción
**AutoSplitterCore** es una Extensión para HitCounterManager que permite la posibilidad de pasar Split automáticamente cuando un suceso interno en el juego sucede.

## Características
 1. **AutoTimers**: HCM tiene un Timer interno y en el layout para Obs, podrá iniciar el contador automáticamente cundo inicie la run, a su vez este se puede configurar para tomar valores de tiempo de juego (IGT)

 2. **AutoMods**: Para Sekiro y Elden Ring mediante Código en ejecución podrá disfrutar de mods sin la necesidad de instalar nada extra

	- Sekiro: No Tutoriales y No Intros

	- Elden Ring: No Intros
	
## Problemas o Bugs
- Si Tienes Problemas con la configuración o algo no funciona bien no dudes en contactarme:
	- Abriendo un [Issue Case](https://github.com/neimex23/HitCounterManager/issues) {Usar Ingles}
	- Contactándome por Discord: **Neimex23#6674**
	- Contactándome por [Twitch](https://twitch.tv/neimex23)

## Programa principal
![MainProgram](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/Main.png)
 1.  **Seleccionador de Juego**: Aqui Seleccionas el juego para activar su AutoSplitter
 2.  **Modo Practica**: Si Se activa este modo **No** Pasara Split automáticamente, aunque el juego este seleccionado, util para cuando se cargan partidas en run.
 3.  **Configuración AutoSplitter:** Abre una nueva ventana con toda la configuración disponible para el autosplit
 
 ### Notas Sobre el Programa
- **Se Recomienda Configurar todo** antes de activar un juego con el fin de evitar Splits automáticos por accidente.
Sea precavido cuando ingrese una posición con esto en cuenta.
- Para que al AutoTimer funcione correctamente, aunque no se haya configurado nada del Splitter debe seleccionar el juego en "**GameToSplit**"
- Independientemente de lo que este escrito en los Splits el programa pasara Split automáticamente **+1 de la posición actual**
- **Cuando un Evento en un juego ocurre** y este pasa Split internamente una variable se establece en verdadero **impidiendo** que el evento no ocurra devuelta, para reiniciar esta variable se debe reiniciar run, con el acceso rápido o el botón del HitCounterManager
 
 ## Nuevos Accesos Rápidos
![Settings1](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/Settings1.png)

Para Configurarlos se debe chequear la palomita correspondiente para luego clicar dentro del rectángulo y asignar un acceso rápido para el evento en cuestión

 1. Activa o Desactiva el **Modo Practica** con un botón
 2. **Agrega un hit** en la columna "Boss" al anterior Split
 3. **Agrega un hit** en la columna "Way" al anterior Split
 4. **Quita un Hit** en la columna "Boss" al anterior Split
 5. **Quita un Hit** en la columna "Way" al anterior Split

## Principal Configuración
![MainSettings](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/MainSettings.png)
1. Estos Botones Permiten abrir configuraciones especificas por juego y otros
2. Aquí podrás comprobar si tienes la última versión de AutoSplitterCore
	- **Current Version:** Muestra la versión actual de la extensión
	-  **Lastet avalible version**: Muestra la última versión en Github.

	- **Check for New Version**: Puedes actualizar los valores de Current y Lastest versión y si existe una nueva versión muestra un mensaje para llevarte a la página de Github Releases para descargarla.

	- **Go to Download page**: Abre un navegador en Github Releases

	- **Check for updates on Startup**: Si existe una nueva versión de AutoSplitterCore este te mostrara un mensaje al abrir HitCounterManager, desactiva esta opción para que esto no ocurra más.

## Estructura Principal
Existen muchas formas de configurar los Splitters, iremos juego a juego más adelante pero aquí sabrás los principal.

![GeneralEstructure](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/GeneralEstructure.png)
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

## Cronometro
Con esta extensión tienes la posibilidad de auto iniciar el cronometro de HitCounterManager y establecer que sus valores sean iguales al del juego o usar tiempo real.

![Timer](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/Timer.png)

  1.  **Seleccionador de Juego**: Aquí Seleccionas el juego para configurar opciones del cronometro
  2. **Desactivar Todo**: Borra toda la configuración del cronometro en todos los juegos
  3. **Timer Box**: Se muestran las opciones del juego seleccionado
  4. **Enable AutoTimer**: Activas la opción para el juego seleccionado de auto iniciar el cronometro cuando una run es empezada.
  5. **Metodos del Cronometro**:
	  - **Real Time**: Usa el cronometro nativo de HitCounterManager
	  - **InGameTime**: Usa los valores de tiempo del juego, parando en cargas y usando los tiempos del archivo de guardado

### Banderas del Cronometro:
	- **AutoTimer con Real Time**: 
		- Luego de Iniciar una partida nueva o cargarla
	- **InGameTime**: 
		 - Nueva Partida: Luego de la cinemática de Inicio y su carga.
		 - Partida Cargada: Luego de la carga.

Si desea saber cómo Funciona exactamente visite:
[IGT SoulsGame Explained](https://github.com/FrankvdStam/SoulSplitter/wiki/IGT-in-soulsgames-explained)

### Notas del Cronometro:
- **En Celeste y Cuphead** el cronometro por AutoTimer con Real Time inicia cuando comienza un nivel y no se detiene, mientras que en otros juegos se detendrá automáticamente si se va al menú principal o se cierra el juego.
- **En Cuphead** el cronometro por IGT empieza en el menú principal y toma valores del save una vez cargado.
- Si se selecciona cualquier **opción de IGT** el control sobre el inicio del cronometro de forma manual quedara deshabilitado.
- **El IGT de Ds2 y Hollow Knight** se calculan manualmente iniciando y parando el cronometro cuando hay cinemáticas o una pantalla de carga.

## ASL Scripts
**ASL (Auto Split Language) es un lenguaje de programación creado para LiveSplit** que permite desarrollar un AutoSplitter de forma sencilla para la aplicación, se adaptó "*LiveSplit.ScriptableAutoSplit.dll*" para que funcione en AutoSplitterCore y obtener los beneficios del Script en la extensión.

![ASLImage](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/ASL.png)

 1. **Ruta de Script**: Aquí con "Browser" puedes seleccionar el Script ASL
 2. **Split**: Con esta opción activas o desactivas el Split automático para ASL
 3. **Opciones**: Aquí varía dependiendo el Script Seleccionado, chequea las opciones que quieras
 4. **Opciones rápidas**: 
	 - **Check All**: Tilda todas las opciones
	 - **Uncheck All**: Destilada todas las opciones
	 - **Reset to Default**: Reinicia todo al principio
  5.  **Update Script**: **Utilizar solo Si** las opciones no aparecen luego de 5-10 segundos
  6. **Get ASL Scripts**: Abre un navegador que muestra instrucciones de cómo obtener un Script de ASL en LiveSplit


### Obtener Scripts ASL 
![ASLObtain](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/ASLObtain.png)
- **Descarga e Instale [LiveSplit](livesplit.org/downloads/)**
- Abra el programa y clic derecho sobre él, **layout -> Edit Split**.
en "Game" pon el juego que buscas
- Selecciona la opción "Active" y luego en "Settings", **si el juego tiene AutoSplitter** se le mostrara una ventana muy similar a la de AutoSplitterCore con una lista de banderas para seleccionar
- **No cierre el programa y diríjase a la ruta del programa**, 
*Default*: C:\Program Files (x86)\LiveSplit\Components
Localice y use el archivo  "Game.ASL"



## About y Licencias
![Info](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/About_Info.png)
![License](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/About_License.png)

- **Info**: Aquí puedes ver **Notas sobre los Splitters**, se irán mencionando a largo de la wiki.
- **Licencias**: Para ***evitar problemas legales*** se muestran nombres, colaboraciones y tipos de licencia en el programa, aquí puedes consultar todas.

# Sekiro Splitter
## Compatibilidad
El Spliter es compatible con:
-  **Sekiro Shadow Die Twice 1.04  en adelante**
 
## Muere un Boss
Con esta configuración se pasará automáticamente de Split cuando un Boss muera

![SekiroBosses](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/SekiroBosses.png)
 - **How**:  
	- **Loading Game After**: El evento sucederá luego de una pantalla de carga
	- **Inmediatly**: El Evento sucede inmediatamente después de recibir la memoria
 - **Bosses**:
	- Genichiro Ashina - Tutorial *{después de la cinemática}*
	- Gyoubu Masataka Oniwa
	- Lady Butterfly
	- Genichiro Ashina
	- Folding Screen Monkeys
	- Guardian Ape
	- Headless Ape
	- Corrupted Monk (ghost)
	- Emma, the Gentle Blade
	- Isshin Ashina
	- Great Shinobi Owl
	- True Corrupted Monk
	- Divine Dragon
	- Owl (Father
	- Demon of Hatred
	- Isshin, the Sword Saint

## Activar un Ídolo
Con esta configuración se pasará automáticamente de Split cuando un ídolo sea activado

![SekiroIdol](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/SekiroIdolos.png)
1. **Ubicaciones**: Selecciona la ubicación donde se encuentra el ídolo
	- Ashina Outskirts
	- Hirata Estate
	- Ashina Castle
	- Abandoned Dungeon
	- Senpou Temple
	- Sunken Valley
	- Ashina Depths
	- Fountainhead Palace

2. **Índex**: Se muestra el nombre del ídolo y un check el cual identifica si está activo
 (Clic para Seleccionar)
4. **Control**: Una vez seleccionado puedes comprobar el nombre del ídolo en "Select"
	- **Loading Game After**: El evento sucederá luego de una pantalla de carga
	- **Inmediatly**: El Evento sucede inmediatamente después de activar el ídolo
	- **Add/Remove**: Añade o remueve el evento en índex

## Pasar sobre Posición
Con esta configuración se pasará automáticamente de Split cuando el jugador pase por cierta ubicación

![SekiroPosition](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/SekiroPosition.jpg)
- **How**:
	-  **Loading Game After**: El evento sucederá luego de una pantalla de carga
	- **Inmediatly**: El Evento sucede inmediatamente al pasar la zona
- **Get Position**: Con el jugador en el sitio rellena automáticamente los valores **X, Y, Z**
- **Margin**: Es el margen de la posición en todas las direcciones +/- Valor

## Mortal Journey Run
Caso Especial para travesía Mortal, se basa en identificadores de posición y es recomendable 
**establecer solo esta opción** si es la run a realizar.

![SekiroMJ](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/SekiroMortalJourney.jpg)
## Eventos Personalizados

Usar esta opción si el evento que buscan no está en las opciones anteriores
**Ejemplo matar un MiniBoss u obtener un ítem. **

![CustomFlag](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/SekiroCF.png)

 - **Get List Flags**: Abre un navegador con un Excel que contiene referencias a todos los eventos en Sekiro. Si es por número debe ingresarse en ID, en caso contrario utilizar las opciones que aparecen.
  - **How**:
	 - **Loading Game After**: El evento sucederá luego de una pantalla de carga
	 - **Inmediatly**: El Evento sucede inmediatamente.

# Dark Souls Splitter
## Compatibilidad
El Spliter es compatible con las últimas versiones de:
-  **Dark Souls Prepare to Die**
- **Dark Souls Remastered**

## Muere un Boss
Con esta configuración se pasará automáticamente de Split cuando un Boss muera

[Estructura General](https://github.com/neimex23/HitCounterManager/wiki/Espa%C3%B1ol#estructura-principal)

 - **How**:  
	- **Loading Game After**: El evento sucederá luego de una pantalla de carga
	- **Inmediatly**: El Evento sucede inmediatamente después de recibir las almas
 - **Bosses**:
	- Asylum Demon
	- Bell Gargoyle
	- Capra Demon
	- Ceaseless Discharge
	- Centipede Demon
	- Chaos Witch Quelaag
	- Crossbreed Priscilla
	- Dark Sun Gwyndolin
	- Demon Firesage
	- Four Kings
	- Gaping Dragon
	- Great Grey Wolf Sif
	- Gwyn Lord of Cinder
	- Iron Golem
	- Moonlight Butterfly
	- Nito
	- Ornstein And Smough
	- Pinwheel
	- Seath the Scaleless
	- Stray Demon
	- Taurus Demon
	- The Bed of Chaos
	- Artorias the Abysswalker
	- Black Dragon Kalameet
	- Manus, Father of the Abyss
	- Sanctuary Guardian

## Activar Hoguera
Con esta configuración se pasará automáticamente de Split cuando una fogata sea activada

![Ds1Bonfire](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/Ds1BonFire.png)
- **Bonfire**: Se debe seleccionar el Hoguera. (Se Puede Buscar escribiendo)
- **State**:
	- **Discovered**:  Cuando la hoguera es cargada en el mapa
	- **Unlocked**: Cuando se Activa la hoguera
	- **Kindled 1**: Cuando se sube el Estus +1 en esa hoguera
	- **Kindled 2**: Cuando se sube el Estus +2 en esa hoguera
	- **Kindled 3**: Cuando se sube el Estus +3 en esa hoguera
- **How**:  
	- **Loading Game After**: El evento sucederá luego de una pantalla de carga
	- **Inmediatly**: El Evento sucede inmediatamente después de State

## Sube Nivel Personaje
Con esta configuración se pasará automáticamente de Split cuando se suba un Atributo especifico en una hoguera

![Ds1Lvl](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/Ds1Lvl.png)
- **Attribute**: Selecciona el atributo
- **Value**: El valor el cual por el atributo realiza Split
**How**:  
	- **Loading Game After**: El evento sucederá luego de una pantalla de carga
	- **Inmediatly**: El Evento sucede inmediatamente al subir el nivel.

## Pasar sobre Posición
Con esta configuración se pasará automáticamente de Split cuando el jugador pase por cierta ubicación

![Ds1Position](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/Ds1Position.png)

- **How**:
	-  **Loading Game After**: El evento sucederá luego de una pantalla de carga
	- **Inmediatly**: El Evento sucede inmediatamente al pasar la zona
- **Get Position**: Con el jugador en el sitio rellena automáticamente los valores **X,Y,Z**
- **Margin**: Es el margen de la posición en todas las direcciones +/- Valor

## Obtener un ítem
Con esta configuración se pasará automáticamente de Split cuando el jugador obtenga un ítem

![SekiroBosses](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/SekiroBosses.png)

> Estructura Similar a Bosses pero con ítems
 - **How**:  
	- **Loading Game After**: El evento sucederá luego de una pantalla de carga
	- **Inmediatly**: El Evento sucede inmediatamente después de recibir las almas
 - **Ítems**:
	- Todos los ítems del juego.  (Se Puede Buscar escribiendo)

# Dark Souls II Splitter
## Compatibilidad
El Spliter es compatible con las últimas versiones de:
-  **Dark Souls II**
- **Dark Souls II: Scholar of the First Sin**

## Muere un Boss
Con esta configuración se pasará automáticamente de Split cuando un Boss muera

[Estructura General](https://github.com/neimex23/HitCounterManager/wiki/Espa%C3%B1ol#estructura-principal)

 - **How**:  
	- **Loading Game After**: El evento sucederá luego de una pantalla de carga
	- **Inmediatly**: El Evento sucede inmediatamente después de recibir las almas
 - **Bosses**:
	 - The Last Giant
	 - The Pursuer
	 - Executioners Chariot
	 - Looking Glass Knight
	 - The Skeleton Lords
	 - Flexile Sentry
	 - Lost Sinner
	 - Belfry Gargoyles
	 - Ruin Sentinels
	 - Royal Rat Vanguard
	 - Royal Rat Authority
	 - Scorpioness Najka
	 - The Duke's Dear Freja
	 - Mytha, the Baneful Queen
	 - The Rotten
	 - Old DragonSlayer
	 - Covetous Demon
	 - Smelter Demon
	 - Old Iron King
	 - Guardian Dragon
	 - Demon of Song
	 - Velstadt, The Royal Aegis
	 - Vendrick
	 - Darklurker
	 - Dragonrider
	 - Twin Dragonriders
	 - Prowling Magnus and Congregation
	 - Giant Lord
	 - Ancient Dragon
	 - Throne Watcher and Throne Defender
	 - Nashandra
	 - Aldia, Scholar of the First Sin
	 - Elana, Squalid Queen
	 - Sinh, the Slumbering Dragon
	 - Afflicted Graverobber, Ancient Soldier Varg, and Cerah the Old Explorer
	 - Blue Smelter Demon
	 - Fume knight
	 - Sir Alonne
	 - Burnt Ivory King
	 - Aava, the King's Pet
	 - Lud and Zallen, the King's Pets

## Sube Nivel Personaje
Con esta configuración se pasará automáticamente de Split cuando se suba un Atributo especifico en una hoguera

![Ds2Lvl](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/Ds2Lvl.png)
- **Attribute**: Selecciona el atributo
- **Value**: El valor el cual por el atributo realiza Split
**How**:  
	- **Loading Game After**: El evento sucederá luego de una pantalla de carga
	- **Inmediatly**: El Evento sucede inmediatamente al subir el nivel.

## Pasar sobre Posición
Con esta configuración se pasará automáticamente de Split cuando el jugador pase por cierta ubicación

![Ds2Position](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/Ds2Position.jpg)
- **How**:
	-  **Loading Game After**: El evento sucederá luego de una pantalla de carga
	- **Inmediatly**: El Evento sucede inmediatamente al pasar la zona
- **Get Position**: Con el jugador en el sitio rellena automáticamente los valores **X,Y,Z**
- **Margin**: Es el margen de la posición en todas las direcciones +/- Valor

# Dark Souls III
## Compatibilidad
El Spliter es compatible con todas las versiones de:
-  **Dark Souls III**
-  La bandera de **Subir el personaje no funciona en versiones anteriores a la 1.15.0**

## Muere un Boss
Con esta configuración se pasará automáticamente de Split cuando un Boss muera

[Estructura General](https://github.com/neimex23/HitCounterManager/wiki/Espa%C3%B1ol#estructura-principal)

 - **How**:  
	- **Loading Game After**: El evento sucederá luego de una pantalla de carga
	- **Inmediatly**: El Evento sucede inmediatamente después de recibir las almas
 - **Bosses**:
	 - Iudex Gundyr
	 - Vordt of the Boreal Valley
	 - Curse-Rotted Greatwood
	 - Crystal Sage
	 - Abyss Watchers
	 - Deacons of the Deep
	 - High Lord Wolnir
	 - Old Demon King
	 - Pontiff Sulyvahn
	 - Yhorm the Giant
	 - Aldrich, Devourer of Gods
	 - Dancer of the Boreal Valley
	 - Dragonslayer Armour
	 - Oceiros, the Consumed King
	 - Champion Gundyr
	 - Lothric, Younger Prince
	 - Ancient Wyvern
	 - Nameless King
	 - Soul of Cinder
	 - Sister Friede
	 - Champion's Gravetender & Gravetender Greatwolf
	 - Demon in Pain & Demon From Below / Demon Prince
	 - Halflight, Spear of the Church
	 - Darkeater Midir
	 - Slave Knight Gael

## Sube Nivel Personaje
Con esta configuración se pasará automáticamente de Split cuando se suba un Atributo especifico en una hoguera

![Ds3Lvl](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/Ds3Lvl.png)
- **Attribute**: Selecciona el atributo
- **Value**: El valor el cual por el atributo realiza Split
**How**:  
	- **Loading Game After**: El evento sucederá luego de una pantalla de carga
	- **Inmediatly**: El Evento sucede inmediatamente al subir el nivel.

## Activar Hoguera
Con esta configuración se pasará automáticamente de Split cuando una fogata sea activada

![Ds3Bonfire](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/Ds3Bonfire.jpg)
- **Bonfire**: Se debe seleccionar el Hoguera. (Se Puede Buscar escribiendo)
- **How**:  
	- **Loading Game After**: El evento sucederá luego de una pantalla de carga
	- **Inmediatly**: El Evento sucede inmediatamente al activar la hoguera.

## Eventos Personalizados

Usar esta opción si el evento que buscan no está en las opciones anteriores
**Ejemplo obtener un ítem. **

![Ds3Cf](https://github.com/neimex23/HitCounterManager/blob/master/Images/Wiki/Ds3Cf.png)

 - **Get List Flags**: Abre un navegador con un Pastebin que contiene referencias a todos los eventos en Ds3. Si es por número debe ingresarse en ID, en caso contrario utilizar las opciones que aparecen.
  - **How**:
	 - **Loading Game After**: El evento sucederá luego de una pantalla de carga
	 - **Inmediatly**: El Evento sucede inmediatamente.

# Elden Ring Splitter
### Muy Pronto
