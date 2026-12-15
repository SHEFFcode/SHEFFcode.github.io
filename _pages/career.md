---
layout: page
title: Career
---

## Summary

Principal Software Engineer with 12 years of experience, the last several in fintech and banking: payments, money movement, ACH and a new banking product. Hands-on in Python, Ruby, Java and TypeScript, and has also led teams as an acting manager, hiring, shipping and working with executives, vendors, risk and auditors. Focused on AI-assisted engineering that raises output without lowering quality.

## Skills

**Languages**: Python, Ruby, Java, TypeScript<br/>
**Storage**: Postgres, Redis / Valkey, S3<br/>
**Frameworks**: Django, Rails, Spring, Node.js, Tamagui / Expo (UI)<br/>
**DevOps**: Docker, Kubernetes<br/>
**Misc**: Kafka, RabbitMQ, Celery, Observability (DataDog + Sentry), Cucumber (integration testing), Gatling (perf testing), LangChain

## Experience

### Principal Engineer, Banking Team | Avant | Chicago, IL | Oct 2024 – Present

Principal Engineer / Temporary Manager, Banking
- Built a team of 5 from scratch (hiring + firing) to build out a brand new business vertical.
- Picked language, framework and architecture for the new banking service: Python with Django Ninja, chosen over Ruby on Rails and Litestar.
- One of the engineers on redesigning identity service, statements service and notification service to support the new vertical.
- Integrated a new AI-based engineering approach to building the service, doubling real output per engineer on some sprints without sacrificing quality or developer sanity. Output was limited by product and design rather than engineering.
- Worked closely with product to evaluate tradeoffs and maintain strict timeline for delivery.
- Reported to C-level executives on the project progress and blockers.
- Coordinated with 3 major and a myriad of minor vendors on integrating their services into our platform
- Worked with Data, Risk and Legal teams to ensure product compliance and safety.
- Worked with auditors and external consultants to confirm the decisions for the above.
- The team consistently ranked happiest, and had the highest or 2nd highest dora metrics in the country (based on PR size, velocity, time to first review etc).
- Filled in as manager for about 7 months while the manager was on leave.

**Technologies used:** Python, Django Ninja

### Principal Engineer, Money Movement Team | Avant | Chicago, IL | Aug 2021 – Oct 2024

Principal Engineer / Temporary Manager, Money Movement
- Led research into an AI assisted documentation and system status agent to improve onboarding and reduce load on engineers.
- Architected a new payment processing flow in Temporal for improved resiliency, implementation pending.
- Architected and assisted in implementation of the payment protection feature for Avant Credit with a very large financial impact.
- Architected and led the implementation of loss mitigation features with a large dollar amount and impact for the company.
- Recognized by 2 company awards for being one of the leaders of successful effort to bring external vendor software in house.
- Recognized by a company team award for reducing engineer intensive interventions by 50%, and growing!
- Supported new mobile app launch by building user data aggregation services that were not possible on the previous platform.
- Worked on building Avant Banking product’s NACHA file generation, ACH returns, DB performance and post-launch support.
- Filled in for about 8 months while were were hiring for a new Eng Manager

Senior Engineer, Money Movement
- The above allowed for a successful Avant MLS credit card launch with a large financial impact for the company.
- Supported PCI 4.0 and vendor audits by providing code documentation to support strong internal controls.
- Architected an implementation of a loan buyer flow that will have a large financial impact.
- Worked with SREs to set up the above in-house from scratch, writing incident runbooks, establishing observability and alerting.
- Solved multiple memory leak issues, reducing payment processing outages 95% to hit SLAs and repair relations with vendors.
- Recognized by other teams in the company as a resource on observability and alerting both on old and new platforms.
- Lead Avant’s efforts to host Ruby and Python dev groups to spread knowledge and contribute to the community.

**Technologies used:** Rails, Django, Sidekiq, Rabbit, Celery, Django, Lambda, BulkJob, Redis, PostGres, DataDog, Sentry

### Senior Software Engineer | Credit Karma | San Francisco, CA | Jun 2018 – Jun 2021

- Tweaked relevance-based sorting algorithm for loan offers to increase partner variety resulting in revenue lift of 5%.
- Developed a dynamic-size histogram algorithm for the “highest monthly payment” filter resulting in revenue lift of 3%.
- Revived previously unmaintained Scala microservice by finding a memory leak and fixing errors in partner eligibility filters.
- Co-led a rewrite of a TypeScript microservice from procedural + iterative to functional + object-oriented software paradigm.
- Migrated the above mentioned microservices from Docker hosts to k8s to improve scaling and reduce routing complexity.
- Added async queue to a previously synchronous prequalification microservice which improved throughput by ~30%.
- Designed and spun up an offer hydration endpoint to allow retrieval of previously shown offers at a later date for retargeting.
- Wrote well-regarded and frequently referenced team docs on relevant topics to collect and maintain institutional knowledge.

**Technologies used:** Scala, Typescript, Thrift, Postgres, DataDog, Redis

### Senior Software Engineer | Verint Foresee | San Francisco, CA | Jun 2016 – May 2018

- Created a Redis based pre-storage combiner system with of NodeJS and C# workers that reduced S3 storage costs by ~67%.
- Converted applications from windows .NET to Linux Mono runtime environment to reduce EC2 compute costs by 40%.
- Refactored work assignment system from contention to queue to reduce the number of instances required from 60 to ~20.
- Wrote a ResembleJS based script to diff customer experience replays to reduce time needed for video QA tasks by over 80%.
- Worked directly with an unsatisfied customer's technology team to fix previous implementations to ensure customer loyalty.
- Converted ES5 node projects to ES6 to comply with modern functional and object oriented software design paradigms.
- Wrote documentation for internal data processing systems to ensure institutional continuity.
- Assisted the frontend team with proxying and testing mobile web code on physical Android and iOS devices.

**Technologies used:** ResembleJS, NodeJS, C#, Postgres, Mono .Net, Redis, DynamoDB

### Software Consultant | Badgelist | San Francisco, CA | Jun 2016 – May 2018

- Decomposed polymer-rails monolithic app to a microservice based Node + React architecture to improve future scalability.
- Researched search and sort algorithms, specifically around strings, as well as graph traversal to enable planned site features.
- Set up swagger mocking server to enable polymer backend client response format testing for existing components.
- Wrote tests for polymer and react components to ensure components meet the schema as they grow and change.
- Updated existing and developed new Ruby models, views and controllers to maintain and patch existing monolith.

**Technologies used:** Swagger (Open API), Rails, NodeJS, Polymer (FE Framework), Postgres

### Software Consultant | Zenpire | San Francisco, CA | Nov 2017 – May 2018

- Greenfielded a React + Redux application with Redux Forms and Redux Thunk to serve as a fitness product prototype.
- Set up all backend infrastructure components including EC2, Elastic Beanstalk, ELB, Redis & DynamoDB.
- Enabled user authentication and login using PassportJS Google OAuth 2 strategy with Redis based user sessions.
- Implemented coordinated bidirectional search result list => map scroll functionality for effortless studio lookup.

**Technologies used:** React, Redux, AWS Services, DynamoDB, OAuth, PassportJS


### Software Engineer | Nexus Guard | San Francisco, CA | Feb 2016 – Jun 2016

- Created a honeypot API data visualization dashboard for SOC to enable fluid bird’s eye to fine grain detail navigation.
- Identified and bypassed RC4 cipher restrictions on major browsers through a proxy, enabling critical business continuity.
- Integrated attack report data into a ticketing system which prefilled various ticket fields to reduce creation time by ~90%.
- Created an electron-based customer onboarding app for the sales team that made filling out and printing SLAs faster.
- Created a D3js based, API driven attack vector visualizer for the sales team to explain company value to potential customers.

**Technologies used:** Python honeypot scripts, React, D3JS (data visualization), NodeJS


### Full-Stack Engineer | Bampit | Chicago, IL | Nov 2014 – Dec 2015

- Wrote C++ classes in Cocos2d-x for a native cross platform application called Bird Clash.
- Implemented cross platform monetization framework called Soomla to enable in app purchases.
- Instantiated Angular models, views and controllers to provide an easy and intuitive way to interact with the game’s website.
- Converted Photoshop designs into functional web pages using the Bootstrap Grid, HTML/CSS and JavaScript.

**Technologies used:** C++, Cocos2dx (Gaming engine), Angular, HTML / CSS, JavaScript