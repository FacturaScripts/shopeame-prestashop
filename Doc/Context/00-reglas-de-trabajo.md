# 0. Reglas de trabajo

## 0.1 Documentación oficial

Cada tarea se contrasta antes con la documentación oficial de PrestaShop (https://devdocs.prestashop-project.org), no
con la memoria: creación de módulos, buenas prácticas, hooks, traducciones, webservice y la lista de comprobación de la
validación técnica de Addons, que el módulo mantiene como buenas prácticas aunque no se publique allí (solo existe en
la sección 1.7: `modules/sell/techvalidation-checklist`). Si la
documentación no aclara algo, se mira el código de PrestaShop de la instalación local (`/Applications/ServBay/www/prestashop`)
o de un módulo oficial que haga lo mismo.

## 0.2 Convenciones del código

- Todo lo global lleva el prefijo del módulo: claves de configuración `SHOPEAME_*`, clases fuera de un espacio de
  nombres `Shopeame*`, clases CSS `shopeame-*`, rutas `shopeame_*`. Las clases de `src/` van en el espacio de nombres
  `PrestaShop\Module\Shopeame` y se cargan con el autoload de Composer (`vendor/`, generado por `build.sh`).
- Cada archivo PHP empieza con la cabecera de la licencia AFL-3.0 y con `if (!defined('_PS_VERSION_')) { exit; }`
  (salvo los `index.php`, que redirigen a la carpeta superior). Los JS, CSS y Twig llevan la misma cabecera (el
  Validator la exige al menos en los JS). Cada carpeta tiene su `index.php` y la raíz, un `.htaccess` que impide
  listarla y abrir sus PHP directamente.
- El código de `src/` no usa `Context`: el Validator lo marca como error. Los servicios se inyectan desde
  `config/services.yml` (como el traductor en `ConfigFormManager`) o como argumentos de la acción con
  `#[Autowire(service: ...)]`, y el contexto de la tienda sale de `PrestaShopAdminController::getShopContext()`.
  `shopeame.php` y `controllers/front/` siguen usando el contexto heredado (`$this->context`), que es lo normal ahí.
- Nada de `serialize()`, `eval()`, código de depuración (`var_dump`, `dump`, `console.log`) ni código comentado.
- Las peticiones salen con el `HttpClient` de Symfony y nunca desactivan la verificación TLS.
- Comentarios y Docblocks en español; los textos visibles, en inglés y traducibles (ver 0.3).
- Los PHP siguen el estándar de código de PrestaShop (`prestashop/php-dev-tools`: php-cs-fixer con `@Symfony` y unos
  ajustes). Es lo que el Validator cuenta en la sección «Standards». Se nota en: clases globales con barra inicial (`\Configuration`, `\Throwable`) dentro de un espacio de nombres en lugar de con
  `use`, una línea en blanco antes de `return`, `if` o `try` que no abren el bloque, una línea en blanco entre la
  descripción del Docblock y sus `@param`, descripciones de `@param`/`@return` sin punto final (php-cs-fixer pone la
  primera letra en minúscula) y coma final en los argumentos de varias líneas. Cómo pasarlo: ver la
  [página de desarrollo](../Dev/como-desarrollar-y-publicar-shopeame-para-prestashop.md).
- **Excepción**: la regla `blank_line_after_opening_tag` (línea en blanco tras `<?php`) se desactiva. La comprobación
  de licencias del Validator exige la cabecera justo después de `<?php` («There must be no blank lines before the
  file comment»), igual que en los módulos oficiales (`ps_mbo`, `blockwishlist`, `gsitemap`).

## 0.3 Textos y traducciones

- Toda cadena visible usa el sistema de traducciones nuevo con el dominio `Modules.Shopeame.Admin` en el back-office
  y `Modules.Shopeame.Shop` en el front-office (Mi cuenta), las convenciones de los módulos nativos:
  `$this->trans('Text', [], 'Modules.Shopeame.Admin')` en el módulo, en los controladores y en `InvoiceService`,
  `|trans` en Twig con `{% trans_default_domain 'Modules.Shopeame.Admin' %}` y `{l s='Text' d='Modules.Shopeame.Shop'}`
  en las plantillas Smarty de los hooks. Los textos de `views/js/invoices.js` llegan traducidos desde PHP con
  `Media::addJsDef()`.
- La traducción al español va en `translations/es-ES/ModulesShopeameAdmin.es-ES.xlf` y
  `ModulesShopeameShop.es-ES.xlf`; el `id` de cada `trans-unit` es
  el `md5` del texto en inglés. Al añadir o cambiar un texto, se añade o cambia su entrada en el XLIFF y se vacía
  `var/cache/` para verla. PrestaShop muestra el texto en inglés si falta la traducción.
- Los mensajes de `PrestaShopLogger` van en inglés y empiezan por `Shopeame: `.

## 0.4 Versiones

La primera versión publicada es la 1.0.0 (ver [decisión 0004](Decisiones/0004-primera-version-publica-1-0-0.md)).
El módulo es compatible con PrestaShop 9.0 o superior y PHP 8.1 o superior (`ps_versions_compliancy` y
`composer.json`; ver [decisión 0005](Decisiones/0005-solo-prestashop-9.md)).
Una versión nueva cambia `$this->version` en `shopeame.php` (siempre tres números). Si registra hooks nuevos, cambia
pestañas, migra configuración o cambia los permisos de la clave del webservice, lleva su
`upgrade/upgrade-X.Y.Z.php`, que PrestaShop ejecuta una vez cuando la versión instalada es menor. Para aplicarlo en
local: `php bin/console prestashop:module upgrade shopeame`. La versión se publica con la acción **Crear Release**,
que adjunta el `info.json` con el que las tiendas ven la actualización (ver
[4. Distribución y actualizaciones](04-distribucion-y-actualizaciones.md)).

## 0.5 Entorno local

- `~/Trabajos/deploy.sh` copia el repositorio a `/Applications/ServBay/www/prestashop/modules/shopeame`
  (https://ps.localhost) con las mismas exclusiones que el zip (`.distignore` y archivos ocultos) y vacía
  `var/cache/`. `vendor/` no está en git: si falta, `composer dump-autoload -o --no-dev` en el repositorio.
- El navegador integrado de Claude Code solo abre dominios locales como `ps.localhost`. Si la tienda local usa otro
  dominio, para probar con él hay que cambiar temporalmente el dominio de la tienda a `ps.localhost` (tabla
  `shop_url` y `PS_SHOP_DOMAIN`/`PS_SHOP_DOMAIN_SSL`) y devolverlo al terminar.
- Para probar contra ShopeameServer local se crea `config/defines_custom.inc.php` con
  `define('SHOPEAME_SERVER_URL', 'https://shopea.localhost');`. El certificado de ServBay se acepta sin desactivar la
  verificación TLS, en los dos sentidos. Al terminar se desvincula la tienda y se restaura el archivo: si no, la
  tienda local enviaría sus pedidos a shopea.me con credenciales de pruebas.

## 0.6 Antes de dar un cambio por terminado

1. `php -l` de los archivos tocados y el estándar de PrestaShop sin nada que corregir (ver 0.2).
2. Probar con el modo debug activado (`_PS_MODE_DEV_` en `config/defines.inc.php`): cualquier aviso de PHP es un
   error que corregir (los revisores de Addons lo rechazaban). En `var/logs/dev-*.log` no debe aparecer nada de
   `modules/shopeame`.
3. Si el cambio toca la vinculación o los pedidos, la prueba de extremo a extremo contra shopea.localhost en los dos
   sentidos (desde PrestaShop con el UUID y el token del ERP, y desde la pantalla «conectar tienda» de shopea con la
   URL y la clave del webservice), más desvincular, borrar datos y desinstalar.
4. Si el cambio toca las actualizaciones, la prueba con una versión mayor servida en local: `info.json` y
   `shopeame.zip` en una carpeta de una web local y `define('SHOPEAME_UPDATE_INFO_URL', '<url del info.json>');` en
   `config/defines_custom.inc.php` (ver la
   [página de desarrollo](../Dev/como-desarrollar-y-publicar-shopeame-para-prestashop.md)). Al terminar se quita la
   constante, se vuelve a copiar el módulo del repositorio, se devuelve la versión de la tabla `module` y se borran
   `SHOPEAME_UPDATE_INFO` y `SHOPEAME_UPDATE_CHECKED`.
5. Opcional: pasar el zip de `build.sh` por el Validator de PrestaShop (https://validator.prestashop.com).
6. Actualizar `Doc/Context`, las páginas de usuario y de eventos afectadas (están en el plugin Shopeame de
   FacturaScripts: `facturascripts/Plugins/Shopeame/Doc/User` y `Doc/Dev`) y el XLIFF si cambian textos.
