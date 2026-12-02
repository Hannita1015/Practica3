== 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸==

## **Tecnológico Nacional de México**

## **Instituto Tecnológico de Milpa Alta II**

## Anexo: Conceptos clave y consideraciones importantes


🌟Materia: Fundamentos de Ingenieria de Software

💻Carrera: Ingeniería en Sistemas Computacionales

🌟Semestre: Quinto

🌟Profesor: Bollas Paredes Diego Alberto

🌟Alumna: Hanna Alejandra Vilchis Sánchez

🌟Fecha:  01 de diciembre de 2026

== 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸==

### 1. Trabajo temporal con `git stash`

El *stash* funciona como una pila o almacenamiento temporal independiente del historial de commits que guarda las modificaciones en archivos rastreados cuando se requiere cambiar de rama de inmediato:

- **Nombrar cada guardado:** Utilizar `git stash push -m "descripción"` facilita identificar el propósito del borrador cuando se consultan las entradas con `git stash list`.
- **Recuperación limpia:** El comando `git stash pop` vuelve a aplicar el último cambio guardado sobre el directorio de trabajo y lo elimina automáticamente de la lista del stash.
- **Estado del repositorio:** Al guardar en el stash, el árbol de trabajo regresa a un estado limpio (`working tree clean`), lo que permite crear ramas de corrección urgente y fusionarlas sin interferencias.

> **Nota:** Si se desea recuperar el cambio manteniendo una copia de respaldo en la pila del stash, se emplea `git stash apply` en lugar de `git stash pop`.

---

### 2. Anatomía y resolución segura de conflictos de fusión

Un conflicto ocurre cuando dos ramas modifican la misma región de un mismo archivo y Git no puede decidir automáticamente qué versión conservar.

| Elemento o acción | Descripción y propósito |
| :--- | :--- |
| `<<<<<<< HEAD` | Marca el inicio del bloque correspondiente a la rama en la que se encuentra el usuario actualmente. |
| `=======` | Separa el contenido de la rama actual respecto al contenido entrante. |
| `>>>>>>> rama` | Indica el final del bloque proveniente de la rama que se intenta fusionar. |
| **Limpieza obligatoria** | Deben eliminarse las tres marcas delimitadoras antes de ejecutar `git add` y `git commit`. |
| **Verificación de residuos** | Ejecutar `grep -r "<<<<<<<" .` garantiza que no haya quedado ninguna marca de conflicto olvidada en el proyecto. |
| **Cancelación segura** | Si se requiere detener el proceso y volver al estado previo sin pérdidas, basta ejecutar `git merge --abort`. |

---

### 3. Sincronización remota: `fetch`, `pull` y envíos rechazados

Cuando varios colaboradores suben cambios a la misma rama remota, es indispensable distinguir cómo se consultan e integran las actualizaciones:

- **`git fetch` vs. `git pull`:** `git fetch` únicamente descarga los metadatos y commits nuevos del servidor sin modificar los archivos locales; esto permite revisar diferencias antes de integrarlas mediante `git log --oneline master..origin/master`. En cambio, `git pull` descarga y fusiona los cambios directamente sobre la rama activa.
- **Por qué ocurre `rejected ... fetch first`:** Git bloquea el `git push` cuando el repositorio remoto contiene commits que aún no existen en la copia local, evitando sobrescribir el trabajo de otros colaboradores.
- **Flujo de corrección:** Ante un rechazo, se debe ejecutar `git pull --no-rebase`, resolver cualquier conflicto que surja en los archivos compartidos, confirmar la fusión con `git add` y `git commit`, y finalmente repetir `git push`.

---

### 4. Flujo de contribución en proyectos ajenos (`origin` vs. `upstream`)

Al contribuir a un repositorio sin permisos de escritura directa, la colaboración se estructura alrededor de dos remotos distintos:

- **`origin`:** Apunta al **fork** personal dentro de la propia cuenta de GitHub, donde se tiene permiso completo para subir ramas nuevas (`git push -u origin rama`) y desde donde se origina el Pull Request.
- **`upstream`:** Apunta al **repositorio original** del proyecto; se utiliza únicamente como referencia de lectura para sincronizar la rama principal local mediante `git fetch upstream` y `git merge upstream/master` (o `upstream/main`, según el nombre de la rama principal del proyecto original).

---

### 5. Versionado con etiquetas (*Tags*) y visualización del historial

- **Etiquetas anotadas:** El comando `git tag -a v1.0 -m "mensaje"` crea una marca permanente asociada a un commit estable con su descripción correspondiente (como `v1.0` o `v1.1`).
- **Publicación explícita:** Las etiquetas creadas localmente deben enviarse explícitamente al repositorio remoto mediante `git push origin v1.0` (o el nombre de la etiqueta correspondiente) para que aparezcan en la sección *Releases / Tags* de GitHub.
- **Trazabilidad gráfica:** El comando `git log --oneline --graph` despliega una representación visual en la terminal que permite confirmar cómo se bifurcaron las ramas y en qué commit exacto se integraron sus fusiones.