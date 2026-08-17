# Publicación en GitHub Pages — Control de Trabajos

## Estado actual del repositorio (investigado, no modificado)

- `git remote -v` no devuelve ningún remoto configurado. El repositorio BLULAB es actualmente **local**, sin un repositorio en GitHub.com vinculado.
- No existe carpeta `.github/` ni workflows de CI/CD en la raíz del repositorio.
- No hay evidencia de GitHub Pages activo ni de ningún despliegue previo.
- Rama actual: `codex/hermes-demo-operativa` (rama de trabajo, no `main`).

**Conclusión:** no hay ningún sistema de publicación existente con el que esta herramienta pueda interferir. La publicación de Control de Trabajos sería la primera activación de GitHub Pages en este repositorio.

## Ruta recomendada (más segura, cuando se autorice)

GitHub Pages solo puede servir **un** sitio por repositorio de forma nativa (salvo Pages por organización/usuario), sirviendo desde una rama y carpeta específicas. Para minimizar riesgo de interferir con otras herramientas o zonas de BLULAB (KERNEL, AGENTES, OPERACION, `ordenes_compra`, etc.), se recomienda:

### Opción A — Pages sirviendo desde `/docs` en `main` (recomendada)

1. Crear el repositorio remoto en GitHub (si aún no existe) y hacer push de `main`.
2. En GitHub → Settings → Pages, configurar:
   - Source: `Deploy from a branch`
   - Branch: `main`, carpeta `/docs`
3. Copiar (no mover) el contenido publicable de `control_trabajos/` dentro de `/docs/control-trabajos/` en la raíz del repositorio, de modo que quede accesible en:
   ```text
   https://<usuario>.github.io/<repositorio>/control-trabajos/
   ```
4. Esto deja `herramientas_operativas/control_trabajos/` como la fuente de desarrollo, y `/docs/control-trabajos/` como la copia servida — sin mover ni reorganizar el árbol original.

### Opción B — Repositorio dedicado para la herramienta

Si se prefiere no tocar la raíz de BLULAB en absoluto:

1. Crear un repositorio nuevo, independiente, solo para `control_trabajos/`.
2. Publicar ese repositorio con GitHub Pages desde `main` (raíz).
3. URL resultante:
   ```text
   https://<usuario>.github.io/<nombre-del-repo-nuevo>/
   ```

Esta opción aísla completamente la herramienta del resto de BLULAB, al costo de mantener el código en dos lugares (o usar un subtree/submodule más adelante).

### Opción C — GitHub Pages sirviendo la rama completa

Menos recomendable: publicar todo el repositorio BLULAB en Pages expondría públicamente el resto del contenido del repositorio (KERNEL, AGENTES, auditorías, etc.), no solo esta herramienta. **No usar** salvo que todo el repositorio esté destinado a ser público y esa exposición sea intencional.

## URL esperada

Dependiendo de la opción elegida, la URL permanente sería de una de estas formas:

```text
https://<usuario>.github.io/<repositorio>/control-trabajos/     (Opción A)
https://<usuario>.github.io/<nombre-del-repo-nuevo>/            (Opción B)
```

El `<usuario>` y `<repositorio>` exactos dependen de dónde se decida alojar el remoto de BLULAB, lo cual no ha sido definido todavía.

## Qué falta antes de publicar

- [ ] Decidir si BLULAB (o solo esta herramienta) tendrá un repositorio remoto en GitHub.
- [ ] Elegir Opción A, B o C.
- [ ] Confirmar visibilidad del repositorio (público, ya que GitHub Pages gratuito en repos privados requiere plan de pago para organizaciones, aunque en cuentas personales Pages sí funciona en privados).
- [ ] Ejecutar `git push` al remoto elegido (no realizado en esta misión).
- [ ] Activar GitHub Pages en Settings del repositorio (no realizado en esta misión).

Ninguna de estas acciones fue ejecutada. Este documento únicamente deja preparada la ruta.
