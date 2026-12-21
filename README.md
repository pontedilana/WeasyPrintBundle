# WeasyPrintBundle
[PhpWeasyPrint](https://github.com/pontedilana/php-weasyprint) is a PHP wrapper for [WeasyPrint](https://weasyprint.org/) PDF generator.
It allows you to generate PDF files from HTML string or URL.

The WeasyPrintBundle provides a simple integration for your Symfony project.

This bundle is massively inspired by [KnpLabs/KnpSnappyBundle](https://github.com/KnpLabs/KnpSnappyBundle), of which it aims to be a one-to-one substitute

## Installation

With [composer](https://getcomposer.org), require:

`composer require pontedilana/weasyprint-bundle`

Then enable it in your kernel (a flex recipe is coming soon):

```php
// config/bundles.php
<?php

return [
    //...
    Pontedilana\WeasyprintBundle\WeasyprintBundle::class => ['all' => true],
    //...
];
```

## Configuration
If you need to change the binaries, change the instance options or even disable one or both services, you can do it through the configuration.

```yaml
# config/packages/weasyprint.yaml
weasyprint:
    pdf:
        enabled:    true
        binary:     /usr/local/bin/weasyprint
        options:    []
```

Write each option value with the type php-weasyprint expects, or the service fails when it is created:
flags such as `presentational_hints` or `optimize_images` take `true` or `false` (not `'true'`),
`dpi`, `jpeg_quality` and `timeout` an integer, `stylesheet` and `attachment` a string or a list of strings,
every other option a string. `null` turns an option off.

```yaml
# config/packages/weasyprint.yaml
weasyprint:
    pdf:
        options:
            presentational_hints: true
            media_type: print
            dpi: 300
            stylesheet: ['%kernel.project_dir%/assets/pdf.css']
```

> **Note:** prefer an **absolute path** for `binary` (e.g. `/usr/local/bin/weasyprint`).
> Since php-weasyprint 2.5.1 the binary is verified with `is_executable()` before being
> run, and a bare command name like `weasyprint` is not resolved against the `PATH`.
> If you do leave a bare name, the bundle resolves it through the `PATH` for you (via
> Symfony's `ExecutableFinder`), but an absolute path is faster and unambiguous.

If you want to change temporary folder which is ```sys_get_temp_dir()``` by default, you can use

```yaml
# config/packages/weasyprint.yaml
weasyprint:
    temporary_folder: "%kernel.cache_dir%/weasyprint"
```

You can also configure the timeout used by the generators with `process_timeout`:

```yaml
# config/packages/weasyprint.yaml
weasyprint:
    process_timeout: 20 # In seconds
```

Set it to `false` to disable the timeout entirely (useful when WeasyPrint runs inside a worker or queue that already manages timeouts):

```yaml
# config/packages/weasyprint.yaml
weasyprint:
    process_timeout: false
```

With php-weasyprint 3.0, `process_timeout` limits only the WeasyPrint process. The time WeasyPrint allows for each HTTP request it makes (stylesheets, images, attachments) is the `timeout` option, 10 seconds by default:

```yaml
# config/packages/weasyprint.yaml
weasyprint:
    process_timeout: 120
    pdf:
        options:
            timeout: 30
```

With php-weasyprint 2.x, `process_timeout` sets both limits.

To restrict the URL schemes allowed in options that accept URLs (a defense against SSRF and local file disclosure), use `allowed_schemes`. When omitted, php-weasyprint applies its own default (`['http', 'https']`).

```yaml
# config/packages/weasyprint.yaml
weasyprint:
    pdf:
        allowed_schemes: ['http', 'https', 'file']
```

### Environment variables

Most configuration values accept [environment variables](https://symfony.com/doc/current/configuration/env_var_processors.html):

```yaml
# config/packages/weasyprint.yaml
weasyprint:
    temporary_folder: '%env(WEASYPRINT_TMP_DIR)%'
    pdf:
        binary: '%env(WEASYPRINT_BINARY)%'
        options:
            media-type: '%env(WEASYPRINT_MEDIA_TYPE)%'
        env:
            LANG: '%env(WEASYPRINT_LANG)%'
        allowed_schemes: ['%env(WEASYPRINT_SCHEME)%']
```

Some limits apply:

- `pdf.binary`: when the value is a single variable, a bare command name in it (e.g. `weasyprint`) is resolved against the `PATH` when the service is created. When the variable is combined with other text (e.g. `%env(WEASYPRINT_DIR)%/weasyprint`), the result must be an absolute path.
- `pdf.allowed_schemes`: use one variable per item. A single variable for the whole list (e.g. `%env(json:...)%`) is rejected.
- `pdf.options`: an environment variable is a string, so a flag needs the `bool` processor (e.g. `presentational_hints: '%env(bool:WEASYPRINT_HINTS)%'`). A plain `%env(...)%` value on a flag fails when the service is created.
- `process_timeout` does not accept environment variables: write the value directly.
- `pdf.enabled` does not accept environment variables: it decides whether the service is registered when the container is compiled, so a variable is ignored and the service is always registered.

## Usage

The bundle registers one service:

 - the `weasyprint.pdf` service allows you to generate pdf files.

### Generate a PDF document from a URL

```php
// @var Pontedilana\PhpWeasyPrint\Pdf
$weasyprintPdf->generate('https://www.github.com', '/path/to/the/file.pdf');
```

### Generate a PDF document from a twig view

```php
// @var Pontedilana\PhpWeasyPrint\Pdf
$weasyprintPdf->generateFromHtml(
    $this->renderView(
        'frontend/product/pdf.html.twig',
        [
            'some'  => $vars,
        ]
    ),
    '/path/to/the/file.pdf'
);
```

### Render a PDF document as a response from a controller

```php
use Pontedilana\WeasyprintBundle\WeasyPrint\Response\PdfResponse;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;

class SomeController extends AbstractController
{
    public function pdf(Pontedilana\PhpWeasyPrint\Pdf $weasyprintPdf)
    {
        $html = $this->renderView(
            'frontend/product/pdf.html.twig',
            [
                'some'  => $vars,
            ]
        );

        return new PdfResponse(
            $weasyprintPdf->getOutputFromHtml($html),
            'file.pdf'
        );
    }
}
```

**Note:** Filenames with accented characters (e.g., `invoice_àèìòù.pdf`) are automatically supported. The bundle generates an ASCII-safe fallback for older browsers while preserving the original UTF-8 filename for modern browsers (following [RFC 6266](https://www.rfc-editor.org/rfc/rfc6266.html)).

### Render a PDF document with a relative url inside like CSS files or images

```php
use Pontedilana\WeasyprintBundle\WeasyPrint\Response\PdfResponse;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\Routing\Generator\UrlGeneratorInterface;

class SomeController extends AbstractController
{
    public function pdf(Pontedilana\PhpWeasyPrint\Pdf $weasyprintPdf)
    {
        $pageUrl = $this->generateUrl('homepage', [], UrlGeneratorInterface::ABSOLUTE_URL); // use an absolute URL!

        return new PdfResponse(
            $weasyprintPdf->getOutput($pageUrl),
            'file.pdf'
        );
    }
}
```

## Credits

WeasyPrintBundle and [PhpWeasyPrint](https://github.com/pontedilana/php-weasyprint) have been developed by [Pontedilana](https://www.pontedilana.it/).  
SnappyBundle has been developed by [KnpLabs](https://knplabs.com).
