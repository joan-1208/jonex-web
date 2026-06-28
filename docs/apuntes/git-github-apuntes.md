Git y GitHub
Estado

✅ Completado durante el desarrollo de Jonex Web.

Fecha: 28 de junio de 2026

Proyecto: Jonex Web

Objetivo

Aprender a utilizar Git para controlar versiones del proyecto y GitHub para almacenarlo en Internet como respaldo y portafolio profesional.

¿Qué aprendí?

Durante este proceso aprendí:

Qué es Git.
Qué es GitHub.
La diferencia entre ambos.
Cómo crear un repositorio local.
Cómo crear un repositorio remoto.
Cómo conectar ambos.
Cómo subir un proyecto a GitHub.
Cómo solucionar errores de autenticación.
Cómo verificar que todo quedó correctamente configurado.
Conceptos
¿Qué es Git?

Git es un sistema de control de versiones.

Permite guardar diferentes estados del proyecto mediante commits.

Gracias a Git puedo volver a una versión anterior si cometo un error.

Ejemplo:

Versión 1
      ↓
Versión 2
      ↓
Versión 3

Cada flecha representa un commit.

¿Qué es GitHub?

GitHub es una plataforma en Internet donde se almacenan repositorios Git.

Sirve para:

hacer copias de seguridad
compartir proyectos
colaborar con otros desarrolladores
construir un portafolio profesional
Diferencia entre Git y GitHub
Git	GitHub
Funciona en el computador	Funciona en Internet
Guarda versiones	Almacena repositorios
No necesita Internet	Necesita Internet
Controla cambios	Comparte proyectos
Lo que hice paso a paso
1. Revisé el estado del proyecto
git status

Sirve para ver qué archivos fueron modificados.

2. Agregué los archivos
git add .

Sirve para preparar todos los archivos que serán guardados en el siguiente commit.

3. Guardé los cambios
git commit -m "Completa día 8 y actualiza documentación"

Crea una nueva versión del proyecto.

4. Intenté subir el proyecto
git push

Apareció el error:

No configured push destination
¿Qué significaba?

Git no sabía a qué repositorio de GitHub debía enviar el proyecto.

5. Creé el repositorio en GitHub

Nombre:

jonex-web

Tipo:

Public

Sin README.

Sin .gitignore.

Sin licencia.

6. Conecté Git con GitHub
git remote add origin https://github.com/joan-1208/jonex-web.git
¿Qué hace?
remote = conexión remota
add = agregar
origin = nombre del repositorio remoto
URL = dirección del repositorio
7. Verifiqué la conexión
git remote -v

Resultado:

origin ... (fetch)

origin ... (push)

Esto confirmó que Git ya conocía el repositorio de GitHub.

8. Revisé la rama
git branch

Resultado:

* master
9. Cambié el nombre de la rama
git branch -M main
¿Por qué?

Actualmente GitHub utiliza main como rama principal.

10. Verifiqué nuevamente
git branch

Resultado:

* main
11. Primer intento de subir
git push -u origin main

Error:

403 Permission denied
¿Por qué ocurrió?

Git estaba intentando subir el proyecto usando otro usuario.

Mi repositorio pertenecía a:

joan-1208

pero Git estaba autenticado como otro usuario.

Solución

Configuré mi información.

git config --global user.name "joan-1208"
git config --global user.email "tu_correo@gmail.com"

Después inicié sesión nuevamente desde VS Code.

GitHub solicitó autorización.

También pidió verificar la identidad mediante correo electrónico.

12. Subida exitosa

Ejecuté:

git push -u origin main

Resultado:

Branch 'main' set up to track origin/main.

Significa que el proyecto fue subido correctamente.

13. Verificación final

Ejecuté nuevamente:

git push -u origin main

Resultado:

Everything up-to-date
¿Qué significa?

Significa que:

no hay cambios pendientes
Git local y GitHub están sincronizados
Comandos aprendidos
Comando	Función
git status	Ver el estado del proyecto
git add .	Preparar archivos
git commit -m	Guardar una versión
git remote add origin	Conectar GitHub
git remote -v	Ver conexión
git branch	Ver ramas
git branch -M main	Renombrar rama
git push -u origin main	Subir proyecto
git push	Subir cambios futuros
Flujo de trabajo que usaré a partir de ahora

Cada vez que termine una tarea haré:

git status

↓

git add .

↓

git commit -m "Descripción del avance"

↓

git push
Conclusión

Durante este proceso aprendí a conectar un proyecto local con GitHub, resolver errores de autenticación, cambiar la rama principal a main, publicar mi proyecto por primera vez y sincronizarlo correctamente. Ahora puedo utilizar Git y GitHub como herramientas para respaldar mi trabajo, mantener un historial de cambios y construir mi portafolio como desarrollador.