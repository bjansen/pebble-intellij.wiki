| | Pebble | Nunjucks | Twig |
|-|--------|----------|------|
| extension | *.peb | *.njk | *.twig |
| comments | {# foo #} | {# foo #} | {# foo #} |
| print variable | {{ foo }} | {{ foo }} |  {{ foo }} |
| filters | {{ foo \| length }} | {{ foo \| length }} | {{ foo \| length }} |
| tags | {% tagName ... %}| {% tagName ... %}| {% tagName ... %} |
| function calls | {{ foo(1, 2, 3) }} | {{ foo(1, 2, 3) }} | {{ foo(1, 2, 3) }} |
| loops | {% for foo in fooList %}<br/>...<br/>{% else %}<br/>...<br/>{% endfor%} | {% for foo in fooList %}<br/>...<br/>{% else %}<br/>...<br/>{% endfor%} | {% for foo in fooList %}<br/>...<br/>{% else %}<br/>...<br/>{% endfor%} |
| conditions | if/elseif/else/endif tags | if/(elseif\|elif)/else/endif tags | if/elseif/else/endif tags |
| blocks | block/endblock tags | block/endblock tags | block/endblock tags |
| inheritance | {% extends stringExpr %} | {% extends stringExpr %} | {% extends stringExpr %} |