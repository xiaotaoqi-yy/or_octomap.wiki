## Octomap construction time


| Octomap             |        |        |         |         |         |         |
| --------------------|--------|--------|---------|---------|---------|---------|
| Resolution (m)      | 0.05   | 0.04   | 0.03    | 0.02    | 0.01    | 0.005   |
| Time (s)            | 8.4195 | 9.6210 | 13.6482 | 20.0672 | 33.2846 | 67.9011 |
| Octree size (nodes) | 1522   | 2356   | 4153    | 9339    | 41661   | 218654  |

## _includes/image.html
<div class="image-wrapper" >
  {% if include.url %}
  <a href="{{ include.url }}" title="{{ include.title }}" target="_blank">
  {% endif %}
      <img src="{{ site.url }}/{{ include.img }}" alt="{{ include.title }}"/>
  {% if include.url %}
  </a>
  {% endif %}
  {% if include.caption %}
      <p class="image-caption">{{ include.caption }}</p>
  {% endif %}
</div>

## Include the image in your post and specify a caption with this tag
{% include image.html img="assets/images/image_file" title="" caption="" %}
