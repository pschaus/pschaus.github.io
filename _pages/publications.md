---
layout: default
title: Publications
---

<div class="pub-header d-flex flex-wrap align-items-center justify-content-between gap-3 mb-3">
  <div class="d-flex align-items-center gap-3">
    <a href="https://scholar.google.be/citations?user=5sYmY3EAAAAJ" target="_blank" rel="noopener">
      <img src="img/scholar.gif" alt="Google Scholar" width="120">
    </a>
    <a href="https://dblp.org/pers/hd/s/Schaus:Pierre" target="_blank" rel="noopener">
      <img src="img/dblp.png" alt="DBLP" width="120">
    </a>
  </div>
  <div class="pub-filters btn-group btn-group-sm" role="group" aria-label="Filter publications by type">
    <button type="button" class="btn btn-outline-secondary active" data-filter="all">All</button>
    <button type="button" class="btn btn-outline-secondary" data-filter="journal">Journals</button>
    <button type="button" class="btn btn-outline-secondary" data-filter="conference">Conferences</button>
    <button type="button" class="btn btn-outline-secondary" data-filter="workshop">Workshops</button>
    <button type="button" class="btn btn-outline-secondary" data-filter="preprint">Preprints &amp; Reports</button>
  </div>
</div>

{% for category in site.data.publications %}
<section class="pub-year-section" data-year="{{ category.year }}">
  <h4 class="pub-year-heading">{{ category.year }}</h4>
  <ul class="pub-list">
  {% for pub in category.papers %}
    {%- assign pub_year = pub.year | default: category.year -%}
    {%- assign pub_type = pub.type | default: "conference" -%}
    {%- assign bib_id = "bib-" | append: forloop.parentloop.index | append: "-" | append: forloop.index -%}
    {%- assign bib_key = pub.bib_key | default: bib_id -%}
    {%- assign bib_authors = pub.authors | replace: ", ", " and " -%}
    {%- assign filter_group = pub_type -%}
    {%- if pub_type == "report" -%}{%- assign filter_group = "preprint" -%}{%- endif -%}
    {%- if pub_type == "book" -%}{%- assign filter_group = "journal" -%}{%- endif -%}
    <li class="pub-item" data-type="{{ filter_group }}">
      <div class="pub-main">
        {% if pub.venue_short %}<span class="pub-badge pub-badge-{{ pub_type }}">{{ pub.venue_short }}</span>{% endif %}
        {% if pub.link %}<a class="pub-title" href="{{ pub.link }}">{{ pub.title }}</a>{% else %}<span class="pub-title">{{ pub.title }}</span>{% endif %}{% if pub.award %} <span class="pub-award">{{ pub.award }}</span>{% endif %}
      </div>
      <div class="pub-authors">{{ pub.authors }}</div>
      <div class="pub-venue">
        {%- if pub_type == "journal" -%}
          <em>{{ pub.venue }}</em>{% if pub.volume %}, {{ pub.volume }}{% if pub.number %}({{ pub.number }}){% endif %}{% endif %}{% if pub.pages %}{% if pub.pages contains "--" %}, pp. {{ pub.pages | replace: "--", "–" }}{% else %}, article {{ pub.pages }}{% endif %}{% endif %}{% if pub.note %} ({{ pub.note }}){% endif %}.
        {%- elsif pub_type == "book" -%}
          In <em>{{ pub.venue }}</em>{% if pub.pages %}, pp. {{ pub.pages | replace: "--", "–" }}{% endif %}{% if pub.publisher %}, {{ pub.publisher }}{% endif %}.
        {%- elsif pub_type == "preprint" or pub_type == "report" -%}
          <em>{{ pub.venue }}</em>{% if pub.note %} ({{ pub.note }}){% endif %}.
        {%- else -%}
          In <em>{{ pub.venue }}</em>{% if pub.location %}, {{ pub.location }}{% endif %}{% if pub.pages %}, pp. {{ pub.pages | replace: "--", "–" }}{% endif %}{% if pub.note %} ({{ pub.note }}){% endif %}.
        {%- endif -%}
      </div>
      <div class="pub-actions">
        {% if pub.link %}<a class="pub-btn" href="{{ pub.link }}" target="_blank" rel="noopener">PDF</a>{% endif %}
        {% if pub.doi %}<a class="pub-btn" href="https://doi.org/{{ pub.doi }}" target="_blank" rel="noopener">DOI</a>{% endif %}
        {% if pub.eprint and pub.doi == nil %}<a class="pub-btn" href="https://arxiv.org/abs/{{ pub.eprint }}" target="_blank" rel="noopener">arXiv</a>{% endif %}
        {% if pub.code %}<a class="pub-btn" href="{{ pub.code }}" target="_blank" rel="noopener">Code</a>{% endif %}
        <button type="button" class="pub-btn pub-btn-bib" data-bib-toggle="{{ bib_id }}" aria-expanded="false">BibTeX</button>
        <button type="button" class="pub-btn pub-btn-copy" data-bib-copy="{{ bib_id }}">Copy BibTeX</button>
      </div>
      {%- capture bibtex_entry -%}
{%- if pub_type == "journal" -%}
@article{ {{- bib_key -}},
  author    = { {{- bib_authors | escape -}} },
  title     = { {{- pub.title | escape -}} },
  journal   = { {{- pub.venue | escape -}} },
{%- if pub.volume %}
  volume    = { {{- pub.volume | escape -}} },{%- endif -%}
{%- if pub.number %}
  number    = { {{- pub.number | escape -}} },{%- endif -%}
{%- if pub.pages %}
  pages     = { {{- pub.pages | escape -}} },{%- endif -%}
{%- if pub.publisher %}
  publisher = { {{- pub.publisher | escape -}} },{%- endif -%}
{%- if pub.doi %}
  doi       = { {{- pub.doi | escape -}} },{%- endif -%}
{%- if pub.eprint and pub.doi == nil %}
  eprint    = { {{- pub.eprint | escape -}} },
  archivePrefix = {arXiv},{%- endif -%}
{%- if pub.note %}
  note      = { {{- pub.note | escape -}} },{%- endif %}
  year      = { {{- pub_year -}} }
}
{%- elsif pub_type == "book" -%}
@incollection{ {{- bib_key -}},
  author    = { {{- bib_authors | escape -}} },
  title     = { {{- pub.title | escape -}} },
  booktitle = { {{- pub.venue | escape -}} },
{%- if pub.pages %}
  pages     = { {{- pub.pages | escape -}} },{%- endif -%}
{%- if pub.publisher %}
  publisher = { {{- pub.publisher | escape -}} },{%- endif -%}
{%- if pub.doi %}
  doi       = { {{- pub.doi | escape -}} },{%- endif %}
  year      = { {{- pub_year -}} }
}
{%- elsif pub_type == "preprint" -%}
@misc{ {{- bib_key -}},
  author        = { {{- bib_authors | escape -}} },
  title         = { {{- pub.title | escape -}} },
{%- if pub.eprint %}
  eprint        = { {{- pub.eprint | escape -}} },
  archivePrefix = {arXiv},
  howpublished  = {arXiv preprint arXiv:{{- pub.eprint | escape -}} },{%- else %}
  howpublished  = { {{- pub.venue | escape -}} },{%- endif %}
  year          = { {{- pub_year -}} }
}
{%- elsif pub_type == "report" -%}
@techreport{ {{- bib_key -}},
  author      = { {{- bib_authors | escape -}} },
  title       = { {{- pub.title | escape -}} },
  institution = {UCLouvain},
  year        = { {{- pub_year -}} }
}
{%- else -%}
@inproceedings{ {{- bib_key -}},
  author    = { {{- bib_authors | escape -}} },
  title     = { {{- pub.title | escape -}} },
  booktitle = {Proceedings of the {{ pub.venue | escape }}},
{%- if pub.series %}
  series    = { {{- pub.series | escape -}} },{%- endif -%}
{%- if pub.volume %}
  volume    = { {{- pub.volume | escape -}} },{%- endif -%}
{%- if pub.pages %}
  pages     = { {{- pub.pages | escape -}} },{%- endif -%}
{%- if pub.publisher %}
  publisher = { {{- pub.publisher | escape -}} },{%- endif -%}
{%- if pub.doi %}
  doi       = { {{- pub.doi | escape -}} },{%- endif -%}
{%- if pub.eprint and pub.doi == nil %}
  eprint    = { {{- pub.eprint | escape -}} },
  archivePrefix = {arXiv},{%- endif -%}
{%- if pub.note %}
  note      = { {{- pub.note | escape -}} },{%- endif %}
  year      = { {{- pub_year -}} }
}
{%- endif -%}
      {%- endcapture -%}
      <pre id="{{ bib_id }}" class="pub-bibtex" hidden><code>{{ bibtex_entry | strip }}</code></pre>
    </li>
  {% endfor %}
  </ul>
</section>
{% endfor %}

<script>
(function () {
  function copyText(text) {
    if (navigator.clipboard && window.isSecureContext) {
      return navigator.clipboard.writeText(text);
    }
    return new Promise(function (resolve, reject) {
      var ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand('copy');
        resolve();
      } catch (err) {
        reject(err);
      } finally {
        document.body.removeChild(ta);
      }
    });
  }

  document.addEventListener('click', function (e) {
    var toggleBtn = e.target.closest('[data-bib-toggle]');
    if (toggleBtn) {
      var target = document.getElementById(toggleBtn.getAttribute('data-bib-toggle'));
      if (target) {
        var isHidden = target.hasAttribute('hidden');
        if (isHidden) {
          target.removeAttribute('hidden');
          toggleBtn.setAttribute('aria-expanded', 'true');
          toggleBtn.classList.add('active');
        } else {
          target.setAttribute('hidden', '');
          toggleBtn.setAttribute('aria-expanded', 'false');
          toggleBtn.classList.remove('active');
        }
      }
      return;
    }

    var copyBtn = e.target.closest('[data-bib-copy]');
    if (copyBtn) {
      var pre = document.getElementById(copyBtn.getAttribute('data-bib-copy'));
      if (pre) {
        var text = pre.textContent.trim();
        copyText(text).then(function () {
          var original = copyBtn.textContent;
          copyBtn.textContent = 'Copied!';
          copyBtn.classList.add('copied');
          setTimeout(function () {
            copyBtn.textContent = original;
            copyBtn.classList.remove('copied');
          }, 1800);
        });
      }
      return;
    }

    var filterBtn = e.target.closest('[data-filter]');
    if (filterBtn) {
      var filter = filterBtn.getAttribute('data-filter');
      document.querySelectorAll('[data-filter]').forEach(function (b) {
        b.classList.toggle('active', b === filterBtn);
      });
      document.querySelectorAll('.pub-year-section').forEach(function (sec) {
        var visible = 0;
        sec.querySelectorAll('.pub-item').forEach(function (item) {
          var show = filter === 'all' || item.getAttribute('data-type') === filter;
          item.style.display = show ? '' : 'none';
          if (show) visible++;
        });
        sec.style.display = visible > 0 ? '' : 'none';
      });
    }
  });
})();
</script>
