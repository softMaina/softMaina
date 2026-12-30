# Eric Allan Maina

**Full-stack engineer · Backend architecture & cloud infrastructure · Nairobi, Kenya**

I build messaging platforms and APIs for telecom and media products. My work spans service design, container deployment and the dashboards that product teams use to manage those services.

### Engineering experience

| Team | Work |
| --- | --- |
| **Safaricom PLC** · Full-Stack Engineer | I design Java and Spring Boot messaging APIs, including how callers distinguish an accepted request from a delivered message. I use Jenkins for continuous delivery, Docker for packaging and Kubernetes for rollouts on AWS. Across **8+ microservices**, I cut deployment time by **40%**. |
| **Viusasa · Royal Media Services** · Consultant | Built a Flask and React platform that delivered **5M+ messages a day**. Helped design the architecture and integrated content APIs into a Next.js streaming dashboard. |
| **Opnet Ltd** · Full-Stack Developer | Built a Django and React document management system that improved workflow efficiency by **50%**, with REST APIs for third-party integrations. |

### Architecture in practice

**[How I’d handle a delayed payment receipt](https://allan-maina.pages.dev/#work)** — If an SMS gateway times out after a payment succeeds, how can a service retry the receipt without risking a second charge or sending duplicate messages?

[**WerkParts**](https://github.com/softMaina/werkparts) explores what happens when two customers want the last item in stock. Database transactions protect inventory, idempotency keys prevent duplicate orders, and a separate worker publishes outbox events to Kafka. Docker Compose ties the storefront, dashboard and backend services together for local development.

**Tools I work with** · Java, Python, TypeScript, Spring Boot, Flask, Django, React, PostgreSQL, Docker, Kubernetes, AWS, Jenkins and Linux.

### Games and simulations

- **Maasai Legend** — Guide Lemayan across the savannah and bring a lost calf home.
- [**Mwizi**](https://github.com/softMaina/mwizi) — Navigate three gaps between four lanes of traffic on Nairobi’s Thika Road.
- [**Pigment**](https://github.com/softMaina/Pigment) — Mix paint with GPU shaders that track pigment and thickness separately.
- **Splash Garage** and **Pocket Meadow** — Offline touch games for washing vehicles, counting, tracing and phonics.
- **Night Flight**, **MatchLab**, **DropLab** and a **three-reel prototype** — Experiments in probability and animation.
- **Cyberkraft**

[Explore my portfolio](https://allan-maina.pages.dev/) · [Browse the game gallery](https://allan-maina.pages.dev/#games)
