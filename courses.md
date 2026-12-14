---
layout: default
title: Courses & Teaching
permalink: /courses/
---

# Courses &amp; Teaching

My teaching focuses on bridging rigorous mathematical foundations with modern applications in optimization, stochastic systems, and machine learning. I am currently teaching at the **Institut Ouest Africain de Mathématiques (IOAM)**.

---

## Courses &amp; Materials

{% for course in site.data.courses %}
<div class="post-item course-card">
    <div class="meta-row">
        <span class="post-meta">{{ course.institution }} · {{ course.language }}</span>
        <span class="course-badge">{{ course.status }}</span>
    </div>
    <h3>{{ course.title }}</h3>
    <p>{{ course.description }}</p>
    {% if course.description_en %}
    <p><em>{{ course.description_en }}</em></p>
    {% endif %}
    {% if course.tags %}
    <div class="tag-list">
        {% for tag in course.tags %}
        <span class="tag">{{ tag }}</span>
        {% endfor %}
    </div>
    {% endif %}
    <div class="course-materials">
        <h4>Supports de cours / Course materials</h4>
        {% if course.materials.size > 0 %}
        <ul class="material-list">
            {% for material in course.materials %}
            <li>
                <a href="{{ material.file | relative_url }}" download>
                    <i class="fas fa-download" aria-hidden="true"></i>
                    <span>{{ material.title }}</span>
                    {% if material.format %}<span class="material-format">{{ material.format }}</span>{% endif %}
                </a>
            </li>
            {% endfor %}
        </ul>
        {% else %}
        <p class="materials-empty">Les supports de ce cours seront bientôt disponibles.</p>
        {% endif %}
    </div>
</div>
{% endfor %}

---

## Teaching Areas &amp; Mentoring

<div class="pillar-grid two-col">
    <div class="post-item card-compact">
        <span class="post-meta">Current Institution</span>
        <h3>Institut Ouest Africain de Mathématiques (IOAM)</h3>
        <p>Teaching graduate-level applied mathematics and optimization at <strong>IOAM</strong> (with prior teaching experience at <strong>INS</strong>, <strong>AIMS</strong>, and <strong>UGB</strong>).</p>
    </div>

    <div class="post-item card-compact">
        <span class="post-meta">Supervision</span>
        <h3>Thesis &amp; Research Mentoring</h3>
        <p>Supervising students and research projects across convex optimization, stochastic analysis, control theory, and mathematical machine learning.</p>
    </div>
</div>

<div style="margin-top: 2rem;">
    <a href="{{ '/contact/' | relative_url }}" class="btn">Inquire About Course Materials or Supervision</a>
</div>
