# Africa Forward Insights (`africa-forward-insights`)

ვებ-პლატფორმა **Africa Forward Insights**-ისთვის (`https://africaforwardinsights.github.io/africa-forward-insights/`) — დამოუკიდებელი აფრიკული ბიზნეს-ანალიტიკისა და ხედვების პლატფორმა, რომელიც იკვლევს ბაზრებს, ვაჭრობას, ინვესტიციებს, ლოგისტიკასა და კავშირებს აფრიკის მასშტაბით (აღმოსავლეთ აფრიკაზე განსაკუთრებული აქცენტით) და აერთიანებს Pages CMS-ის Newsroom-სა და 6-საათიანი სინქრონიზაციის მოდელს.

## ძირითადი სექციები და ფუნქციონალი

* **ჰერო და შესავალი ბლოკი (`#home`, `.intro-strip`):** პლატფორმის ხედვა, სწრაფი გადასვლის ღილაკები (`Discover AFI`, `Research Services`) და ძირითადი პრიორიტეტები (`Africa-wide perspective`, `East Africa priority`, `Independent insights`).
* **შესახებ (`#about`):** AFI-ის მისია და პრინციპი (*„Insight builds trust. Trust builds connections. Connections create opportunity.“*).
* **ფოკუს-მიმართულებები (`#focus`):** 6 ძირითადი ბარათი (`.focus-grid`) — `01 / Markets`, `02 / Investment`, `03 / Trade`, `04 / Connectivity`, `05 / Tourism`, `06 / Development`.
* **ფასიანი კვლევითი სერვისები (`#services`):** 6 საკომისიო კვლევის შეთავაზება (`.services-grid`) ელფოსტაზე მოთხოვნის ბმულებით (`africaforwardinsights@gmail.com`) — *Market Entry & Opportunity Brief*, *Trade Corridor & Logistics Diagnostic*, *Sector & Value-Chain Mapping*, *Investment Climate & Risk Landscape*, *Counterparty & Ecosystem Mapping* და *Bespoke Executive Briefing*.
* **Insights & Analysis (`#insights`):** სარედაქციო თემა *East Africa’s Trade Corridors: A Regional Perspective* და კონტაქტის ბმული (`africaforwardinsights.media@gmail.com`).
* **AFI Newsroom (`#newsroom`):**
  * `.feed-cycle-box`: `Unified Feed Stand-By · 6h Cycle` ბეიჯი, `Last sync` / `Next 6h cycle` დროის მაჩვენებელი (12-საათიანი ფორმატით, `#afiFeedSyncTime`) და `Refresh (6h Sync)` ღილაკი (`triggerAFISixHourSync(true)`), 6-საათიანი (`6 * 60 * 60 * 1000` ms) ციკლით (`afiFeedCycle_6h_v1`).
  * `.feed-standby-card`: სტატუსის ბლოკი ინგლისურ ენაზე (`No approved records are currently loaded.`) სერვერული წყაროების (UN Tourism, World Bank, AfDB, UNCTAD, UN, ITC and official tourism agencies) 6-საათიანი არხის და კატეგორიების (`Categories: A. Global Economy & Business · B. Tourism & Travel · C. East Africa & Georgia`) მითითებით.
  * `#afiNewsGrid`: GitHub API-დან (`content/posts`, `main` ტოტი) Pages CMS Markdown პოსტების დინამიკური ჩატვირთვა, YAML front matter-ის პარსინგი, Markdown-ის HTML-ად გარდაქმნა და სურათების fallback-ები.
  * `Editorial login ↗` ბმული (`https://app.pagescms.org/`).
* **African Market Monitor (`#markets`):** 3 რეგიონული მიმართულება (*East Africa*, *West & Central Africa*, *North & Southern Africa*).
* **Reports & Publications (`#publications`):** 3 პუბლიკაციის მიმართულება (*Market Briefings*, *Sector Notes*, *Special Reports*) და სარედაქციო სტანდარტების ბლოკი.
* **Geographic Perspective (`#regions`):** პან-აფრიკული ხედვა, East Africa in Focus ბლოკი და 6 რეგიონული ჩამონათვალი.
* **How We Think (`#approach`):** 3-საფეხურიანი მიდგომა (`01 / Understand`, `02 / Connect`, `03 / Advance`).
* **კონტაქტი და ფუტერი (`#contact`, `footer`):** ელფოსტები (`africaforwardinsights@gmail.com`, `africaforwardinsights.media@gmail.com`), LinkedIn, Facebook, X, ლოგო (`grok_1793732848049.jpg`) და რესპონსიული ნავიგაციის მენიუ.

## ფაილები და აქტივები

პროექტი იყენებს `index.html` ფაილს, `content/posts/*.md` პოსტებს და აქტივებს:
* `grok_1793732848049.jpg` — Favicon და Brand Logo
* `content/posts/*.md` — Pages CMS-ის პუბლიკაციები GitHub რეპოზიტორიუმში (`africaforwardinsights/africa-forward-insights`)
* პოსტების სურათები (პირველადი გზა, საიტის ძირითადი დირექტორია `/africa-forward-insights/` და `/africa-forward-insights/assets/uploads/`)

## გაშვება და გამოქვეყნება

1. განათავსეთ `index.html`, `grok_1793732848049.jpg` და `content/posts/` საქაღალდე რეპოზიტორიუმში.
2. გამოაქვეყნეთ **GitHub Pages**-ის საშუალებით (`Settings → Pages → Deploy from a branch`, `main`) და საჭიროებისამებრ მართეთ პოსტები **Pages CMS**-ში (`https://app.pagescms.org/`).

## კონტაქტი

* **ზოგადი მოთხოვნები:** `africaforwardinsights@gmail.com`
* **მედია და პუბლიკაციები:** `africaforwardinsights.media@gmail.com`
* **სოციალური არხები:** LinkedIn (`africa-forward-insights`), Facebook, X (`@AFIInsights`)
