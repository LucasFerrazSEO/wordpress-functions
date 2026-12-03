[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# wordpress-functions

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Una colección de funciones PHP para pegar en el `functions.php` de un tema
de WordPress (o en un plugin de funcionalidades, si prefieres no editar el
tema directamente). Cubre rendimiento, SEO técnico, seguridad del inicio de
sesión y optimización de imágenes, sin un plugin extra para cada tarea.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

## De un vistazo

| | |
|---|---|
| Qué es | Colección de funciones PHP para el `functions.php` de un tema de WordPress |
| Para quién es | Quienes mantienen un tema, tema hijo o plugin de funcionalidades en WordPress |
| Problema que resuelve | Tareas de rendimiento, SEO técnico, seguridad del inicio de sesión y optimización de imágenes que de otro modo pedirían un plugin extra para cada una |
| Qué incluye | Funciones independientes (desactivar XML-RPC, emoji y Heartbeat, limpiar el `<head>`, slug limpio, conteo de palabras), reCAPTCHA v3 en la pantalla de inicio de sesión, versión WEBP automática de las imágenes subidas |
| Requisitos | Un tema o tema hijo de WordPress, y claves de reCAPTCHA v3 en `wp-config.php` para el archivo de inicio de sesión |
| Limitaciones | Funciones entregadas tal cual, para adaptar a tu proyecto, sin pantalla de ajustes ni actualizaciones automáticas |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | Cite this repository (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Archivos](#archivos)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Archivos

- **`functions.php`**: un conjunto de funciones independientes (desactivar
  XML-RPC, desactivar los emoji, quitar Heartbeat, limpiar el `<head>`,
  generar un slug limpio, contar las palabras de una entrada, entre otras).
  Cada bloque tiene un comentario que explica lo que hace. Copia solo los
  bloques que tengan sentido para tu proyecto; no hace falta pegar el
  archivo completo. La función `word_count()` ejecuta `strip_tags()` antes
  de contar, así que una etiqueta HTML del contenido no se cuenta como
  palabra.
- **`recaptcha-v3-wp-login.php`**: añade reCAPTCHA v3 a la pantalla de
  inicio de sesión de WordPress sin plugin.
- **`image-optimization.php`**: crea automáticamente una versión WEBP de
  cada imagen JPG y PNG subida a la biblioteca de medios (crédito a Rafael
  Oliveira por la lógica original). También permite subir SVG y WEBP y
  define `ALLOW_UNFILTERED_UPLOADS`, así que revisa esa parte antes de
  usarlo.

## Uso

1. Copia el contenido del archivo que quieras.
2. Pégalo en el `functions.php` de tu tema (o del tema hijo). Nunca lo
   pegues en el tema padre de un tema de terceros, para que el cambio
   sobreviva a las actualizaciones.
3. Para `recaptcha-v3-wp-login.php`, define las dos constantes en
   `wp-config.php` **antes** de pegar la función (ver la sección de abajo).
4. Prueba en un sitio de staging antes de pasar a producción. Algunas
   funciones (quitar jQuery, quitar Heartbeat) pueden romper plugins que
   dependen de ellas.

### Configurar reCAPTCHA v3

El archivo no contiene ninguna clave. Es a propósito, para que no se filtre
ninguna credencial si el tema se guarda en un repositorio público. Añade
esto a `wp-config.php`, antes de la línea
`/* That's all, stop editing! */`:

```php
define('RECAPTCHA_SITE_KEY', 'sua-site-key-aqui');
define('RECAPTCHA_SECRET_KEY', 'sua-secret-key-aqui');
```

Las claves se crean en
[google.com/recaptcha/admin](https://www.google.com/recaptcha/admin),
eligiendo reCAPTCHA v3.

Los mensajes de error de inicio de sesión de este archivo están en
portugués de Brasil.

## Preguntas frecuentes

**¿Tengo que pegar el `functions.php` completo?**
No. Es una colección de funciones independientes; usa solo los bloques que
tengan sentido para tu sitio.

**¿Funciona con cualquier tema?**
Las funciones usan hooks estándar de WordPress (`add_action`,
`add_filter`), así que funcionan con cualquier tema bien construido.
Algunas (quitar el CSS y el JS propios de Jetpack, por ejemplo) solo tienen
efecto si el plugin correspondiente está instalado.

**¿Es seguro quitar jQuery, Heartbeat y los emoji de WordPress?**
En la mayoría de los sitios sí, pero prueba antes: algunos plugins de
terceros dependen del jQuery global o de la API Heartbeat para funcionar
correctamente.

## Limitaciones

Funciones ofrecidas tal cual, para adaptar a tu proyecto. No es un plugin
con pantalla de configuración ni actualizaciones automáticas.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [Plugin de SEO no WordPress basta para aparecer?](https://lucasferrazseo.com/blog/sites-para-empresas/seo-wordpress/) (artículo del blog de Lucas Ferraz SEO): qué completa un plugin de SEO en WordPress y qué no decide.
- [Como medir a velocidade do site e decidir se vale corrigir](https://lucasferrazseo.com/blog/sites-para-empresas/velocidade-do-site/) (artículo del blog de Lucas Ferraz SEO): cómo medir la velocidad del sitio con datos reales de Google y los umbrales de LCP, INP y CLS.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [wordpress-security-tips](https://github.com/LucasFerrazSEO/wordpress-security-tips): Fragmentos de código para proteger un sitio WordPress: reglas de .htaccess, functions.php y reglas de WAF de Cloudflare, sin plugin.
- [facilitated-routines-wordpress-plugin](https://github.com/LucasFerrazSEO/facilitated-routines-wordpress-plugin): Plugin de WordPress que automatiza tareas repetitivas.
- [privacy-policy-disclaimer-without-wordpress-plugin](https://github.com/LucasFerrazSEO/privacy-policy-disclaimer-without-wordpress-plugin): Aviso de privacidad y cookies para WordPress sin plugin.
- [structured-data-json-ld](https://github.com/LucasFerrazSEO/structured-data-json-ld): Plantillas de JSON-LD organizadas por tipo de sitio y de página, cada una con un @graph completo.
- [website-seo-geo-checklists](https://github.com/LucasFerrazSEO/website-seo-geo-checklists): 20 checklists verificables (307 ítems) para crear y mantener sitios web, cada ítem enlazado a la documentación primaria.

## Cómo contribuir

Los informes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/wordpress-functions/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Ver [LICENSE](LICENSE).
