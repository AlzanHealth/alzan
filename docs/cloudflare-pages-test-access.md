# Dar acceso de prueba a la web de Alzan en Cloudflare Pages

Esta guía explica cómo permitir que personas concretas prueben la web publicada sin invitarlas como miembros de la cuenta de Cloudflare. Está dirigida a quien administra el proyecto de Cloudflare Pages.

## Qué hay publicado en este repositorio

El workflow [`Deploy Web Dev`](../.github/workflows/deploy-web-dev.yml) se ejecuta manualmente desde GitHub Actions. Construye la web con `pnpm run build:web` y la sube a Cloudflare Pages como proyecto `alzan-fe`, usando `alzan-fe/dist`.

El workflow no revela cuál URL se debe compartir, qué dominio está conectado ni si Cloudflare Access está configurado. Comprueba la URL concreta en **Cloudflare → Workers & Pages → alzan-fe → Deployments**. Puede ser `alzan-fe.pages.dev`, un alias de rama, una URL de preview o un dominio propio. Comparte la dirección que corresponda al despliegue que quieres probar.

El build recibe `EXPO_PUBLIC_SUPABASE_URL` y `EXPO_PUBLIC_SUPABASE_ANON_KEY` como secretos de GitHub. Esos valores se incluyen en la configuración compilada del cliente; comprueba que el despliegue use el proyecto de Supabase y los datos previstos para las pruebas. El workflow no permite deducir desde el repositorio si esos secretos apuntan a producción o a pruebas: verifica el hostname de la URL en la configuración de GitHub sin mostrar ni copiar claves. Una web alojada no puede conectarse a la Supabase de `localhost` del ordenador de quien la visita; para probar login y datos desde Pages, el build debe apuntar a una instancia remota de pruebas con datos sintéticos. Cloudflare Access protege la entrada a la web, pero no cambia el backend ni las políticas de datos de Supabase.

## Qué protege cada opción

| URL que se comparte | Protección adecuada | Alcance |
| --- | --- | --- |
| URL hash o alias de una preview, por ejemplo `abc123.alzan-fe.pages.dev` o `rama.alzan-fe.pages.dev` | Activar la política de acceso de previews en la configuración del proyecto Pages | Protege las previews. No protege automáticamente `alzan-fe.pages.dev` ni un dominio propio. |
| URL principal `alzan-fe.pages.dev` | Configurar una aplicación de Cloudflare Access para ese hostname, siguiendo el procedimiento de la sección siguiente | Protege la URL principal. Las previews pueden necesitar su propia política. |
| Dominio propio, por ejemplo `pruebas.example.com` | Crear una aplicación de Cloudflare Access para ese hostname concreto | Protege ese dominio. No asumas que proteger `pages.dev` también lo protege. |

Cloudflare Pages trata las previews, la URL principal `pages.dev` y el dominio propio como destinos distintos. La opción **Enable access policy** protege previews; para proteger también el hostname principal hay que configurar una aplicación Access aparte o ajustar la aplicación que Pages crea. Consulta [Preview deployments](https://developers.cloudflare.com/pages/configuration/preview-deployments/) y [Known issues: Enable Access on your `*.pages.dev` domain](https://developers.cloudflare.com/pages/platform/known-issues/#enable-access-on-your-pagesdev-domain).

## Añadir testers por correo

No invites a los testers como miembros de tu cuenta Cloudflare. Para darles acceso solo a la web, usa una política de Cloudflare Access que permita sus direcciones de correo.

### 1. Habilitar el acceso por código de correo

1. Abre Cloudflare Dashboard y entra en la cuenta correcta.
2. Ve a **Zero Trust → Integrations → Identity providers**.
3. Comprueba si existe **One-time PIN**. Si no aparece, selecciona **Add new identity provider → One-time PIN** y guarda.

Cloudflare Access envía un código de un solo uso a los correos autorizados. El código caduca a los 10 minutos. Consulta [One-time PIN login](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/one-time-pin/).

### 2. Proteger las previews

Si vas a compartir una URL de preview:

1. Ve a **Workers & Pages → alzan-fe → Settings → General**.
2. Activa **Enable access policy**.
3. En la política que crea Pages, selecciona **Manage** o abre **Zero Trust → Access controls → Applications** y localiza la aplicación de previews de `alzan-fe`.
4. Añade una política `Allow` separada para los testers. En la regla `Include`, selecciona el criterio de correo (`Emails` o equivalente en la interfaz) e introduce las direcciones completas, una por una. Conserva las políticas de administración que necesites.
5. Selecciona **One-time PIN** como método de autenticación si Cloudflare lo solicita.
6. Revisa todas las políticas de esa aplicación: no debe haber una regla `Allow` para `Everyone`, un acceso general por método de login ni una política `Bypass` que deje la URL pública.
7. Guarda y prueba con la URL exacta de preview.

La política debe permitir correos concretos. No uses `Everyone`, un dominio demasiado amplio ni el selector **Login Methods → One-time PIN** como única condición: ese selector puede permitir a cualquier persona que pueda validar un correo. Consulta [Access policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/).

### 3. Proteger `alzan-fe.pages.dev`

La política automática de previews no protege por sí sola la URL principal. Cloudflare documenta este procedimiento para proteger el hostname raíz de Pages:

1. Primero activa **Enable access policy** para crear la política de previews.
2. Ve a **Zero Trust → Access controls → Applications** y abre la aplicación de `alzan-fe` creada por Pages.
3. Selecciona **Configure** y busca **Public hostname**.
4. En **Subdomain**, elimina el comodín `*` para que la aplicación cubra `alzan-fe.pages.dev`; guarda los cambios. Si Cloudflare indica que el nombre de la aplicación ya existe, cambia su nombre y guarda.
5. Añade una política `Allow` separada para los testers. En `Include`, elige el criterio de correo (`Emails` o equivalente) y añade cada dirección completa. Activa **One-time PIN** y conserva las políticas de administración que necesites.
6. Si también quieres proteger previews, vuelve a **Workers & Pages → alzan-fe → Settings → General** y activa otra vez **Enable access policy**. Comprueba en Access que quedan políticas separadas para `alzan-fe.pages.dev` y `*.<project>.pages.dev`.
7. Revisa todas las políticas de la aplicación principal para descartar reglas `Allow Everyone` o `Bypass`.

Confirma en el dashboard el hostname final antes de compartirlo. La guía de Cloudflare advierte que proteger el dominio principal y las previews requiere revisar que existan las dos aplicaciones/políticas. Consulta [Known issues: Enable Access on your `*.pages.dev` domain](https://developers.cloudflare.com/pages/platform/known-issues/#enable-access-on-your-pagesdev-domain).

### 4. Proteger un dominio propio

Si se comparte un dominio propio conectado a Pages:

1. Comprueba primero que el dominio esté conectado al proyecto Pages.
2. Ve a **Zero Trust → Access controls → Applications → Create new application**.
3. Selecciona **Self-hosted** y añade el hostname exacto, por ejemplo `pruebas.example.com`.
4. Crea una política `Allow` separada para testers. En `Include`, elige el criterio de correo (`Emails` o equivalente) y añade cada dirección completa; usa **One-time PIN**. Conserva las políticas de administración que necesites y descarta reglas `Allow Everyone` o `Bypass`.
5. Guarda y prueba ese dominio. No presupongas que una política para `alzan-fe.pages.dev` cubre el dominio propio.

Cloudflare documenta una aplicación Access separada para el dominio propio cuando también se ha protegido `pages.dev`. Consulta [Known issues: Enable Access on your `*.pages.dev` domain](https://developers.cloudflare.com/pages/platform/known-issues/#enable-access-on-your-pagesdev-domain).

## Qué hace el tester

1. Abre el enlace que le has enviado.
2. Introduce exactamente el correo que añadiste a la política.
3. Abre el correo de Cloudflare, copia el PIN y lo introduce en la pantalla de acceso.
4. Una vez dentro de la web, inicia sesión también en Alzan si la app lo requiere.

Son dos accesos diferentes: Cloudflare Access autoriza a visitar la web; el login de Alzan autentica al usuario dentro de la aplicación. Para retirar el permiso, elimina su correo de la política `Allow`. Si necesitas invalidar sesiones que ya estén abiertas, revisa la duración y revocación de sesiones en Access.

## Comprobar el acceso antes de enviar el enlace

Haz las pruebas en una ventana privada para evitar reutilizar una sesión de Cloudflare:

- Con un correo autorizado, Cloudflare muestra el login y permite continuar después del PIN.
- Con un correo no autorizado, no permite acceder a la web.
- La URL compartida corresponde al despliegue correcto: preview, URL principal o dominio propio.
- Después de superar Cloudflare Access, el login propio de Alzan funciona si forma parte de la prueba.
- El build usa la Supabase destinada a test y no expone datos de producción que los testers no deban ver.

La clave pública de Supabase que necesita una app cliente no reemplaza RLS ni el login de la aplicación. Las políticas de acceso a las tablas deben proteger los datos aunque alguien conozca la URL o la clave pública. No pongas claves secretas o de privilegio elevado en el frontend.

## Problemas habituales

| Síntoma | Qué comprobar |
| --- | --- |
| La URL abre sin pedir código | Estás accediendo a otro hostname; la política cubre previews, no la URL principal o el dominio propio. Revisa el hostname de la aplicación Access. |
| Cloudflare dice que envió el PIN, pero no llega | Confirma que el correo está en la política, revisa spam y permite los correos de Cloudflare. Cloudflare no envía el PIN a usuarios bloqueados aunque la pantalla muestre un mensaje genérico. |
| La web pide código, pero el tester no puede entrar | Comprueba que la política es `Allow`, que el correo coincide exactamente y que no hay otra condición `Require` que el tester no cumpla. |
| Cloudflare deja pasar, pero el login de Alzan falla | Comprueba la configuración de Auth de Supabase del build, sus URL de redirección y el usuario de prueba. Access y Auth de Alzan son capas distintas. |
| Un preview funciona y el dominio propio no | Añade y configura una aplicación Access para el dominio propio. La regla de `pages.dev` no lo cubre automáticamente. |

## Referencias

- [Workflow de despliegue de la web](../.github/workflows/deploy-web-dev.yml)
- [Despliegues de preview de Cloudflare Pages](https://developers.cloudflare.com/pages/configuration/preview-deployments/)
- [Cómo habilitar Access en el dominio `pages.dev`](https://developers.cloudflare.com/pages/platform/known-issues/#enable-access-on-your-pagesdev-domain)
- [Inicio de sesión de Cloudflare Access con PIN](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/one-time-pin/)
- [Políticas de Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)
