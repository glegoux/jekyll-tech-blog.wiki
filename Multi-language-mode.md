The multi-language mode is implemented "Google Translate's Website Translator" button. 

<p align="center">
  <img width="50" height="50" src="https://user-images.githubusercontent.com/8628543/80845400-5f519d80-8c09-11ea-81d5-7d43f18b9d08.png" alt="google translate logo">
</p>

You can configure one unique **original language** for your whole blog content, and **others available languages** for the translations. See the [available language codes](https://github.com/glegoux/glegoux.github.io/blob/master/_includes/google-translate.html) in `LANGUAGES` variables, and the [language configuration](https://github.com/glegoux/glegoux.github.io/blob/master/_data/config.yml) in `lang` section.

A selection button allows to your visitors to choose its language and. See [lang macro](https://github.com/glegoux/glegoux.github.io/blob/master/_includes/lang.html). The macro is put in the [header](https://github.com/glegoux/glegoux.github.io/blob/master/_includes/header.html) and the [footer](https://github.com/glegoux/glegoux.github.io/blob/master/_includes/footer.html) with `{% include lang.html %}`.

<p align="center">
<img width="150" alt="multi-language menu" src="https://user-images.githubusercontent.com/8628543/80845071-78a61a00-8c08-11ea-966c-6f8da0d432b5.png">
</p>

When the translation is done, a **header text** at the top of the page. If the visitor browser is in another language than your original language and that you have configured this other language as available, **automatically the translation is done in this other language**; else no one translation is done, and page remains in your original chosen language.

<p align="center">
<img width="100%" src="https://user-images.githubusercontent.com/8628543/80845579-ebfc5b80-8c09-11ea-9091-f5a00034560d.png" alt="header text">
</p>

See it in the [default layout](https://github.com/glegoux/glegoux.github.io/blob/master/_layouts/default.html) with the `id="original-lang"` HTML element.

When a visitor choose a language, its preference is stored in local storage. This preference is conserved for other web browsings and visited web pages. 

The **translation** is done **on the fly**. The pros are to write only one article in your original language not need to write it each language or to store local translation files, but the cons is that the web search engine don't index your website in these other languages and the translation can be more approximate. 

Of course, **image, video or presentation in pdf containing text will be not translated** but `title` and `alt` HTML attributes could be translated.

If you **don't want translate something** add the CSS class `notranslate` on the related HTML element (`img, div, span ...`).

If you don't want use the multi-language mode, delete the related resources (quoted above).

/!\ The Google team does no more maintain the "Google Translate's Website Translator" button, see [here](https://translate.google.com/intl/en/about/website/). But it does not affect existing use of the Website Translator.