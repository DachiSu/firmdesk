# 🗂️ FirmDesk: Private AI Assistant for Tax Firms

**An AI assistant for accounting and tax firms of 10 to 100 people that runs on the firm's own machine, and nothing that
identifies a client reaches the AI model.** It drafts client letters in the firm's own voice, explains IRS and state
notices and drafts the reply, answers staff questions from the firm's own procedures, and writes the information
security plan every tax preparer must keep.

<p align="center">
  <img src="https://img.shields.io/badge/tests-138%20passing-22c55e?style=flat-square" alt="138 tests passing" />
  <img src="https://img.shields.io/badge/Python-app-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Claude-API-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude API" />
  <img src="https://img.shields.io/badge/client%20data-stays%20local-0f766e?style=flat-square" alt="Client data stays local" />
</p>

<p align="center">
  <img src="assets/firmdesk-draft.webp" alt="New draft screen: pick a client email or letter, and a panel shows what the gate will protect before anything is sent" />
</p>
<p align="center"><sub>New draft: before anything is sent, a panel shows which client details the gate will protect.
Screens use a fictional firm, Northgate Tax &amp; Advisory.</sub></p>

---

## 🔍 What it does

- **Drafts client letters and emails** in the firm's own voice and letterhead.
- **Explains IRS and state notices** in plain words and drafts the reply.
- **Answers staff questions** from the firm's own procedures.
- **Writes the written information security plan** every tax preparer must keep, from a short questionnaire.

## 🔒 How client data stays private

- Before any text leaves the machine, a gate swaps names, Social Security numbers, EINs, account numbers, addresses and
  more for placeholders. The real values go back in locally when the answer returns.
- An AI use log records who used which feature, which model, how many identifiers were protected and what it cost. It
  stores counts, never content.
- Roles, two-step sign-in, encryption at rest and a tamper-evident audit log, covered by **138** automated tests.

---

## 🖥️ Screens

| | |
|---|---|
| ![Library screen: the firm profile and a letterhead preview written in the firm's voice](assets/firmdesk-library.webp) | ![Security plan screen: a questionnaire that generates the firm's written information security plan](assets/firmdesk-policy.webp) |
| **Library**: the firm profile and its letterhead, in the firm's voice | **Security plan**: a questionnaire that writes the firm's plan |
| ![Sign-in screen](assets/firmdesk-login.webp) | ![New draft screen](assets/firmdesk-draft.webp) |
| **Sign-in**: roles and two-step sign-in | **New draft**: what the gate protects, before it's sent |

---

## 🛠 Built with

`Python` · `Claude API` · `Pydantic` · `cryptography` · `python-docx`

🔒 Project showcase: the source code is private. Happy to walk through it on a call.

[Portfolio](https://dachisu.github.io/#firm) · [GitHub profile](https://github.com/DachiSu)
