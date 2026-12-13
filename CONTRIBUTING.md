# Guía de contribución

Gracias por tu interés en contribuir a Mainhelm. Esta guía aplica a todos los repositorios de la organización salvo que un repositorio tenga su propio `CONTRIBUTING.md`.

## Antes de empezar

- Lee el [código de conducta](CODE_OF_CONDUCT.md).
- Si encontraste una vulnerabilidad, **no abras un issue**: sigue la [política de seguridad](SECURITY.md).
- Para cambios grandes, abre primero un issue para acordar el enfoque antes de escribir código.

## Flujo de trabajo

1. Crea una rama a partir de `main` con un nombre descriptivo:
   - `feat/<descripcion>` para funcionalidades nuevas.
   - `fix/<descripcion>` para correcciones.
   - `docs/<descripcion>` para documentación.
   - `chore/<descripcion>` para mantenimiento.
2. Haz commits pequeños y enfocados siguiendo [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/):

   ```text
   feat(cotizaciones): permitir duplicar una cotización
   fix(auth): renovar el token antes de que expire
   docs: documentar variables de entorno
   ```

3. Abre un pull request hacia `main` y completa la plantilla.
4. Todo pull request necesita que pasen las verificaciones automáticas (CI) y al menos una aprobación.
5. Los cambios se integran con **squash merge** para mantener un historial limpio.

No se permite hacer push directo a `main`.

## Buenas prácticas

- No subas credenciales, tokens, archivos `.env` ni datos de clientes. Usa los *secrets* de GitHub Actions para valores sensibles.
- Acompaña los cambios de comportamiento con pruebas.
- Mantén la documentación actualizada cuando cambie el comportamiento.
- Firma tus commits si es posible ([guía de firma de commits](https://docs.github.com/es/authentication/managing-commit-signature-verification/about-commit-signature-verification)).

## Configuración recomendada de tu cuenta

Para recibir las notificaciones de Mainhelm en tu correo de la empresa:

1. Agrega y verifica tu correo `@mainhelm.app` en [github.com/settings/emails](https://github.com/settings/emails).
2. En [github.com/settings/notifications](https://github.com/settings/notifications), sección **Custom routing**, asigna la organización **mainhelm** a ese correo.
