---
layout: about
title: about
permalink: /
nav: false
subtitle: Optimization Research Group · Mathematical Institute, University of Oxford
noindex: true

profile:
  align: right
  image: logo.png
  image_circular: false

selected_papers: false # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

**Optopus** is the Optimization Research Group at the Mathematical Institute, University of Oxford, led by
[Coralia Cartis](https://www.maths.ox.ac.uk/people/coralia.cartis). Hosted across the
[Numerical Analysis](https://www.maths.ox.ac.uk/groups/numerical-analysis) and Machine Learning & Data Science groups,
we develop and analyse algorithms for continuous optimization, with an emphasis on rigorous complexity guarantees and
methods that scale to modern applications in data science and machine learning.

<div class="profile-clear"></div>

## Research

Our work spans the theory, design and implementation of optimization methods, including:

- **Nonconvex optimization:** worst-case complexity of first- and higher-order methods, regularization and
  trust-region frameworks.
- **Global optimization:** dimensionality reduction, random subspace and sampling-based methods.
- **Stochastic and derivative-free optimization:** methods for noisy, expensive or black-box objectives.
- **Tensor and high-order methods:** exploiting higher derivatives and tensor structure in algorithm design.
- **Optimization for machine learning:** training dynamics, scalable second-order methods and theory for deep learning.

Meet the team on the [People](/people/) page.

## Seminars and Reading Group

The wider Optopus community brings together around 25 PhD students, postdoctoral researchers and faculty members.
We meet weekly during the eight-week Oxford term for research talks and discussion on mathematical optimization.
See the [Seminars](/reading-group/) page for the schedule, or join the mailing list to hear about upcoming talks.

<p>
  <a class="mailing-list-button" href="mailto:optimisation-reading-group-subscribe@maths.ox.ac.uk?subject=Subscribe">Subscribe to Mailing List</a>
</p>

<style>
  .post .profile {
    max-width: 30%;
    width: 50%;
  }

  .profile-clear {
    clear: both;
  }

  .mailing-list-button {
    display: inline-block;
    padding: 0.55rem 0.9rem;
    border: 1px solid var(--global-theme-color);
    border-radius: 4px;
    color: var(--global-theme-color);
    font-weight: 600;
    text-decoration: none;
  }

  .mailing-list-button:hover,
  .mailing-list-button:focus {
    background: var(--global-theme-color);
    color: var(--global-bg-color);
    text-decoration: none;
  }

  @media (max-width: 768px) {
    .post .profile {
      max-width: 100%;
      width: 100%;
    }
  }
</style>
