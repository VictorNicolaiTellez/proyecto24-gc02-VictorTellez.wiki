Tras haber completado la practica 3 teniendo una versión estable del código, se procedió a realizar un fork del repositorio. 
Después siguiendo los pasos de enlazamiento de GitHub con Sonar, mostrado en los apuntes del tema 6 se realizo el gitflow y creo el archivo sonarprperties. A continuación se realizo el primer scanner del proyecto donde nos refleja los issues que se muestran en la imagen a a continuación

![image](https://github.com/user-attachments/assets/62dd732c-5fdb-4cea-ad33-234680c58f47)


Antes de nada se realizo la sincronización de los dos repositorios de github, tanto original como fork quedando de la siguiente manera:
![image](https://github.com/user-attachments/assets/f5a80ba6-98b5-45b4-bd1b-520f55b7ffbb)



A partir de aquí el equipo se dividió al menos 4 tareas para cada uno, tratando de que estas tareas sean diferentes.
A continuacion se muestran las tareas que se van a realizar y tratar de corregir:

## Tarea 1: Don't disclose "Flask" secret keys.(UP-342)
![image](https://github.com/user-attachments/assets/ee833f7e-7d86-444e-a62d-ef69a5051ad3)

Lo primero que se hizo fue crear las incidencia en Jira, estas fue creada del tipo Error.La tarea tiene el nombre original de sonarcloud, asi como una breve descripción. El tiempo estimado se estableció superior al de sonarcloud para evitar posibles retrasos.

Una vez creada se procedió a crear una rama correspondiente a ese error para poder trabajar con el.

Para solucionar esta primera tarea se realizo lo siguiente:

Primero, instala python-dotenv:

   `pip install python-dotenv`

Luego, crea un archivo .env en la raíz de tu proyecto:

   `FLASK_SECRET_KEY="tu_clave_secreta_aqui`

Y en tu código, carga las variables del archivo .env:

`  from dotenv import load_dotenv`
  `import os`

  `load_dotenv()  # Carga las variables de entorno desde el archivo .env`

  `app = Flask(__name__)`
  `app.config['SECRET_KEY'] = os.getenv('FLASK_SECRET_KEY')`

3. Añadir .env a .gitignore
Es importante agregar el archivo .env al archivo .gitignore para asegurarte de que no se suba a un repositorio de Git aunque en este caso si lo subiremos

## Tarea 2: Remove this unused argument(UP-343)
![image](https://github.com/user-attachments/assets/98c0a78a-3485-4c8d-9838-ec90c3105e7d)


Lo primero que se hizo fue crear las incidencia en Jira, estas fue creada del tipo Error.La tarea tiene el nombre original de sonarcloud, asi como una breve descripción. El tiempo estimado se estableció superior al de sonarcloud para evitar posibles retrasos.

Una vez creada se procedió a crear una rama correspondiente a ese error para poder trabajar con el.

En este error nos pide que eliminemos lo siguiente:
        `'/series/{id}/temporadas/{temporadaId}/capitulos'.format(id='id_example', temporada_id='temporada_id_example'),`

Aquí, el argumento temporada_id en la cadena de formato no está siendo utilizado correctamente. En lugar de temporada_id, la cadena de formato debe hacer referencia a la variable temporadaId

## Tarea 3: A form label must be associated with a control.(UP-344)
![image](https://github.com/user-attachments/assets/94117e97-96f9-4ffe-86ac-ee770dde2ca2)


Lo primero que se hizo fue crear las incidencia en Jira, estas fue creada del tipo Error.La tarea tiene el nombre original de sonarcloud, asi como una breve descripción. El tiempo estimado se estableció superior al de sonarcloud para evitar posibles retrasos.

Una vez creada se procedió a crear una rama correspondiente a ese error para poder trabajar con el.

En este error habia dos soluciones posibles: 
La primera seria:
                   ` <label>`
                    `<input type="password" id="password1" name="password1" class="profile-input">`
                    `Nueva contraseña:`
                    `</label>`

La segunda opcion seria :
`<label for="email">Correo electrónico:</label>`

En mi caso me decante por la primera opcion debido a que es la que recomendaba sonar.


## Tarea 4: Delete this unreachable code or refactor the code to make it reachable.(UP-345)
![image](https://github.com/user-attachments/assets/c0555c76-f42e-4c9a-9ca9-a25481c1e248)



Lo primero que se hizo fue crear las incidencia en Jira, estas fue creada del tipo Error.La tarea tiene el nombre original de sonarcloud, asi como una breve descripción. El tiempo estimado se estableció superior al de sonarcloud para evitar posibles retrasos.

Una vez creada se procedió a crear una rama correspondiente a ese error para poder trabajar con el.

Este error simplemente se soluciono borrando la linea de código pues estaba duplicada y no era par nada útil.



Tras haber hecho los commit, push y merges correspondientes el proyecto queda de la siguiente manera:

![image](https://github.com/user-attachments/assets/35d0d74c-985e-45e9-92a9-b676031cff85)


Como podemos ver hemos solucionado los errores escogidos, pero por desgracia no hemos pasado el quality test, pero esto es debido a las restricciones que tiene sonarcloud.




