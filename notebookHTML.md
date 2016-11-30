La page NoteBook.Html est le corps du [[notebooks]].

`{% extends "page.html" %}`

`{% block stylesheet %}`

`{% if mathjax_url %}`
`<script type="text/javascript" src="{{mathjax_url}}?config=TeX-AMS_HTML-full,Safe&delayStartupUntil=configured" charset="utf-8"></script>`
`{% endif %}`
`<script type="text/javascript">`
`// MathJax disabled, set as null to distingish from missing MathJax,`
`// where it will be undefined, and should prompt a dialog later.`
`window.mathjax_url = "{{mathjax_url}}";`
`</script>`

`<link rel="stylesheet" href="{{ static_url("components/bootstrap-tour/build/css/bootstrap-tour.min.css") }}" type="text/css" />`
`<link rel="stylesheet" href="{{ static_url("components/codemirror/lib/codemirror.css") }}">`

`{{super()}}`

`<link rel="stylesheet" href="{{ static_url("notebook/css/override.css") }}" type="text/css" />`
`<link rel="stylesheet" href="" id='kernel-css' type="text/css" />`

`{% endblock %}`

`{% block bodyclasses %}notebook_app {{super()}}{% endblock %}`

`{% block params %}`

`{{super()}}`
`data-base-url="{{base_url | urlencode}}"`
`data-ws-url="{{ws_url | urlencode}}"`
`data-notebook-name="{{notebook_name | urlencode}}"`
`data-notebook-path="{{notebook_path | urlencode}}"`

`{% endblock %}`

C'est ici que vous pouvez modifier toute l'architecture du [[notebooks]]
