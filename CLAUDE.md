<!-- kit:inicio — reglas comunes del equipo de Josué (kit 1.6.7). `nueva-app.sh --actualizar-app` reemplaza este bloque; lo propio de la app va fuera de él. -->
Habla y documenta en español (el formato de respuesta lo da el estilo `josue` de la PC).

## Git y GitHub
1. Al empezar cada tarea: `git fetch`. Si la rama actual ya se fusionó en `origin/main` o estás atrás, cámbiate a
   `main` y haz `git pull --ff-only`; dilo en una línea.
2. Una rama por cambio. Al terminar: commit, `git push -u origin <rama>`, `gh pr create` con resumen y nota de
   despliegue; si el repo tiene GitHub Actions, espera `gh pr checks --watch`. Dale a Josué el enlace del PR.
3. Merge solo con su «sí» explícito: `gh pr merge --squash --delete-branch` y luego `git checkout main && git pull --ff-only`.
4. Nunca push a `main` ni `--force` (el guardián lo bloquea).

## Diseño
Nunca elijas tú el diseño visual. Si SPEC.md (o el documento de la app) no tiene «## Diseño», pregunta a Josué
cuál usar o pídele que escriba `/diseno`.

## Secretos
No leas `.env` ni llaves (el guardián y los permisos lo bloquean). Para saber qué variables existen, usa
`.env.example` (o el equivalente de la app). Variables nuevas: en el ejemplo sin valor real, y dile a Josué cuáles poner.
<!-- kit:fin -->
