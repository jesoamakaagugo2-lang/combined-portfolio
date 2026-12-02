# CustomerOps — Customer Success & Support Operations Dashboard
Portfolio work sample by Jesoamaka Ivy Agugo. All records are fictional.

Open index.html in a modern browser. No dependencies, credentials or server needed. Deploy the folder as a static site on GitHub Pages or Netlify.

## Demonstration
1. Filter by Enterprise and inspect Orchid Services' health and overdue critical webhook ticket.
2. Resolve T104 and see the unresolved count, SLA breach count, health score and escalation queue update.
3. Review Orchid Services; increase onboarding completion and adoption, save a next-action note and observe the health score change.
4. Search or filter account risk, export the selected segment to CSV, reload to check persistence, then reset the demo.

## Scoring
40% adoption, 25% onboarding, 20% CSAT normalized to 100, 15% support friction. Friction is max(0, 100 - 20 per unresolved ticket - 25 per breached unresolved ticket). Healthy >=80, Watch >=60 and <80, At risk <60. These weights and thresholds are illustrative, not a validated predictive model.

Ticket ages are fixed simulated hours. Resolution SLA is breached when an unresolved ticket's age exceeds its target. Resolving a ticket removes it from the outstanding breach count; historical SLA performance is not measured. CSAT is fictional account-level input. Local browser storage only; not a production CRM, live integration or AI system. No personal or employer data included.