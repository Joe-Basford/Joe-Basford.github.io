---
layout: joe
title: Sitemap
permalink: /sitemap/
---
<div class="subpage"><h1>Sitemap</h1><h2>Pages</h2><ul class="plain-list"><li><a href="/">Home</a></li><li><a href="/research/">Research</a></li><li><a href="/Teaching/">Teaching</a></li><li><a href="/ET-Reading-Group/">Reading group</a></li><li><a href="/cv/">CV</a></li><li><a href="/sitemap.xml">XML sitemap</a></li></ul>
<h2>Research</h2><ul class="plain-list">{% for paper in site.publications %}<li><a href="{{ paper.url }}">{{ paper.title | escape }}</a></li>{% endfor %}</ul>
<h2>Reading group</h2><ul class="plain-list">{% for paper in site.ETRG %}<li><a href="{{ paper.url }}">{{ paper.title | escape }}</a></li>{% endfor %}</ul></div>
