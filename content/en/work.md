---
title: "Work"
description: "Portfolio of software projects: TenderWolf - European tender aggregation platform, and Fiscalo - Belgian calculation tool for the remuneration of company directors."
---

## TenderWolf

TenderWolf aggregates government tenders from across Europe into one search engine. Thousands of tenders come in daily from Belgium, France, Luxembourg, and the Netherlands, including Belgian municipal decisions that precede formal tenders. The rest of the EU is covered through the European tender platform.

Search is fuzzy and extends into specification documents. Filters are plentiful: location, deadline, procedure, sector, selection criteria, and dozens of other combinations. Results are sorted based on tenders you follow or mark as interesting. For a quick overview: AI summaries of tender documents and technical specifications are available.

Companies use TenderWolf to find tenders to bid on. Governments use it to find inspiration from similar tenders by other agencies.

Technically, the platform runs on scraping cycles that must execute reliably every hour. Tenders arrive in all kinds of formats. A dedicated parsing layer routes each document to the right processor based on its file type. The challenge lies in processing that multitude of formats from different sources in a structured, maintainable way.

**[tenderwolf.com](https://tenderwolf.com)**

## Fiscalo

Fiscalo, now Securex's Business Owner Tool, calculates the remuneration of company directors who pay themselves a salary from their own company. The full fiscal situation is taken into account: salary configuration with all its components, family composition, social contributions, company tax, personal income tax, pension accrual. Users can generate different scenarios and compare them.

The target audience is accountants, who use it to advise their clients on complex matters.

Technically, the challenge is translating Belgian tax law into maintainable code. The legislation is complex, and the calculations are not always logically structured. The art is keeping that complexity from bleeding into the code.

In 2025, Securex, one of Belgium's largest payroll and HR service providers, acquired Fiscalo along with its team. Over the following year we rebuilt it into Securex's Business Owner Tool: part of the MySecurex portal, free for partner accountants, and connected directly to Securex's payroll engine and social insurance fund. In the process, the focus shifted from tax optimization to the remuneration itself.

**[securex.be/nl/accountants/bedrijfsleiderstool](https://www.securex.be/nl/accountants/bedrijfsleiderstool)**
