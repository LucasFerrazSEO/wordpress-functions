**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

# wordpress-functions

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A collection of PHP functions to paste into a WordPress theme's
`functions.php` (or into a functionality plugin, if you would rather
not edit the theme directly). It covers performance, technical SEO,
login security and image optimization, without an extra plugin for
each task.

Created and maintained by [Lucas Ferraz](https://lucasferraz.com), SEO and Generative Engine Optimization specialist in Brazil, under the MIT license. To cite it, use **Cite this repository** on GitHub (`CITATION.cff`).

## At a glance

| | |
|---|---|
| What it is | Collection of PHP functions for a WordPress theme's `functions.php` |
| Who it is for | People who maintain a WordPress theme, child theme or functionality plugin |
| Problem it solves | Performance, technical SEO, login security and image optimization tasks that would otherwise need one extra plugin each |
| What it includes | Standalone functions (disable XML-RPC, emoji and Heartbeat, clean up `<head>`, clean slug, word count), reCAPTCHA v3 on the login screen, automatic WEBP version of uploaded images |
| Requirements | A WordPress theme or child theme, and reCAPTCHA v3 keys in `wp-config.php` for the login file |
| Limitations | Functions provided as is, to adapt to your project, with no settings screen or automatic updates |
| License | MIT |
| Author | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), founder of [Lucas Ferraz SEO](https://lucasferrazseo.com), an SEO and GEO agency based in Belo Horizonte, Brazil, that serves companies across Brazil and Brazilians with a business in any country |
| How to cite | Cite this repository (`CITATION.cff`) |

## Contents

- [At a glance](#at-a-glance)
- [Files](#files)
- [Usage](#usage)
- [FAQ](#faq)
- [Limitations](#limitations)
- [Learn more](#learn-more)
- [Related repositories](#related-repositories)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## Files

- **`functions.php`**: a set of standalone functions (disable XML-RPC,
  disable emoji, remove Heartbeat, clean up `<head>`, build a clean
  slug, count the words in a post, among others). Each block has a
  comment explaining what it does. Copy only the blocks that make sense
  for your project; you do not have to paste the whole file. The
  `word_count()` function runs `strip_tags()` before counting, so an
  HTML tag in the content is not counted as a word.
- **`recaptcha-v3-wp-login.php`**: adds reCAPTCHA v3 to the WordPress
  login screen without a plugin.
- **`image-optimization.php`**: automatically creates a WEBP version of
  every JPG and PNG image uploaded to the media library (credit to
  Rafael Oliveira for the original logic). It also allows SVG and WEBP
  uploads and defines `ALLOW_UNFILTERED_UPLOADS`, so review that part
  before using it.

## Usage

1. Copy the contents of the file you want.
2. Paste it into your theme's (or child theme's) `functions.php`.
   Never paste it into the parent of a third-party theme, so the change
   survives updates.
3. For `recaptcha-v3-wp-login.php`, define the two constants in
   `wp-config.php` **before** pasting the function (see the section
   below).
4. Test on a staging site before going to production. Some functions
   (removing jQuery, removing Heartbeat) can break plugins that depend
   on them.

### Setting up reCAPTCHA v3

The file does not contain any key. This is on purpose, so no
credential leaks if the theme is kept in a public repository. Add this
to `wp-config.php`, before the `/* That's all, stop editing! */` line:

```php
define('RECAPTCHA_SITE_KEY', 'sua-site-key-aqui');
define('RECAPTCHA_SECRET_KEY', 'sua-secret-key-aqui');
```

Keys are created at
[google.com/recaptcha/admin](https://www.google.com/recaptcha/admin),
choosing reCAPTCHA v3.

The login error messages in this file are in Brazilian Portuguese.

## FAQ

**Do I have to paste the whole `functions.php`?**
No. It is a collection of independent functions; use only the blocks
that make sense for your site.

**Does it work with any theme?**
The functions use standard WordPress hooks (`add_action`,
`add_filter`), so they work with any well-built theme. Some of them
(removing Jetpack-specific CSS and JS, for example) only have an effect
if the matching plugin is installed.

**Is it safe to remove jQuery, Heartbeat and emoji from WordPress?**
On most sites yes, but test first: some third-party plugins depend on
the global jQuery or on the Heartbeat API to work correctly.

## Limitations

Functions provided as is, to adapt to your project. This is not a
plugin with a settings screen or automatic updates.

## Learn more

These pages explain the subject in more depth. They are written in Brazilian Portuguese.

- [Plugin de SEO no WordPress basta para aparecer?](https://lucasferrazseo.com/blog/sites-para-empresas/seo-wordpress/) (article on the Lucas Ferraz SEO blog): what an SEO plugin fills in on WordPress and what it does not decide.
- [Como medir a velocidade do site e decidir se vale corrigir](https://lucasferrazseo.com/blog/sites-para-empresas/velocidade-do-site/) (article on the Lucas Ferraz SEO blog): how to measure site speed with real Google data and the LCP, INP and CLS thresholds.

## Related repositories

Other open source repositories by the same author:

- [wordpress-security-tips](https://github.com/LucasFerrazSEO/wordpress-security-tips): Code snippets to harden a WordPress site: .htaccess rules, functions.php and Cloudflare WAF rules, no plugin.
- [facilitated-routines-wordpress-plugin](https://github.com/LucasFerrazSEO/facilitated-routines-wordpress-plugin): WordPress plugin that automates repetitive tasks.
- [privacy-policy-disclaimer-without-wordpress-plugin](https://github.com/LucasFerrazSEO/privacy-policy-disclaimer-without-wordpress-plugin): Privacy and cookie notice for WordPress without a plugin.
- [structured-data-json-ld](https://github.com/LucasFerrazSEO/structured-data-json-ld): JSON-LD templates organized by type of website and page, each a complete @graph.
- [website-seo-geo-checklists](https://github.com/LucasFerrazSEO/website-seo-geo-checklists): 20 verifiable checklists (307 items) for building and running websites, each item linked to primary documentation.

## Contributing

Bug reports and suggestions are welcome through [GitHub Issues](https://github.com/LucasFerrazSEO/wordpress-functions/issues).

## Author

[Lucas Ferraz](https://lucasferraz.com) is an SEO, website development and Generative Engine Optimization specialist and the founder of [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## License

MIT. See [LICENSE](LICENSE).
