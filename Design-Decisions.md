# Design Decisions

## Pagination
Django has built-in utilities to help show paginated list. To show posts in our blog in pages, follow these steps:
```python
from django.core.paginator import Paginator
from django.shortcuts import render

# 1: create a paginator manager, we'll have 3 items per page
paginator = Paginator(post_queryset, 3)

# 2: get a page we want
page1 = paginator.page(1)

# 3: send the page to our template
return render(request, 'list.html', {'posts': page1})
```

In `list.html`, we display all posts and the paginator:
```twig
{% for post in posts %}
    <h2>{{ post.title }}</h2>
{% endfor %}

{% include "pagination.html" with page=posts %}
```

We put the paginator in a separate file called `pagination.html` so
we can reuse it in other places:
```twig
<div>
  <span>
    {% if page.has_previous %}
      <a href="?page={{ page.previous_page_number }}">Previous</a>
    {% endif %}

    <span>
      Page {{ page.number }} of {{ page.paginator.num_pages }}.
    </span>

    {% if page.has_next %}
      <a href="?page={{ page.next_page_number }}">Next</a>
    {% endif %}
  </span>
</div>
```

## Search Engine
For simplicity, this project uses Postgres Full Text Search. We are already using Postgres as DB anyway. If you want to integrate another search engine like Elastic Search, consider looking at [HayStack][haystack].


[haystack]: http://haystacksearch.org.