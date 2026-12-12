---
layout: archive
title: "Research Group"
permalink: /group/
description: "Meet the Alherz Lab team at Kuwait University — graduate and undergraduate researchers using computational chemistry and DFT to design next-generation energy materials."
---

{% include base_path %}

{% assign graduates   = site.team | where: "role", "graduate" %}
{% assign undergrads  = site.team | where: "role", "undergraduate" %}
{% assign postdocs    = site.team | where: "role", "postdoc" %}
{% assign alumni      = site.team | where: "role", "alumni" %}

The Alherz Lab is home to a diverse group of researchers united by a passion for using computational methods to solve real-world energy and sustainability challenges. We welcome motivated students at all levels.

## Principal Investigator

<ul class="people">
  <li class="person person--wide">
    <img class="person__photo" src="{{ base_path }}/images/{{ site.author.avatar }}" alt="" width="64" height="64">
    <div>
      <p class="person__name">{{ site.author.name }}</p>
      <p class="person__role">Assistant Professor, Department of Chemical Engineering, {{ site.author.employer }}</p>
      <p class="person__detail"><a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a></p>
    </div>
  </li>
</ul>

{% if postdocs.size > 0 %}
## Postdoctoral Researchers

<ul class="people">
{% for member in postdocs %}{% include person.html %}{% endfor %}
</ul>
{% endif %}

{% if graduates.size > 0 %}
## Graduate Students

<ul class="people">
{% for member in graduates %}{% include person.html %}{% endfor %}
</ul>
{% endif %}

{% if undergrads.size > 0 %}
## Undergraduate Students

<ul class="people">
{% for member in undergrads %}{% include person.html %}{% endfor %}
</ul>
{% endif %}

{% if alumni.size > 0 %}
## Alumni

<ul class="people">
{% for member in alumni %}{% include person.html %}{% endfor %}
</ul>
{% endif %}

## Join the Lab

We are actively recruiting motivated M.S. and Ph.D. students and undergraduate research assistants. If you are interested in computational chemistry, materials discovery, or sustainable energy research, please [get in touch](mailto:{{ site.author.email }}). Prospective postdoctoral researchers are also encouraged to reach out.
