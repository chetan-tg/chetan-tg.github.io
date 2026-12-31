---
layout: defaults
title: Hiking in Belgium
last_modified_at: 2026-12-31
---

## Hiking in Belgium

Log of trails I have hiked across Belgium and neighboring border regions. <br>
({{ site.data.bel_hikes | size }}+ trails).

<div id="hike-list">
  {% for hike in site.data.bel_hikes %}
    {% assign sorted_dates = hike.dates | sort %}
    {% assign first_date = sorted_dates | first %}
    <article class="hike-entry"
             id="{{ hike.name | slugify }}"
             data-date="{{ first_date | date: '%Y-%m-%d' }}"
             data-region="{{ hike.region }}">
      <h3>{{ hike.name }}</h3>

{% if hike.photos %}
<div class="hike-gallery {% if hike.photos.size == 1 %}single-photo{% else %}multi-photo{% endif %}">
  {% for photo in hike.photos limit:1 %}
  <figure>
    <img src="{{ site.media_url }}{{ photo.url }}" alt="{{ photo.caption | default: hike.name }}" loading="lazy">
    {% if photo.caption %}<figcaption>{{ photo.caption }}</figcaption>{% endif %}
  </figure>
  {% endfor %}
</div>

{% if hike.photos.size > 1 %}
<details class="more-photos">
  <summary>Show all {{ hike.photos.size }} photos (+{{ hike.photos.size | minus: 1 }} more)</summary>
  <div class="hike-gallery multi-photo" style="margin-top: 1rem;">
    {% for photo in hike.photos offset:1 %}
    <figure>
      <img src="{{ site.media_url }}{{ photo.url }}" alt="{{ photo.caption | default: hike.name }}" loading="lazy">
      {% if photo.caption %}<figcaption>{{ photo.caption }}</figcaption>{% endif %}
    </figure>
    {% endfor %}
  </div>
</details>
{% endif %}
{% endif %}



      <p class="hike-meta">
        <strong>Location:</strong> {{ hike.location }}{% if hike.region %} ({{ hike.region }}){% endif %}
        {% if hike.distance %} · <strong>Distance:</strong> {{ hike.distance }}{% endif %}
        {% if hike.dates %} · <em>
          {% for d in sorted_dates reversed %}
            {{ d | date: "%Y/%m/%d" }}{% unless forloop.last %}, {% endunless %}
          {% endfor %}
        </em>{% endif %}
      </p>


      {% assign clean_notes = hike.notes | strip %}
      {% if clean_notes != "" %}
      <p class="hike-notes">
        <strong>Notes:</strong> {{ hike.notes }}
      </p>
      {% endif %}
    </article>
  {% endfor %}
</div>

<div class="hike-controls">
  Sort by:
  <button type="button" class="sort-btn active" data-sort="newest">Newest</button> ·
  <button type="button" class="sort-btn" data-sort="oldest">Oldest</button> ·
  <button type="button" class="sort-btn" data-sort="region">Region</button>
</div>


<script>
function sortHikes(mode) {
  const list = document.getElementById('hike-list');
  const items = Array.from(list.querySelectorAll('.hike-entry'));

  items.sort((a, b) => {
    const dateA = a.dataset.date || '';
    const dateB = b.dataset.date || '';
    const regA = a.dataset.region || '';
    const regB = b.dataset.region || '';

    if (mode === 'newest') return dateB.localeCompare(dateA);
    if (mode === 'oldest') return dateA.localeCompare(dateB);
    if (mode === 'region') return regA.localeCompare(regB) || dateB.localeCompare(dateA);
  });

  items.forEach(item => list.appendChild(item));
}

document.querySelectorAll('.sort-btn').forEach(btn => {
  btn.addEventListener('click', () => {
    document.querySelectorAll('.sort-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    sortHikes(btn.dataset.sort);
  });
});

sortHikes('newest');
</script>

<br>

Acknowledgement: Many of these hikes were done with [Meetup](https://www.meetup.com/) or other local hiking groups.