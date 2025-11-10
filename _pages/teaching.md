---
layout: archive
title: "Teaching"
permalink: /teaching/
author_profile: true
---

{% include base_path %}

## Teaching Interests
As an educator, I strive to be aware of techniques that achieve the goal of education: deep thinking and prepared citizens. Though my PhD coursework focused on technical material, I followed a course on engineering education and found the readings fascinating, particularly on student-centered classroom structure. I am also cognizant of the ways that generative AI is upending traditional educational processes. I strive to continually improve my skills as a teacher, whether in other contexts (like teaching board games to friends and family) or in engineering: my desire to teach is rooted in my desire to pay forward the mentoring and guidance that shaped me in the formative years from high school to college.
I would be excited to teach courses (whether introductory or advanced) on mathematical techniques and computational tools used in engineering, as well as courses in transport phenomena or thermodynamics. I also enjoy leading lab work, as is key to any engineering curriculum. That said, I love seeing the moment when a student’s struggle comes to fruition and the concepts click into place, which is not specific to any topic.

## Teaching Experience

{% for post in site.teaching reversed %}
  {% include archive-single.html %}
{% endfor %}
