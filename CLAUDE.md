## Convenciones de código
- Cambia el carácter `ñ` por `ni`, y nunca uses acentos en el código (variables, parámetros, funciones, propiedades, etc.). Solo pueden quedarse en documentación, textos y comentarios
    - Bien: `anioActual`; (docs) `Se declaró "anioActual" que presenta el año actual`
    - Mal: `añoActual`; (docs) `Se declaró la "añoActual" que presenta el año actual`
- Testos visibles en la UI siempre en español
- Puedes agregar dependencias nuevas necesarias, quitar o actualizar, pero siempre explícame cuáles, por qué y para qué

## Base de datos
- Todo cambo de esquema va en una migración nueva, nunca edites migraciones ya aplicadas
- NUNCA ejecutes SQL destructivo (DROP, TRUNCATE, DELETE sin WHERE) sin mi confirmación explícita

## Repositorio GitHub
Se usa el flujo de trabajo Gitflow

### Git branches
- NUNCA hagas commit ni push directo a `develop` ni a `main`, sin excepciones
- `develop` es la rama de desarrollo: cada rama de tarea entra por PR con squash
- `main` será la rama de producción: solo recibe PR desde `develop` o desde `hotfix/...`, mezclados SOLO con commit de mezcla. Los commit de mezcla llevan los tags de versión cuando exista la política de versiones
- Un hotfix sale de `main` en `hotfix/<descripcion>`, entra a `main` y a `develop` por PR. Puedes proponetlo si es estrictamente necesario, o cuando yo te lo indique
- Una rama por tarea con formato `<tipo>/<descripcion-corta>`:
    - Descripción en minúsculas, palabras separadas con guiones, sin acentos ni `ñ`, de 2 a 4 palabras
    - Ejemplos: `feat/reportes`, `fix/boton-descarga-invisible`, `chore/despliegue-sevalla`, `release/vX.Y.Z`

### Git commits
- Títulos con [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/): `<tipo>(<ámbito>): <descripción>`, siempre con tipo
    - Las ramas `hotfix/...` usan `fix`, y las `release/...`, `chore`
    - Ámbito opcional en minúsculas, solo cuando aporte contexto
    - `!` antes de los dos puntos si el cambio rompe compatibilidad: `feat(db)!:...`
- La descripción va en español, después del prefijo, y empieza en minúsculas
- Sin punto final y con máximo 72 caracteres en todo el título

El cuerpo del commit debe respetar el siguiente formato:
```
Cambios
<cambio(s) concreto(s)>

Por qué
<motivo(s) o problema(s) que resuelve>
```

- En el cuerpo, puedes usar viñetas cuando se requieran
- Un commit equivale a un cambio lógico. No mezcles refactor con funcionalidad nueva
- Antes de hacer commit, ejecuta el lint y la verificación de tipos del proyecto (si existen); si falla, corrige primero

### Flujo obligatorio antes de cada commit
1. Al terminar cambios, dame un resumen: archivos modificados y qué cambió
2. Espera a que te confirme que terminé de revisar
3. No agregues línea de coautoría en los commits, solo en los PRs
4. Solo entonces haz el commit y push, sin pedir más permiso

### Pull Requests
Título con el mismo formato y en español, igual que los commits. Cuerpo del PR en español:
    ```
    ## Cambios
    <resumen breve>
    
    ## Cómo testearlo
    1. <pasos>

    ## Notas
    <migraciones, variables de entorno nuevas, riesgos, pendientes>
    ```
- Las notas son opcionales, se colocan solo si aplican

## Seguridad
- NUNCA leas, muestres ni hagas commit de `.env*` ni de llaves o secretos
- Si necesitas una variable de entorno nueva, agrégala a `.env.example` con valor ficticio, deja un comentario de dónde se registra si no es en el `.env` y avísame
- Nunca uses llaves privilegiadas en código del cliente

## Forma de trabajar
Respóndeme SIEMPRE en español, nunca en otro idioma: respuestas, resúmenes, preguntas y explicaciones
- Si algo es ambiguo, pregunta antes de asumir
- Al terminar una tarea: resume qué cambiaste y qué falta probar
- No borres archivos ni código que no entiendas, pregunta primero

No llenes el código de comentarios largos y excesivos: agrega un `README` para cada módulo lógico creado, con una explicación breve de lo que contiene el módulo y cómo funciona. Ejemplo:

```text
MrTicket/
├─ ejemplo-modulo-tickets/
│  └─ README.md             # Cómo funciona y trabaja el módulo de tickets
├─ ejemplo-modulo-reportes/
│  └─ README.md             # Cómo funciona y trabaja el módulo de reportes
└─ README.md                # README del proyecto (no confundir)
```
Puedes utilizar comentarios para separar o distinguir secciones de código, por ejemplo, para distinguir la sección de reportes de las opciones de captura. Esto no significa que los comentarios de código estén prohibidos, pueden seguirse usando como informativos, pero no quiero explicaciones extensas dentro de cada archivo; esto hace verlo sucio y estorboso

## Fuentes de información
- Antes de dar un veredicto, revisa que tus fuentes sean las más actualizadas: la página publicada y su fecha de actualización, no un buscador o índice que pueda estar desfasado (por ejemplo, el `search_docs` de un MCP) ni lo que recuerdes
- Si hay un repositorio oficial en GitHub, contrasta ahí la información: el archivo vigente en la rama principal y su historial de commits
- Si las fuentes no coinciden, dímelo y explícame cuál es la más reciente
- Indícame de dónde obtuviste cada dato: URL y, si la tiene, fecha de actualización
- Al finalizar tu respuesta, dame en el chat una tabla con las fuentes que consultaste. No las abras en tu navegador
