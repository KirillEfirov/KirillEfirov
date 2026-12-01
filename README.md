<!-- GitHub profile README. Refresh the "Currently" section every few months. -->

<h1 align="center">Kirill Shishko</h1>

<p align="center">
  <b>Software Engineer · Ruby on Rails</b><br>
  Backend-focused. I build and maintain production web applications.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/kirill-shishko/">LinkedIn</a> ·
  <a href="mailto:shishkokirill.fudosin@gmail.com">Email</a> ·
  Remote
</p>

<br>

## About

I'm a software engineer with 4.5+ years of commercial experience, mostly on the backend with Ruby on Rails. I've worked on production products in geospatial, logistics, hospitality, live events, HR and media, and built one of them from scratch as the only developer, from the data model to the AWS deployment.

Most of my work sits below the UI: PostgreSQL schemas and query plans, background jobs that are safe to retry, versioned APIs for web, mobile and TV clients, and integrations with payment providers and partner systems. Rails is my main tool, but not my only one. When a project needed PostGIS, TimescaleDB, SOAP or headless Chrome, I learned it and shipped with it.

## Selected work

Commercial projects, described without client names.

| Product | What I did |
| :-- | :-- |
| **Geospatial parcel platform**<br><sub>Construction & urban planning</sub> | Built it from scratch as the only developer: a PostGIS data model for 10M+ parcel geometries, 20+ spatial filters that answer in under 500 ms, background shapefile imports, and CI/CD to AWS with ~10-minute releases. |
| **Truck route optimization**<br><sub>Logistics</sub> | Route optimization and fuel-price analytics across 5,000+ fuel stations. TimescaleDB hypertables and indexing cut route calculation from ~4 s to ~1.2 s. |
| **Employee time tracking**<br><sub>HR / internal tools</sub> | Brought key pages from ~2.5 s to ~600 ms (N+1 fixes, EXPLAIN-driven indexes, Redis caching), upgraded Rails 6 → 7, and mentored two developers. |
| **Hotel PMS integration**<br><sub>Hospitality</sub> | ~30 versioned REST endpoints for five client platforms, plus integrations with three property management systems over SOAP and REST. |
| **Festival point of sale**<br><sub>Live events · payments</sub> | Payment API integration handling ~10,000 transactions per festival day, with checkout kept under 300 ms at peak. |
| **Animated video builder**<br><sub>Media / creator tools</sub> | Server-side video rendering in Node.js with Puppeteer; cut average render time from ~90 s to ~35 s. |

## How I work

- **Measure before optimizing.** EXPLAIN, New Relic and profiling first; then indexes, eager loading and caching.
- **Make background work safe to repeat.** Idempotent Sidekiq jobs with retries, so a retry never imports data or sends an email twice.
- **Leave code tested and documented.** RSpec is part of the work (around 95% coverage on recent projects), APIs get OpenAPI docs, and architecture and deployment get written down.
- **Ship small and often.** CI on every pull request, a staging environment, automated deploys and feature flags for safer rollouts.
- **Use AI, own the result.** Claude Code and Cursor help with implementation, refactoring, tests and review. I give them project context, and the architecture and final review stay with me.

## Tech stack

![Ruby](https://img.shields.io/badge/Ruby-24292f?style=flat-square&logo=ruby&logoColor=white)
![Ruby on Rails](https://img.shields.io/badge/Ruby_on_Rails-24292f?style=flat-square&logo=rubyonrails&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-24292f?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-24292f?style=flat-square&logo=redis&logoColor=white)
![Sidekiq](https://img.shields.io/badge/Sidekiq-24292f?style=flat-square&logo=sidekiq&logoColor=white)
![Hotwire](https://img.shields.io/badge/Hotwire-24292f?style=flat-square&logo=hotwire&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-24292f?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-24292f?style=flat-square&logo=githubactions&logoColor=white)

<details>
<summary>Everything else I've used on commercial projects</summary>

<br>

- **Backend:** Ruby on Rails, Sinatra, Node.js, Sidekiq, Solid Queue, REST APIs (OpenAPI / Rswag), SOAP, Devise, Pundit, JWT
- **Data:** PostgreSQL, PostGIS + RGeo, TimescaleDB, MySQL, Redis, Elasticsearch
- **Frontend:** Hotwire, Phlex, JavaScript, React, Next.js, Tailwind CSS, Bootstrap, Leaflet
- **Infrastructure:** Docker, AWS (EC2, SES), Cloud66, Fly.io, nginx, GitHub Actions, GitLab CI, New Relic
- **Testing:** RSpec, Capybara, Minitest, VCR, SimpleCov

</details>

## Get in touch

I'm glad to connect with developers and teams building SaaS products and startups, especially practical products with a real backend behind them. Reach out on [LinkedIn](https://www.linkedin.com/in/kirill-shishko/) or at [shishkokirill.fudosin@gmail.com](mailto:shishkokirill.fudosin@gmail.com).

<!--
Optional GitHub stats card (https://github.com/anuraghazra/github-readme-stats).
Uncomment it once your public activity grows. Self-hosting on Vercel is more reliable than the shared instance.

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=KirillEfirov&show_icons=true&hide_rank=true&hide=stars&hide_border=true&theme=transparent" alt="GitHub stats" height="150">
</p>
-->
