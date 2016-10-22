# Multilingual support

## Overview

## Languages

* table cms_languages

## Create page 

Page:
* check "Translated" checkbox for the page
* URL: use special symbol `:lang` in URL
```
:lang - for home page
:lang/about - for about page
product/:id/description-:lang - product description page
```

* Edit metadata for each language
* specify template

Template:
* there 

## Links

* make link 

```
site_page_path('about')
```

depending on the current language it will make URL like '/en/about' or '/ru/about'
