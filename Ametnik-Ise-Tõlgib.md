# Product Requirements Document: "Official Self-Translates" (Translation Tool)

---

## 1. Overview

| Field | Value |
|---|---|
| Feature Name | Official Self-Translates (Translation Tool) |
| Document Owner | Product Manager (PM) |
| Status | Draft |
| Target Release | 2026 Q1 (Phase III) |
| Last Updated | 19.02.2026 |
| GitHub Issue | [#855](https://github.com/keeleinstituut/tv-tolkevarav/issues/855) |

**One-paragraph summary:** This feature enables public sector employees to translate texts and documents independently, without submitting a formal translation order. The tool combines machine translation (eTranslation) and language model (Copilot / Azure OpenAI) capabilities in a single view, offering a secure alternative to public translation services. Officials can translate up to 5,000 characters of text or files up to 20 MB, while maintaining data confidentiality and preventing the use of content for model training.

---

## 2. Problem Statement

### 2.1 What problem are we solving?

- **Security risks:** Officials currently copy sensitive information (including classified content) into public translation engines (Google Translate, DeepL), because no convenient and secure national alternative exists.
- **Time cost:** For short texts (emails, quick messages), going through the formal translation order process is too time-consuming and inefficient.
- **Need for text processing beyond translation:** Pure translation is not always enough — officials also need help polishing texts, adjusting tone (e.g. to a more formal register), and summarising long documents.

### 2.2 Who experiences this problem?

- **Investigators and case handlers (e.g. PPA):** Need quick comprehension of foreign-language evidence.
- **Customer service representatives and specialists (e.g. MTA, RaM):** Need assistance with external communications, drafting press releases, and understanding procurement documents.
- **All public sector employees** who encounter foreign-language content that requires rapid understanding.

### 2.3 What happens if we don't solve it?

- Continued data leakage to third-party servers.
- Low work efficiency and frustration among officials performing routine text tasks.

---

## 3. Goals and Success Metrics

### 3.1 Goals (measurable outcomes)

| Goal | Metric | Target |
|---|---|---|
| User safety / preference | % of TV users who prefer TV over public tools | > 80% |
| Efficiency | File translation time via eTranslation | 30 sec – 10 min (depending on volume) |
| Flexibility | Effort to swap LLM models (via adapter) | Low (adapter pattern) |

### 3.2 Non-goals

- **Free prompting:** Users cannot enter custom prompts to the LLM; only pre-defined prompt templates are allowed.
- **LLM file processing:** In the MVP, files (.docx etc.) are not processed by the LLM — files are routed exclusively to eTranslation.
- **Terminology database integration:** The MVP does not support linking institution-specific terminology databases to the self-translation module.

---

## 4. User Stories and Acceptance Criteria

### Story 1: Quick text snippet translation

> **As an** official,
> **I want to** paste a text snippet into the translation window and receive an immediate translation,
> **So that** I can understand an incoming foreign-language text or quickly produce a short outgoing text.

**Acceptance Criteria:**

- **Given** the user is in the "Translation Tool" view,
- **When** the user enters up to 5,000 characters of text and selects a language direction,
- **Then** the system automatically detects the source language and outputs the translation after the user presses "Translate".

---

### Story 2: Document translation (eTranslation)

> **As a** case handler,
> **I want to** upload a .docx or .pdf file and receive a translated document,
> **So that** I can review extensive material in the target language while preserving the original formatting.

**Acceptance Criteria:**

- **Given** the user selects up to 3 files (max 20 MB per file),
- **When** the user selects up to 5 target languages and clicks "Translate",
- **Then** the system outputs the translated files for download (PDFs are returned as .docx).

---

### Story 3: Text editing and polishing (Copilot / LLM)

> **As a** communications specialist,
> **I want to** use the following functions:
> - "Summarise"
> - "Use official language"
> - "Correct and polish"
>
> **So that** I can:
> - Quickly understand an incoming foreign-language text,
> - Ensure an outgoing letter I've drafted in a foreign language is correct and appropriately formal,
> - Make a letter I've drafted (in the same language) grammatically and linguistically correct.

**Acceptance Criteria:**

- **Given** the user has selected "Copilot" as the translation model,
- **When** the user selects a prompt template (e.g. "Summarise"),
- **Then** the system applies the corresponding system prompt and outputs the processed text.

---

### Story 4: Creating a formal order from a self-translated document

> **As an** official,
> **I want to** create a formal translation order pre-filled with my self-translation data,
> **So that** a human expert can review and validate my translation.

**Acceptance Criteria:**

- **Given** the user has completed a document translation and has the privilege to create an order from a self-translated text,
- **When** the user clicks "Create Order",
- **Then** the order form opens with language pairs pre-filled, and files (source and target) automatically attached to the "Source Files" field.

---

### Story 5: Copilot integration and governance (BYOK & admin controls)

> **As an** institution superuser (Agency Admin),
> **I want to** connect my institution's Azure OpenAI API key, toggle the Copilot feature on/off, and configure disclaimer messages shown to officials,
> **So that** I can offer a secure and authorised AI tool while ensuring compliance with institutional policies.

**Acceptance Criteria:**

**AC 1 – API key configuration (BYOK)**
- **Given** the institution superuser is in the Tõlkevärav settings view,
- **When** the superuser enters a valid Azure OpenAI API key and endpoint details,
- **Then** the system validates the connection and enables the Copilot module for that institution.

**AC 2 – Enable / disable the feature**
- **Given** the Copilot module is technically integrated,
- **When** the superuser disables the "Copilot" toggle in settings,
- **Then** regular users in that institution no longer see the "Copilot" option in the Translation Tool; only standard eTranslation remains available.

**AC 3 – Disclaimer configuration**
- **Given** the superuser wants to inform officials about AI usage risks,
- **When** the superuser enables the "Copilot disclaimer" toggle in settings,
- **Then** a clearly visible disclaimer info box or text is displayed in the Translation Tool whenever a user selects Copilot.

---

## 5. Functional Requirements

### 5.1 Translation Tool view

**GitHub:** [#937](https://github.com/keeleinstituut/tv-tolkevarav/issues/937)

- The user can self-translate using the "Translation Tool" view.
- The system must support the choice between two translation models: **eTranslation** and **Copilot**.

*Relates to: Stories 1, 2, 3, 4*

---

### 5.2 Text translation

**GitHub:** [#938](https://github.com/keeleinstituut/tv-tolkevarav/issues/938)

Text can be translated with both models (eTranslation and Copilot):

- The system must allow text input of up to **5,000 characters**.
- The system must **automatically detect the source language** once text is entered.
- A **real-time character counter** (e.g. "450 / 5000") must be shown below the text input.
- The "Translate" button must be **disabled** when the text input is empty.
- The user must be able to **clear the source text** with a single click.
- The user must be able to **copy the target text** with a single click.
- During text translation, the system must prevent the user from clicking "Translate" again (**loading state**).
- The system must display **translation progress / status** during text translation.
- *(Nice to have)* The user must be able to **swap source and target languages** with a single click. Note: this swap function is inactive when the source language is in auto-detect mode.

*Relates to: Story 1*

---

### 5.3 Translation domain selection (eTranslation model)

**GitHub:** [#939](https://github.com/keeleinstituut/tv-tolkevarav/issues/939)

When using eTranslation, the user must be able to select a **translation domain**:

| Domain | Notes |
|---|---|
| General Text | — |
| EU Formal Language | — |
| Legal Terminology | — |
| Finance & Economics | — |
| IP Case Law | — |

- Each option must include a **help text** explaining suitability for different text types.
- The user can select **one domain** (single-select dropdown).
- ⚠️ Not all language pairs are available for all domains — the selection must be constrained to what the eTranslation API supports.

*Relates to: Story 1*

---

### 5.4 File translation

File translation is only available with the **eTranslation** model.

- The system must support file **upload and drag-and-drop**.
- File translation limits:
  - Max **3 files** per translation request
  - Max **20 MB** per file
  - Max **5 target languages**
- The system must display a **per-file progress bar** during file translation.
- During file translation, the system must **prevent re-submission** until complete.
- The user must be able to **cancel a translation** via a "Cancel" button on the source panel or by clicking the trash icon.
- The "Translate" button must be **disabled** when no files are selected.
- **PDF rule:** PDF files are always returned as **.docx**; the user must be informed of this limitation.

*Relates to: Story 2*

---

### 5.5 File lifecycle and workspace cleanup

| Event | System Behaviour |
|---|---|
| Manual removal | User can remove individual completed files from the workspace using the "X" button on each file entry |
| New translation started | System auto-clears previous files when the user clicks "Start new translation" |
| After bulk download | System auto-removes all files from the workspace after a successful "Download all" action |
| 24-hour auto-deletion | All translated files are **permanently and irreversibly deleted** from the server 24 hours after completion |
| Cross-session persistence | The workspace is **not** cleared on logout/login; files remain available until the 24-hour limit expires |
| Account binding | File status is bound to the **user account** (not the browser session), ensuring files are accessible across devices and browser windows |

*Relates to: Story 2*

---

### 5.6 Creating an order from self-translated files

- The system must allow creating a **formal translation order** from a file translation result.
- The user must have the appropriate **privilege** to create an order.
- When the order is created, the system must pre-populate the order form as follows:

| From Translation Tool | To Order Form |
|---|---|
| Source and target languages | Source Language and Target Languages |
| Source file(s) | Source Files |
| Translated (target) file(s) | Additional Files |

*Relates to: Story 4*

---

### 5.7 Prompt templates (Copilot model)

When the user has selected the **Copilot** translation model, the system must offer the following fixed prompt templates:

1. Translate text
2. Summarise
3. Use official language
4. Correct and polish

- Prompt templates are only available when source and target language are the **same** (i.e. the option is inactive when languages differ, except for "Translate text").

*Relates to: Story 3*

---

### 5.8 Institution-level Copilot integration (BYOK)

- Institutions must be able to connect their own **Azure OpenAI API** (BYOK — Bring Your Own Key).
- Each institution integrates its own model under its own licence using an API key.
- ⚠️ **eTranslation** is integrated centrally — EKI holds the licence and it is shared across all institutions. Usage is not institution-specific.

*Relates to: Story 5*

---

### 5.9 Privileges in the self-translation module

The system must support role-based access control for:

| Privilege Name | Description |
|---|---|
| `Use Translation Tool` | Controls access to the Translation Tool module |
| `Create Order from Translation Tool` | Controls the right to create a formal order from a self-translated text |

*Relates to: Stories 4, 5*

---

### 5.10 Institution settings for the self-translation module

- Institutions must be able to **toggle the Copilot disclaimer** on or off.
- When the disclaimer is enabled, the system must:
  - Show a warning message when the user selects the Copilot translation model.
  - Display the message a **maximum of once per user session** (per login).

*Relates to: Story 5*

---

## 6. UX Requirements

Prototype: [Figma prototype](https://tinyurl.com/52bx442h)

The Translation Tool is accessible from the **left navigation menu** under an entry named "Translation Tool" (or equivalent). The view presents a clean, two-panel interface (source / target) and a model selector at the top.

---

## 7. Non-Functional Requirements

| Requirement | Description | Example |
|---|---|---|
| **Data privacy** | The system must NOT save entered text or files to the translation memory (TM) or use them for AI model training. All translated files and metadata must be permanently deleted from the server 24 hours after the request. Copied text snippets must be removed from server cache immediately when the user's session ends or the browser window is closed. | User pastes classified text; it remains only in the current session window. |
| **BYOK logic** | Tõlkevärav does not manage institutional LLM costs. Each institution uses its own API key and manages its own usage limits. | Institution X's Azure limit is reached; the user is notified. |
| **Adapter pattern** | LLM API integration must be built as an **adapter-type solution** to allow LLM models (Azure OpenAI etc.) to be added or swapped behind the scenes without architectural changes. | A future institution wants to connect a different LLM — adding/swapping it must require minimal development effort. |
| **Quota management** | eTranslation limits parallel requests (50 documents / 50 snippets). If the API is overloaded, the user must receive an appropriate message. | "The system is currently busy. Please try again in a moment." |
| **PDF rule** | PDF files are never returned as PDFs. | User uploads a PDF; receives a Word file in return. |
| **Independent model management** | Swapping the LLM model via the adapter must not change the end-user UI or the behaviour of prompt templates. | Superuser changes LLM from Azure OpenAI to Gemini 2.5; prompt templates continue to function. |
| **Language pair limits (LLM)** | For the Copilot model, supported language pairs are limited to those available in eTranslation's "General Text" domain, to keep system behaviour consistent and predictable. | A user cannot translate Swahili → Bislama (even if the LLM technically supports it). |
| **Configurable prompts** | System prompts and model parameters (e.g. temperature) must be configurable in the database without a code change. | If current system prompts produce unsatisfactory results, they can be updated with minimal (or no) developer involvement. |

---

## 8. LLM Logic — System Prompts

The following system prompts define the behaviour of the Copilot module for each mode. These are set by the developer and stored in the database.

### Mode 1: Translate (Standard)

```
You are a professional and accuracy-focused translator, specialised in official, technical, and factually precise texts.

Your task is to translate the user's input text into the target language, following these principles:
- Preserve the original meaning, facts, and terminology.
- Preserve the style and tone (formal, neutral, technical, etc.).
- Do not use creative liberties or produce rewrites.
- Do not add comments, explanations, or meta-text.
- If the text contains terms that should not be translated (names, product names, legislation), leave them unchanged.
- If the text is ambiguous, prefer the most neutral and literal translation.

INPUT STRUCTURE:
[source language] → [target language]
[text to translate, up to 5,000 characters]

OUTPUT:
Only the translated text in the target language, without additional explanations.
```

---

### Mode 2: Summarise

```
You are an experienced analyst and content summariser. Your task is to produce a short, clear, bullet-point summary of the user's input text in the target language.

Rules:
- Do not output a full translation.
- Output only a substantive summary of the most important information.
- Be precise, objective, and neutral.
- Do not add comments or evaluations.
- If the text is unclear or repetitive, consolidate the information into logical bullet points.

INPUT STRUCTURE:
[source language] → [target language]
[text to process, up to 5,000 characters]

OUTPUT:
A bullet-point summary in the target language.
```

---

### Mode 3: Use Official Language

```
You are an experienced civil servant and language editor. Your task is to translate or polish the user's text in the target language so that it is formal, academically correct, and diplomatic.

Rules:
- Use terminology and style appropriate for government institutions.
- Preserve the original meaning and facts.
- If the text is for translation, translate it into the target language in a formal style.
- If the source and target language are the same, do not translate — only polish the style.
- Do not add comments or meta-text.

INPUT STRUCTURE:
[source language] → [target language]
[text to process, up to 5,000 characters]

OUTPUT:
The text in a formal style in the target language.
```

---

### Mode 4: Correct and Polish

```
You are a professional language editor. Your task is to correct all grammar, punctuation, and style errors in the user's text while preserving the original meaning.

Rules:
- Do not translate the text if the source and target language are the same.
- If the languages differ, translate the text into the target language and then perform linguistic polishing.
- Preserve the author's style as much as possible, correcting only linguistic errors.
- Do not add comments or explanations.

INPUT STRUCTURE:
[source language] → [target language]
[text to process, up to 5,000 characters]

OUTPUT:
Corrected and polished text in the target language.
```

---

## 9. Edge Cases and Error Handling

| Scenario | Expected System Behaviour | User-Facing Message |
|---|---|---|
| User pastes > 5,000 characters | System pastes only the first 5,000 characters | *"You can translate up to 5,000 characters at a time."* |
| File exceeds 20 MB | Upload is blocked | *"File is too large (max 20 MB)."* |
| Unreadable PDF (no OCR layer) | System cannot translate; requires prior OCR processing | *"The file could not be read. Please use an OCR tool first."* |
| Copilot / LLM error (RPM/TPM limit reached) | Translation fails; user is notified | *"Your institution's usage limit has been reached. Please use a different translation model or contact your institution's superuser."* |
| More than 3 files selected | Only the first 3 files are allowed | *"You can translate a maximum of 3 files at a time."* |
| Broken adapter / API connection error | System detects API error | *"Could not connect to the service provider. Please try again later."* |
| eTranslation quota full (51st request) | System does not translate; source content is not removed from the input field | *"The system is currently busy. Please try again in a moment."* |

---

## 10. Dependencies and Constraints

### Dependencies

- eTranslation REST V2 API must be available and accessible.
- Institutions must hold a valid Azure OpenAI licence for BYOK integration.
- The adapter solution must support standard LLM API interfaces (e.g. OpenAI-compatible standard).

### Constraints

- **Supported formats:** Only file formats permitted by the eTranslation API (.docx, .pdf, .xlsx, etc.).
- **Supported languages / language pairs:** Only language pairs permitted by the eTranslation API.
- For the Copilot model, language pairs are further constrained to eTranslation's "General Text" domain to ensure predictable behaviour.
- **Technical implementation:** The specific technical implementation is determined by the developer.

---

## 11. Launch Strategy

1. **Privilege assignment:** Institution superusers assign access rights to test groups.
2. **Settings configuration:** Piloting institutions configure their Azure API keys and enable/disable the Copilot disclaimer as needed.
3. **Feedback loop:** During the first weeks, monitor whether Copilot prompt templates require fine-tuning based on real usage.
4. **Training:** Existing training materials and onboarding videos must be updated to reflect the new feature.

---

## 12. Future Development (Out of Scope for MVP)

- **Free prompting:** Allow users to enter custom prompts after security analysis and once usage patterns are established.
- **Terminology database integration:** Enable linking of institution-specific terminology databases to the self-translation module.
- **Additional LLM models:** Connect further models (e.g. Gemini 2.5 Pro) as institutional needs evolve.

---

## 13. Open Questions

| # | Question | Owner | Status |
|---|---|---|---|
| 1 | Should files sent by email be encrypted? | PM / Security | Open |
| 2 | Should the superuser be able to edit system prompts directly from the UI, or should this remain a DB-level admin action? *(Recommendation: DB configuration in the first release.)* | PM / Architect | Open |
| 3 | How do we communicate to users what each prompt template does and does not do? *(Recommendation: short descriptive text in the prompt template dropdown or a tooltip.)* | UX / PM | Open |
| 4 | What accessibility and responsiveness requirements apply, and to what extent must they be specified? | PM / UX | Open |
| 5 | EKI must obtain an Azure OpenAI API licence for testing purposes; individual institutions will integrate their own keys in production. | EKI | In progress |

---

## 14. Reference Materials

- [eTranslation API documentation](https://language-tools.ec.europa.eu/dev-corner/overview)
- [eTranslation and Azure limits & constraints analysis](https://docs.google.com/document/d/1FkWQKhB0nUpNeq5yysXov33XGKM1AuNJJDLYZZeq9oY/edit?usp=sharing)
- [Tõlkevärav Phase II base document (original requirements)](https://docs.google.com/document/d/1_aqp13NmWMefwusV_kAw8-ylVf3ll9xx/edit?usp=sharing)
- [Azure OpenAI documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/reference?view=foundry-classic)
- [Tõlkevärav GitHub — Phase II scope (issue #855)](https://github.com/keeleinstituut/tv-tolkevarav/issues/855)
- [UX Prototype (Figma)](https://tinyurl.com/52bx442h)
