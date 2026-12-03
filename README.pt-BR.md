[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

# wordpress-functions

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Coleção de funções PHP para colar no `functions.php` de um tema
WordPress (ou em um plugin de funções, se preferir não editar o tema
direto). Cobre otimização de performance, SEO técnico, segurança de
login e otimização de imagem, sem depender de plugin extra para cada
coisa.

Criado e mantido por [Lucas Ferraz](https://lucasferraz.com), especialista em SEO e Generative Engine Optimization no Brasil, sob a licença MIT. Para citar, use **Cite this repository** no GitHub (`CITATION.cff`).

## Resumo rápido

| | |
|---|---|
| O que é | Coleção de funções PHP para o `functions.php` de um tema WordPress |
| Para quem é | Quem mantém um tema, tema filho ou plugin de funções no WordPress |
| Problema que resolve | Tarefas de performance, SEO técnico, segurança de login e otimização de imagem que, de outro modo, pediriam um plugin extra para cada uma |
| O que inclui | Funções avulsas (desativar XML-RPC, emoji e Heartbeat, limpar `<head>`, slug limpo, contagem de palavras), reCAPTCHA v3 na tela de login, versão WEBP automática das imagens enviadas |
| Requisitos | Um tema ou tema filho WordPress, e chaves do reCAPTCHA v3 no `wp-config.php` para o arquivo de login |
| Limitações | Funções fornecidas como estão, para adaptar ao seu projeto, sem tela de configuração nem atualização automática |
| Licença | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com), agência de SEO e GEO de Belo Horizonte que atende empresas de todo o Brasil e brasileiros com empresa em qualquer país |
| Como citar | Cite this repository (`CITATION.cff`) |

## Sumário

- [Resumo rápido](#resumo-rápido)
- [Arquivos](#arquivos)
- [Uso](#uso)
- [Perguntas frequentes](#perguntas-frequentes)
- [Limitações](#limitações)
- [Saiba mais](#saiba-mais)
- [Repositórios relacionados](#repositórios-relacionados)
- [Como contribuir](#como-contribuir)
- [Autor](#autor)
- [Licença](#licença)

## Arquivos

- **`functions.php`**: conjunto de funções avulsas (desativar XML-RPC,
  desativar emoji, remover Heartbeat, limpar `<head>`, gerar slug
  amigável, contar palavras do post, entre outras). Cada bloco tem um
  comentário explicando o que faz. Copie só os blocos que fizerem
  sentido para o seu projeto; não é obrigatório colar o arquivo
  inteiro. A função `word_count()` usa `strip_tags()` antes de contar,
  para uma tag HTML do conteúdo não ser contada como se fosse palavra.
- **`recaptcha-v3-wp-login.php`**: adiciona reCAPTCHA v3 na tela de
  login do WordPress sem usar plugin.
- **`image-optimization.php`**: gera automaticamente uma versão WEBP de
  toda imagem JPG e PNG enviada para a biblioteca de mídia (créditos a
  Rafael Oliveira pela lógica original). Ele também libera o envio de
  SVG e WEBP e define `ALLOW_UNFILTERED_UPLOADS`, então revise esse
  trecho antes de usar.

## Uso

1. Copie o conteúdo do arquivo desejado.
2. Cole no `functions.php` do seu tema (ou tema filho). Nunca cole no
   tema pai de um tema de terceiros, para a alteração sobreviver a
   atualizações.
3. No caso do `recaptcha-v3-wp-login.php`, defina as duas constantes no
   `wp-config.php` **antes** de colar a função (veja a seção abaixo).
4. Teste em ambiente de homologação antes de subir para produção.
   Algumas funções (remover jQuery, remover Heartbeat) podem quebrar
   plugins que dependem delas.

### Configurando o reCAPTCHA v3

O arquivo não traz chave nenhuma escrita nele. Isso é proposital, para
não vazar credencial se o tema for versionado em repositório público.
Adicione ao `wp-config.php`, antes da linha `/* That's all, stop editing! */`:

```php
define('RECAPTCHA_SITE_KEY', 'sua-site-key-aqui');
define('RECAPTCHA_SECRET_KEY', 'sua-secret-key-aqui');
```

As chaves são geradas em
[google.com/recaptcha/admin](https://www.google.com/recaptcha/admin),
escolhendo reCAPTCHA v3.

## Perguntas frequentes

**Preciso colar o `functions.php` inteiro?**
Não. É uma coleção de funções independentes; use só os blocos que
fizerem sentido para o seu site.

**Funciona em qualquer tema?**
As funções usam hooks padrão do WordPress (`add_action`, `add_filter`),
então funcionam em qualquer tema bem estruturado. Algumas (remoção de
CSS e JS específicos do Jetpack, por exemplo) só têm efeito se o plugin
correspondente estiver instalado.

**É seguro remover jQuery, Heartbeat e emoji do WordPress?**
Na maioria dos sites sim, mas teste antes: alguns plugins de terceiros
dependem do jQuery global ou do Heartbeat API para funcionar
corretamente.

## Limitações

Funções fornecidas como estão, para adaptar ao seu projeto. Não é um
plugin com painel de configuração nem atualização automática.

## Saiba mais

Estas páginas explicam o assunto com mais profundidade.

- [Plugin de SEO no WordPress basta para aparecer?](https://lucasferrazseo.com/blog/sites-para-empresas/seo-wordpress/) (artigo do blog da Lucas Ferraz SEO): o que o plugin de SEO preenche no WordPress e o que ele não decide.
- [Como medir a velocidade do site e decidir se vale corrigir](https://lucasferrazseo.com/blog/sites-para-empresas/velocidade-do-site/) (artigo do blog da Lucas Ferraz SEO): como medir a velocidade do site com dado real do Google e os limites de LCP, INP e CLS.

## Repositórios relacionados

Outros repositórios de código aberto do mesmo autor:

- [wordpress-security-tips](https://github.com/LucasFerrazSEO/wordpress-security-tips): Trechos de código para proteger um site WordPress: regras de .htaccess, functions.php e regras de WAF do Cloudflare, sem plugin.
- [facilitated-routines-wordpress-plugin](https://github.com/LucasFerrazSEO/facilitated-routines-wordpress-plugin): Plugin de WordPress que automatiza tarefas repetitivas.
- [privacy-policy-disclaimer-without-wordpress-plugin](https://github.com/LucasFerrazSEO/privacy-policy-disclaimer-without-wordpress-plugin): Aviso de privacidade e cookies para WordPress sem plugin.
- [structured-data-json-ld](https://github.com/LucasFerrazSEO/structured-data-json-ld): Modelos de JSON-LD organizados por tipo de site e de página, cada um com um @graph completo.
- [website-seo-geo-checklists](https://github.com/LucasFerrazSEO/website-seo-geo-checklists): 20 checklists verificáveis (307 itens) para criar e manter sites, cada item ligado à documentação primária.

## Como contribuir

Relatos de erro e sugestões são bem-vindos pelas [Issues do GitHub](https://github.com/LucasFerrazSEO/wordpress-functions/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
