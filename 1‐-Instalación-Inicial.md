Para instalar el proyecto requerirán de un computador donde deberán descargar los siguientes softwares:

1. Docker desktop: https://www.docker.com/products/docker-desktop/ Algunos usuarios mencionaron que para que les funcionen deben reiniciar el computador
2. Visual studio code u otro IDE: https://code.visualstudio.com/
3. Postman: https://www.postman.com/downloads/
4. Github desktop: https://desktop.github.com/download/

Github desktop lo comenzaremos a usar en la sesión 2, para que puedan guardar una versión del proyecto de ustedes en su cuenta. 


## Descarga
El proyecto lo descargan de esta misma página donde dice "code" y deberán seleccionar el botón verde code y seleccionar descargar como zip. esto también lo pueden hacer con código con el comando `git clone https://github.com/martinomg/Directus-Prototyper.git` en la carpeta que quieran descargarlo

<img width="1449" height="685" alt="Screenshot 2025-08-08 at 3 09 46 PM" src="https://github.com/user-attachments/assets/64c6ff65-fde8-443f-a3df-e715f30627d0" />

## Instalación

Una vez con el zip en mano pueden descomprimirlo donde vayan a usarlo. Acá les recomiendo que cuando se trate de código nunca lo hagan en carpeta en la nube como onedrive o dropbox, dado que tienden a corromperse y hacerles muy lenta sus sincronizaciones dado que son cientos de miles de archivos los que usan las librerías de programación.

Acá deben:
1. Descromprimirlo donde lo vayan a usar. Yo por ejemplo tengo una carpeta en documents/DEV donde coloco todas mis cosas
2. Una vez descromprimido deben abrirlo con Visual studio code, con la opción open `file > open folder` y seleccionar la carpeta asociada
3. Ya con el proyecto abierto deben copiar el archivo `.env.example` en la misma carpeta y volverlo un `.env`. Esto porque ese tipo de archivos es muy inseguro y no recomendado subirlo a la nube. Uno les deja un esquema. En este caso el ejemplo está listo para poner a andar directus. En sesiones posteriores le agregaremos algunas cosas
4. Por último, luego de haber reiniciado su computador para que los comandos de docker funcionen en su sistema, deben abrir nuevamente la  carpeta en visual studio code y abrir el terminal yendo a `view > terminal` y escribir `docker compose up`. Este comando recuerden que debe correr en la carpeta raiz del proyecto, por eso es importante que lo abran en visual studio con la opción open folder.

El comando docker compose hace lo siguiente:
- En caso de que no tengan instalado el contendor, les va a construir el contenedor, lo que significa que va a instalar todo y va a dejar corriendo la aplicación.
- En caso de ya estar instalado va a correr el contenedor si es que no está corriendo y va a instalar cualquier servicio que falte si es que agregaron algo más al archivo `docker-compose.yml`. Acá es importante que sepan que si docker está correctamente instalado y reiniciaron su computador después de ya haber instalado el proyecto, si es que tienen configurado docker para que se inicie con el inicio de sesión de su equipo, este ya habrá empezado, así que si corren `docker compose up` probablemente les dará un error dado que el contenedor ya está corriendo. Acá dependiendo de su computador y cuántos recursos les use, les dejo a su discreción definir si quieren que docker corra siempre con el computador.

El mismo efecto de que el contendor queda corriendo de por detrás sin ustedes verlo en el terminal pueden hacerlo con el comando `docker compose up -d` que lo que hace es inicializar el contenedor y sacarlo de la instancia del terminal. Acá después pueden ver en docker desktop que estará corriendo pero no verán como corre desde la consola.

## Ejecutando la aplicación
En el terminal usando `docker compose up` la aplicación les dirá que está corriendo exitosamente en el puerto 8055. Este es el puerto interno que directus usa para su app en este ambiente virtual, pero en su computador es otro. Yo los configuré de la siguiente forma:

17771: Postgresql. Acá las credenciales de acceso son usuario directus y contraseña directus, y pueden acceder como en cualquier otro sistema con un cliente como DBeaver u otro por si quieren meterle mano a postgresql.
17777: Directus. La aplicación en su computador corre entonces ya sea en http://localhost:17777, http://0.0.0.0:17777 o bien http://127.0.0.1:17777 Recuerden que estas 3 urls iniciales son equivalentes y dependiendo de su sistema operativo una u otra les funcionará. En Mac las 3 toman, pero en windows generalmente la que siempre es aceptada es 127.0.0.1 así que para que sepan que deben probar las otras si es que no les carga.
17773: Qdrant (la base vectorial). Misma historia que Directus, acá si quieren echar una mirada a la interfaz de qdrant lo pueden hacer vía http://127.0.0.1:17773/dashboard

## Acceso

Una vez en Directus, para efectos del ejercicio usen las credenciales por defecto que son `admin@example.com` y contraseña `d1r3ctu5`

## Solicitudes de primera sesión
Acá les dejo un archivo que pueden importar en postman donde están las solicitudes que hicimos en el taller. Abriendo su espacio de trabajo colocan en el software `file > import`
[Prototipo.postman_collection.json](https://github.com/user-attachments/files/21690454/Prototipo.postman_collection.json)


