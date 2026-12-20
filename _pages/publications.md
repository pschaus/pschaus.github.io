---
layout: default
title: Publications
---

<div class="pub-header d-flex flex-wrap align-items-center justify-content-between gap-3 mb-3">
  <div class="d-flex flex-wrap align-items-center gap-3">
    <a href="https://scholar.google.be/citations?user=5sYmY3EAAAAJ" target="_blank" rel="noopener">
      <img src="img/scholar.gif" alt="Google Scholar" width="120">
    </a>
    <a href="https://dblp.org/pers/hd/s/Schaus:Pierre" target="_blank" rel="noopener">
      <img src="img/dblp.png" alt="DBLP" width="120">
    </a>
    <a href="https://github.com/pschaus" target="_blank" rel="noopener" class="pub-profile-github d-inline-flex align-items-center gap-2 text-decoration-none" title="GitHub">
      <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
        <path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0 0 16 8c0-4.42-3.58-8-8-8"/>
      </svg>
      <span>GitHub</span>
    </a>
    <a href="https://orcid.org/0000-0002-3153-8941" target="_blank" rel="noopener" class="pub-profile-orcid d-inline-flex align-items-center gap-2 text-decoration-none" title="ORCID">
      <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 256 256" aria-hidden="true">
        <path fill="#A6CE39" d="M256 128c0 70.7-57.3 128-128 128S0 198.7 0 128 57.3 0 128 0s128 57.3 128 128z"/>
        <path fill="#FFF" d="M86.3 186.2H70.9V79.1h15.4v107.1zM108.9 79.1h41.6c39.6 0 57 28.3 57 53.6 0 27.5-21.5 53.6-56.8 53.6h-41.8V79.1zm15.4 93.3h24.5c34.9 0 42.9-26.5 42.9-39.7C191.7 111.2 178 93 148 93h-23.7v79.4zM88.7 56.8c0 5.5-4.5 10.1-10.1 10.1s-10.1-4.6-10.1-10.1c0-5.6 4.5-10.1 10.1-10.1s10.1 4.6 10.1 10.1z"/>
      </svg>
      <span>ORCID</span>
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

<section id="pub-metrics" class="pub-metrics" aria-label="Publication metrics and venue breakdown"></section>
<div id="pub-active-filter-bar" class="pub-active-filter-bar" role="status">
  <span id="pub-active-filter-text"></span>
  <button type="button" id="pub-clear-filter" class="pub-btn">Clear filter</button>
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
    <li class="pub-item" data-type="{{ filter_group }}" data-raw-type="{{ pub_type }}" data-venue-short="{{ pub.venue_short | escape }}" data-year="{{ pub_year }}"{% if pub.award %} data-award="true"{% endif %}>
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
      activeState = { type: filterBtn.getAttribute('data-filter'), venue: null, core: null, year: null, award: false };
      applyFilters();
    }
  });

  // --- Publication Metrics & Interactive Filtering ---
  // Official rankings verified against ICORE 2026 (portal.core.edu.au)
  var CORE_RANKS = {
    'AAAI': 'A*',
    'IJCAI': 'A*',
    'SIGCOMM': 'A*',
    'INFOCOM': 'A*',
    'CP': 'A',
    'ECML-PKDD': 'A',
    'CPAIOR': 'B',
    'DS': 'B',
    'IDA': 'B',
    'ICTAI': 'B',
    'SAFECOMP': 'B',
    'SoCS': 'B',
    'HASE': 'B'
  };

  var SCHOLAR_STATS = {
    hIndex: 33,
    i10Index: 72,
    citations: '3,459',
    updated: 'Dec 2026',
    url: 'https://scholar.google.be/citations?user=5sYmY3EAAAAJ'
  };

  function normalizeVenue(rawType, venueShort) {
    if (!venueShort) return 'Other';
    if (rawType === 'workshop' && /^CP\s+\d{4}\s+DP$/i.test(venueShort)) {
      return 'CP DP Workshop';
    }
    return venueShort.replace(/\s+\d{4}.*$/, '').trim();
  }

  var items = Array.prototype.slice.call(document.querySelectorAll('.pub-item'));
  var typeCounts = { conference: 0, journal: 0, workshop: 0, preprint: 0, book: 0 };
  var coreCounts = { 'A*': 0, 'A': 0, 'B': 0, 'other': 0 };
  var awardCount = 0;
  var venueMap = {};
  var yearMap = {};

  items.forEach(function (el) {
    var rawType = el.getAttribute('data-raw-type') || 'conference';
    var filterGroup = el.getAttribute('data-type') || 'conference';
    var venueShort = el.getAttribute('data-venue-short') || '';
    var year = el.getAttribute('data-year') || '';
    var hasAward = el.getAttribute('data-award') === 'true';
    var venue = normalizeVenue(rawType, venueShort);
    var core = rawType === 'conference' ? (CORE_RANKS[venue] || 'other') : null;

    el.setAttribute('data-venue-group', venue);
    if (core) el.setAttribute('data-core', core);

    if (rawType === 'report' || rawType === 'preprint') typeCounts.preprint++;
    else if (typeCounts[rawType] !== undefined) typeCounts[rawType]++;

    if (core) coreCounts[core]++;
    if (hasAward) awardCount++;

    if (!venueMap[venue]) {
      venueMap[venue] = { name: venue, count: 0, rawType: rawType, core: core };
    }
    venueMap[venue].count++;

    if (/^\d{4}$/.test(year)) {
      if (!yearMap[year]) {
        yearMap[year] = { year: year, total: 0, conference: 0, journal: 0, workshop: 0, preprint: 0 };
      }
      yearMap[year].total++;
      yearMap[year][filterGroup] = (yearMap[year][filterGroup] || 0) + 1;
    }
  });

  var peerReviewed = typeCounts.conference + typeCounts.journal + typeCounts.workshop + typeCounts.book;
  var coreTop = coreCounts['A*'] + coreCounts['A'];
  var confTotal = typeCounts.conference;
  var coreTopPct = confTotal > 0 ? Math.round((coreTop / confTotal) * 100) : 0;

  var venuesSorted = Object.keys(venueMap).map(function (k) { return venueMap[k]; }).sort(function (a, b) {
    if (b.count !== a.count) return b.count - a.count;
    return a.name.localeCompare(b.name);
  });

  var yearsSorted = Object.keys(yearMap).sort();
  var maxYearCount = yearsSorted.reduce(function (m, y) { return Math.max(m, yearMap[y].total); }, 1);
  var maxVenueCount = venuesSorted.length > 0 ? venuesSorted[0].count : 1;

  var activeState = { type: 'all', venue: null, core: null, year: null, award: false };
  var showAllVenues = false;

  function coreBadgeHtml(core) {
    if (!core || core === 'other') return '';
    var cls = core === 'A*' ? 'pub-core-Astar' : (core === 'A' ? 'pub-core-A' : 'pub-core-B');
    return '<span class="pub-core-badge ' + cls + '" title="CORE Rank ' + core + '">' + core + '</span>';
  }

  function renderMetrics() {
    var container = document.getElementById('pub-metrics');
    if (!container) return;

    var yearBarsHtml = yearsSorted.map(function (y) {
      var d = yearMap[y];
      var hPct = Math.max(4, Math.round((d.total / maxYearCount) * 100));
      var tip = y + ': ' + d.total + ' (' + d.conference + ' conf, ' + d.journal + ' jour, ' + d.workshop + ' wksp' + (d.preprint ? ', ' + d.preprint + ' pre' : '') + ')';
      var segs = ['conference', 'journal', 'workshop', 'preprint'].map(function (t) {
        if (!d[t]) return '';
        var sPct = (d[t] / d.total) * 100;
        return '<div class="pub-seg-' + t + '" style="height:' + sPct.toFixed(1) + '%"></div>';
      }).join('');
      return '<div class="pub-year-col" data-year-filter="' + y + '" title="' + tip + '">' +
               '<div class="pub-year-stack" style="height:' + hPct + '%">' + segs + '</div>' +
             '</div>';
    }).join('');

    var aStarPct = confTotal ? (coreCounts['A*'] / confTotal * 100).toFixed(1) : 0;
    var aPct = confTotal ? (coreCounts['A'] / confTotal * 100).toFixed(1) : 0;
    var bPct = confTotal ? (coreCounts['B'] / confTotal * 100).toFixed(1) : 0;
    var oPct = confTotal ? (coreCounts['other'] / confTotal * 100).toFixed(1) : 0;

    var visibleVenues = showAllVenues ? venuesSorted : venuesSorted.slice(0, 12);
    var venuesHtml = visibleVenues.map(function (v) {
      var wPct = Math.round((v.count / maxVenueCount) * 100);
      var typeTag = '';
      if (v.core && v.core !== 'other') {
        typeTag = coreBadgeHtml(v.core);
      } else if (v.rawType === 'journal') {
        typeTag = '<span class="pub-core-badge pub-badge-journal">J</span>';
      } else if (v.rawType === 'workshop') {
        typeTag = '<span class="pub-core-badge pub-badge-workshop">W</span>';
      }
      return '<button type="button" class="pub-venue-pill" data-venue-filter="' + v.name.replace(/"/g, '&quot;') + '" title="Filter by ' + v.name + ' (' + v.count + ')">' +
               '<span class="pub-venue-bar" style="width:' + wPct + '%"></span>' +
               '<span class="pub-venue-name">' + v.name + '</span>' +
               '<span class="pub-venue-meta">' + typeTag + '<span class="pub-venue-count">' + v.count + '</span></span>' +
             '</button>';
    }).join('');

    var toggleVenuesBtn = venuesSorted.length > 12
      ? '<button type="button" id="pub-toggle-venues" class="pub-btn">' + (showAllVenues ? 'Show top 12 venues' : 'Show all ' + venuesSorted.length + ' venues') + '</button>'
      : '';

    container.innerHTML =
      '<div class="pub-kpi-grid">' +
        '<div class="pub-kpi-card">' +
          '<div class="pub-kpi-label">Peer-Reviewed</div>' +
          '<div class="pub-kpi-value">' + peerReviewed + '</div>' +
          '<div class="pub-kpi-sub">' + typeCounts.conference + ' Conf · ' + typeCounts.journal + ' Jour · ' + typeCounts.workshop + ' Wksp · ' + typeCounts.preprint + ' Pre</div>' +
        '</div>' +
        '<div class="pub-kpi-card is-clickable" data-core-filter="A*A" title="Click to filter CORE A* and A conferences">' +
          '<div class="pub-kpi-label">CORE A* &amp; A Conf.</div>' +
          '<div class="pub-kpi-value">' + coreTop + ' <span style="font-size:0.85rem;font-weight:500;color:#5c636a">(' + coreTopPct + '%)</span></div>' +
          '<div class="pub-kpi-sub">' + coreCounts['A*'] + ' CORE A* · ' + coreCounts['A'] + ' CORE A</div>' +
        '</div>' +
        '<div class="pub-kpi-card is-clickable" data-award-filter="true" title="Click to filter award-winning papers">' +
          '<div class="pub-kpi-label">Paper Awards</div>' +
          '<div class="pub-kpi-value">' + awardCount + '</div>' +
          '<div class="pub-kpi-sub">Best / Best Student Paper</div>' +
        '</div>' +
        '<div class="pub-kpi-card">' +
          '<div class="pub-kpi-label">Google Scholar</div>' +
          '<div class="pub-kpi-value">h-index ' + SCHOLAR_STATS.hIndex + '</div>' +
          '<div class="pub-kpi-sub"><a href="' + SCHOLAR_STATS.url + '" target="_blank" rel="noopener">' + SCHOLAR_STATS.citations + ' citations · i10: ' + SCHOLAR_STATS.i10Index + '</a> (' + SCHOLAR_STATS.updated + ')</div>' +
        '</div>' +
      '</div>' +
      '<div class="pub-charts-grid">' +
        '<div>' +
          '<div class="pub-panel-title"><span>Publications by Year</span><span style="font-weight:400;color:#6c757d;font-size:0.72rem">Click bar to filter</span></div>' +
          '<div class="pub-year-chart">' + yearBarsHtml + '</div>' +
          '<div class="pub-year-labels"><span>' + (yearsSorted[0] || '') + '</span><span>' + (yearsSorted[Math.floor(yearsSorted.length / 2)] || '') + '</span><span>' + (yearsSorted[yearsSorted.length - 1] || '') + '</span></div>' +
          '<div class="pub-chart-legend">' +
            '<span><span class="pub-legend-dot pub-seg-conference"></span>Conf.</span>' +
            '<span><span class="pub-legend-dot pub-seg-journal"></span>Journal</span>' +
            '<span><span class="pub-legend-dot pub-seg-workshop"></span>Workshop</span>' +
            '<span><span class="pub-legend-dot pub-seg-preprint"></span>Preprint/Report</span>' +
          '</div>' +
        '</div>' +
        '<div>' +
          '<div class="pub-panel-title"><span>Conference CORE Rankings</span><span style="font-weight:400;color:#6c757d;font-size:0.72rem">' + confTotal + ' conf. papers</span></div>' +
          '<div class="pub-stacked-bar" title="A*: ' + coreCounts['A*'] + ', A: ' + coreCounts['A'] + ', B: ' + coreCounts['B'] + ', Other: ' + coreCounts['other'] + '">' +
            '<div class="pub-core-Astar" style="width:' + aStarPct + '%"></div>' +
            '<div class="pub-core-A" style="width:' + aPct + '%"></div>' +
            '<div class="pub-core-B" style="width:' + bPct + '%"></div>' +
            '<div class="pub-core-other" style="width:' + oPct + '%"></div>' +
          '</div>' +
          '<div class="pub-core-chips">' +
            '<button type="button" class="pub-core-chip" data-core-filter="A*">' + coreBadgeHtml('A*') + ' <span>' + coreCounts['A*'] + '</span></button>' +
            '<button type="button" class="pub-core-chip" data-core-filter="A">' + coreBadgeHtml('A') + ' <span>' + coreCounts['A'] + '</span></button>' +
            '<button type="button" class="pub-core-chip" data-core-filter="B">' + coreBadgeHtml('B') + ' <span>' + coreCounts['B'] + '</span></button>' +
            '<button type="button" class="pub-core-chip" data-core-filter="other"><span class="pub-core-badge pub-core-other">Other</span> <span>' + coreCounts['other'] + '</span></button>' +
          '</div>' +
          '<div class="pub-kpi-sub">Official <a href="https://portal.core.edu.au/conf-ranks/" target="_blank" rel="noopener">ICORE 2026</a> conference rankings.</div>' +
        '</div>' +
      '</div>' +
      '<div class="pub-venues-section">' +
        '<div class="pub-panel-title"><span>Venues by Publication Count (click to filter)</span>' + toggleVenuesBtn + '</div>' +
        '<div class="pub-venues-grid">' + venuesHtml + '</div>' +
      '</div>';
  }

  function applyFilters() {
    document.querySelectorAll('[data-filter]').forEach(function (b) {
      b.classList.toggle('active', b.getAttribute('data-filter') === activeState.type && !activeState.venue && !activeState.core && !activeState.year && !activeState.award);
    });
    document.querySelectorAll('[data-venue-filter]').forEach(function (b) {
      b.classList.toggle('active', b.getAttribute('data-venue-filter') === activeState.venue);
    });
    document.querySelectorAll('[data-core-filter]').forEach(function (b) {
      b.classList.toggle('active', b.getAttribute('data-core-filter') === activeState.core);
    });
    document.querySelectorAll('[data-year-filter]').forEach(function (b) {
      b.classList.toggle('active', b.getAttribute('data-year-filter') === activeState.year);
    });
    document.querySelectorAll('[data-award-filter]').forEach(function (b) {
      b.classList.toggle('active', activeState.award);
    });

    var totalShown = 0;
    document.querySelectorAll('.pub-year-section').forEach(function (sec) {
      var visible = 0;
      sec.querySelectorAll('.pub-item').forEach(function (item) {
        var show = true;
        if (activeState.type && activeState.type !== 'all') {
          show = item.getAttribute('data-type') === activeState.type;
        }
        if (show && activeState.venue) {
          show = item.getAttribute('data-venue-group') === activeState.venue;
        }
        if (show && activeState.core) {
          var c = item.getAttribute('data-core');
          show = activeState.core === 'A*A' ? (c === 'A*' || c === 'A') : (c === activeState.core);
        }
        if (show && activeState.year) {
          show = item.getAttribute('data-year') === activeState.year;
        }
        if (show && activeState.award) {
          show = item.getAttribute('data-award') === 'true';
        }
        item.style.display = show ? '' : 'none';
        if (show) { visible++; totalShown++; }
      });
      sec.style.display = visible > 0 ? '' : 'none';
    });

    var bar = document.getElementById('pub-active-filter-bar');
    var barText = document.getElementById('pub-active-filter-text');
    var parts = [];
    if (activeState.venue) parts.push('Venue: <strong>' + activeState.venue + '</strong>');
    if (activeState.core) parts.push('CORE Rank: <strong>' + (activeState.core === 'A*A' ? 'A* & A' : activeState.core) + '</strong>');
    if (activeState.year) parts.push('Year: <strong>' + activeState.year + '</strong>');
    if (activeState.award) parts.push('<strong>Best Paper / Student Paper Awards</strong>');
    if (parts.length > 0) {
      barText.innerHTML = 'Showing ' + totalShown + ' publication' + (totalShown === 1 ? '' : 's') + ' &mdash; ' + parts.join(', ');
      bar.classList.add('show');
    } else {
      bar.classList.remove('show');
    }
  }

  renderMetrics();

  document.getElementById('pub-metrics').addEventListener('click', function (e) {
    var vBtn = e.target.closest('[data-venue-filter]');
    if (vBtn) {
      var v = vBtn.getAttribute('data-venue-filter');
      activeState = { type: 'all', venue: activeState.venue === v ? null : v, core: null, year: null, award: false };
      applyFilters();
      return;
    }
    var cBtn = e.target.closest('[data-core-filter]');
    if (cBtn) {
      var c = cBtn.getAttribute('data-core-filter');
      activeState = { type: 'all', venue: null, core: activeState.core === c ? null : c, year: null, award: false };
      applyFilters();
      return;
    }
    var yBtn = e.target.closest('[data-year-filter]');
    if (yBtn) {
      var y = yBtn.getAttribute('data-year-filter');
      activeState = { type: 'all', venue: null, core: null, year: activeState.year === y ? null : y, award: false };
      applyFilters();
      return;
    }
    var aBtn = e.target.closest('[data-award-filter]');
    if (aBtn) {
      activeState = { type: 'all', venue: null, core: null, year: null, award: !activeState.award };
      applyFilters();
      return;
    }
    if (e.target.closest('#pub-toggle-venues')) {
      showAllVenues = !showAllVenues;
      renderMetrics();
      applyFilters();
    }
  });

  document.getElementById('pub-clear-filter').addEventListener('click', function () {
    activeState = { type: 'all', venue: null, core: null, year: null, award: false };
    applyFilters();
  });
})();
</script>
