# mainhelm/.github

Repositorio de configuración común de la organización **Mainhelm** en GitHub.

## Contenido

| Ruta                               | Propósito                                                                             |
| ---------------------------------- | ------------------------------------------------------------------------------------- |
| `profile/README.md`                | Portada pública que se muestra en [github.com/mainhelm](https://github.com/mainhelm). |
| `profile/assets/`                  | Banners del perfil en versión clara y oscura (SVG).                                   |
| `SECURITY.md`                      | Política para reportar vulnerabilidades.                                              |
| `CONTRIBUTING.md`                  | Guía de contribución.                                                                 |
| `CODE_OF_CONDUCT.md`               | Código de conducta.                                                                   |
| `SUPPORT.md`                       | Canales de soporte.                                                                   |
| `.github/ISSUE_TEMPLATE/`          | Formularios para reportar errores y proponer mejoras.                                 |
| `.github/pull_request_template.md` | Plantilla para pull requests.                                                         |
| `.github/CODEOWNERS`               | Equipo responsable de revisar los cambios de este repositorio.                        |
| `.github/workflows/`               | Workflows reutilizables: `convenciones` y `secretos`.                                 |

## Cómo funcionan estos archivos

GitHub aplica estos archivos de comunidad **por defecto** a todos los repositorios de la organización que no tengan su propia versión. Si un repositorio necesita algo distinto, basta con crear el archivo en ese repositorio y tendrá prioridad sobre este.

## Versiones de los workflows

Los workflows reutilizables se publican con un tag `vX.Y.Z` para todo el repositorio. Los demás repos los fijan por SHA, con la versión en un comentario, y Dependabot propone las actualizaciones.

| Cambio                                                                               | Versión |
| ------------------------------------------------------------------------------------ | ------- |
| Puede romper a quien lo usa: renombrar un archivo un check, o una regla más estricta | Mayor   |
| Funcionalidad nueva compatible                                                       | Menor   |
| Corrección o actualización de dependencias                                           | Parche  |

Documentación: [Crear un archivo de salud de comunidad predeterminado](https://docs.github.com/es/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).

> Este repositorio es **público**. No agregues información interna, credenciales ni datos de clientes.
