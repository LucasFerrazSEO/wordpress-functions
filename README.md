# Wordpress-Functions

Coleção de funções PHP para colar no `functions.php` de um tema WordPress
(ou em um plugin de funções, se preferir não editar o tema direto).
Cobre otimização de performance, SEO técnico, segurança de login e
otimização de imagem — sem depender de plugin extra para cada coisa.

## Arquivos

- **`functions.php`** — conjunto de funções avulsas (remover XML-RPC,
  desativar emoji, remover Heartbeat, limpar `<head>`, gerar slug
  amigável, contar palavras do post, entre outras). Cada bloco tem um
  comentário explicando o que faz; copie só os blocos que fizerem
  sentido para o seu projeto, não é obrigatório colar o arquivo
  inteiro. A função `word_count()` usa `strip_tags()` antes de contar,
  para uma tag HTML do conteúdo não ser contada como se fosse palavra.
- **`recaptcha-v3-wp-login.php`** — adiciona reCAPTCHA v3 na tela de
  login do WordPress sem usar plugin.
- **`image-optimization.php`** — gera automaticamente uma versão WEBP de
  toda imagem enviada para a biblioteca de mídia (créditos a Rafael
  Oliveira pela lógica original).

## Como usar

1. Copie o conteúdo do arquivo desejado.
2. Cole no `functions.php` do seu tema (ou tema filho) — nunca no tema
   pai de um tema de terceiros, para a alteração sobreviver a
   atualizações.
3. No caso do `recaptcha-v3-wp-login.php`, defina as duas constantes no
   `wp-config.php` **antes** de colar a função (veja a seção abaixo).
4. Teste em ambiente de homologação antes de subir para produção —
   algumas funções (remover jQuery, remover Heartbeat) podem quebrar
   plugins que dependem delas.

### Configurando o reCAPTCHA v3

O arquivo não traz chave nenhuma escrita nele — isso é proposital, para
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
CSS/JS específico do Jetpack, por exemplo) só têm efeito se o plugin
correspondente estiver instalado.

**É seguro remover jQuery/Heartbeat/emoji do WordPress?**
Na maioria dos sites sim, mas teste antes: alguns plugins de terceiros
dependem do jQuery global ou do Heartbeat API para funcionar
corretamente.

## Limitações

Funções fornecidas como estão, para adaptar ao seu projeto — não é um
plugin com painel de configuração nem atualização automática.

## Autor

[Lucas Ferraz](https://lucasferraz.com) — especialista em SEO, criação de
sites e SEO para IA, fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com).

## Licença

MIT — ver [LICENSE](LICENSE).
