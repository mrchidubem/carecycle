# CareCycle · Hospital Management System

**Clinical care and hospital operations on one platform:** patient registration and longitudinal medical records, conflict-free specialist scheduling, diagnostic result tracking and NHIS-ready billing.

**[Open CareCycle](https://hospital-management-app-web.vercel.app)** · **[Case study](https://portfolio.josephokafor.workers.dev/work/carecycle)**

<p>
  <img alt="CareCycle desktop view: patient care and specialist appointment booking" src="docs/screens/carecycle.webp" width="72%">
  <img alt="CareCycle on a phone" src="docs/screens/carecycle-phone.webp" width="22%">
</p>

## What we built

- **Patient registration & longitudinal EHR:** digital patient onboarding and structured clinical history (consultations, prescriptions, allergies and diagnostic results) available to authorized clinicians in seconds instead of paper folders.
- **Conflict-free doctor scheduling:** department and specialist booking workflows with clinician availability windows, appointment status transitions and double-booking prevention.
- **Role-based portals & billing workflows:** tailored interfaces for patients, doctors and hospital staff covering visit summaries, itemized invoicing and insurance or NHIS claim preparation.
- **Healthcare privacy alignment:** designed around least-privilege role access and confidentiality boundaries aligned with Nigeria's National Health Act and the Nigeria Data Protection Act (NDPA).

```mermaid
flowchart LR
  P[Patient Portal] -->|Book & View Care| C[CareCycle Web Platform]
  D[Doctor Workstation] -->|EHR & Prescriptions| C
  A[Admin & Billing Desk] -->|Invoicing & NHIS Claims| C
  C --> R[(Role-Scoped Clinical & Scheduling Store)]
```

**Stack:** React, TypeScript, Tailwind CSS, REST APIs, Vercel.

## Team & source

Built collaboratively as part of a cross-functional engineering team. I'm glad to walk through the clinical workflows, frontend architecture and scheduling design in interviews.

**[mrchidubem8@gmail.com](mailto:mrchidubem8@gmail.com)** · [Portfolio](https://portfolio.josephokafor.workers.dev) · [LinkedIn](https://www.linkedin.com/in/dubicventures)
