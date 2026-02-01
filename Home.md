# Welcome to the TSAI-EAG-Capstone wiki!
## Scope: Project Discussion: Sreedhar, Ritesh
### Date/Time started: 2026-02-01T10:29:11Z

### Summary (detailed)

### 1) Purpose and context
- Primary goal: Brainstorm project ideas for a Capstone/AI project and set up project management infrastructure (GitHub Projects/repository). Sreedhar and Ritesh discuss potential project scopes, responsibilities, and practical considerations (data access, permissions, product viability).
- Secondary focus: Explore healthcare-focused AI product ideas (clinical decision support, patient health tracker, plugins) and legal-document automation idea.

### 2) Idea brainstorming: Legal-document automation
- Ritesh proposed automating legal-document analysis and personalized queries for lawyers (e.g., property, loan documents, civil cases). They discussed existing tools in the US (e.g., Disco) and lack of equivalent in India.
- Key considerations: availability of public legal data (IndianKanoon, government sites), scraping and terms-of-service/legal constraints, need for privileged/paid access for certain data, and target users (junior lawyers, paralegals, or lawyers who still rely on manual workflows).
- Potential value: Speed up case research, extract relevant statutes and precedent, and provide summarization or mapping to provisions (e.g., IPC/sections). Also possibility to include jurisdiction-specific filters and citation of sources.

### 3) Main idea focus: Healthcare AI / Clinical Decision Support (CDSS) and patient-facing recommendations
- Sreedhar presented an extensive vision for a health-focused AI assistant; he demoed existing products and plugins he’s developed (Wise Clinician Assistant, Wise Clinical Assistant for rheumatology) and described how AI could provide context-sensitive support.
- Core components proposed:
  - Patient-side health tracker: capture vitals, lab results (CBC/CBC components), and upload reports.
  - Intelligence layer / Recommendation engine: provide dietary recommendations, suggest targeted lab tests, flag abnormalities, recommend specialists, and trigger bookings.
  - Doctor-side CDSS: auto-generate clinical notes, recommend investigations, surface potential diagnoses or suspicions (e.g., malaria), and supply citations for the reasoning (like Perplexity-style cited responses).
  - Plugins and local context saving: Chrome plugin that allows doctors to gather and save research locally per patient case; a layered approach where general knowledge, patient context, and deeper research are combined.
  - Product positioning: start small (beginner-level Capstone scope) focusing on tractable datasets (lab values, vitals, specific disease or specialty) and scale later.

- Regulatory considerations: a key distinction between providing decision support vs acting as a medical device. If recommendations cross into diagnosis or prescriptive actions, the product may become software-as-a-medical-device (SaMD) and require regulatory compliance, clinical testing, data security, and certification.
- Implementation suggestions: scope by disease or specialty (general physician, cardiology, rheumatology), begin with non-invasive, easily available data (CBC, vitals), focus on suggestion/recommendation (not definitive diagnosis), and include citations and transparency so doctors can trust and validate results.
- Demonstrations and assets: Sreedhar showed existing dashboards, patient and doctor flows, scores auto-generated for rheumatology, appointment booking, and plugin-driven CDSS report generation. He offered to share GitHub links and plugin details for Ritesh to test.

### 4) Product-market fit and trust factors
- Importance of credibility: doctors must trust recommendations. To gain trust, include citations, allow clinicians to review/override suggestions, and provide transparency about the evidence behind suggestions.
- Monetization and adoption: potential to charge doctors or clinics, integrate with labs, or offer premium features (e.g., clinician-sourced content). For Capstone, the project should demonstrate a working prototype or technology demonstrator rather than a fully commercial product.

### 5) Scope recommendations for Capstone project
- Keep the Capstone project beginner-friendly but practical: possible scopes include
  - A CDSS that analyzes CBC/lab results and vitals to suggest likely conditions and recommended next steps (tests/referrals), with citations.
  - A patient health-tracker that collects vitals and triggers dietary or test recommendations and books appointments.
  - Legal-document Q&A prototype for a narrow domain (e.g., property/loan agreements) if the team prefers legal domain and can ensure data access.
- Suggested approach: pick a constrained use case (e.g., CBC-based triage for general physicians or specific disease detection), build data ingestion, a simple inference/retrieval+RAG pipeline for citations, and an interface (doctor and patient views) to display recommendations.

### 6) Next steps & action items
- Sreedhar: to summarize ideas, share GitHub links, share plugin details, and prepare a concise scope for the Capstone repo.
- Ritesh: scan the Excel/ideas sheet, invite other contributors as needed, test the GitHub repository/project access and permissions, and try the plugin/demo when Sreedhar shares it.
- Both: finalize a scoped Capstone project (beginner-friendly, practically demonstrable) and add Rohan and other team members to the repository/project. Agree on tasks and assignment permissions in GitHub.

### Conclusion
- They made progress linking a new repository to the project board and inviting collaborators, discussed two main product ideas (legal-doc automation and a healthcare CDSS/health-tracker), and agreed to scope the Capstone project to a beginner-friendly but practical AI demo. Next steps are to finalize scope, confirm GitHub permissions, share assets (GitHub links, plugin), and reconvene to begin implementation.