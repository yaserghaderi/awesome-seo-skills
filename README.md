# Awesome SEO Skills

[فارسی](#فارسی) · [English](#english)

## فارسی

مجموعه‌ای از اسکیل‌های کاربردی هوش مصنوعی برای متخصصان سئو، توسعه‌دهندگان و مدیران وب‌سایت؛ بدون الزام به خرید اشتراک ابزارهای پولی سئو.

### اسکیل‌های موجود

| اسکیل | کاربرد | وضعیت |
| --- | --- | --- |
| [سئوی تکنیکال](skills/technical-seo/SKILL.md) | پیاده‌سازی سئو در کد سایت و پنل مدیریت | منتشر شده؛ تست عملی در انتظار انجام |

این اسکیل برای سایت‌های فروشگاهی، شرکتی و خبری طراحی شده و به فریم‌ورک خاصی محدود نیست. امکانات آن شامل مدیریت آدرس‌ها، متاتگ‌ها، اسکیما، سایت‌مپ، robots.txt، کنونیکال، رندرینگ، هدینگ‌ها، تصاویر، سرعت، لینک‌سازی داخلی، خطاهای ۴۰۴ و اتصال ابزارهای گوگل است.

[جزئیات الزامات فنی](skills/technical-seo/references/requirements.md)

### نصب و استفاده

ریپو را با دستور زیر دریافت کنید:

```bash
git clone https://github.com/yaserghaderi/awesome-seo-skills.git
```

 پوشه کامل اسکیل را همراه با references در مسیر اسکیل‌های ابزار خود کپی کنید. مسیرهای رایج پروژه برای Codex و Claude Code به‌ترتیب `.agents/skills/` و `.claude/skills/` هستند؛ مستندات نسخه نصب‌شده را بررسی کنید.

پرامپت پیشنهادی:

> با استفاده از اسکیل technical-seo پروژه من را بررسی کن، امکانات موجود و کمبودها را مشخص کن، برنامه اصلاح ارائه بده و پس از تأیید، تغییرات را پیاده‌سازی و نتایج واقعی تست را گزارش کن.

ابتدا در محیط توسعه کار کنید و پیش از انتشار تغییرات را بازبینی کنید. سازگاری عملی با ابزارها هنوز آزمایش نشده است. هزینه مدل هوش مصنوعی و سرویس‌های اختیاری جداست.

### مشارکت

پیشنهاد اسکیل جدید، گزارش خطا و Pull Request پذیرفته می‌شود. منبع، مجوز، وابستگی‌ها و نتایج تست را شفاف اعلام کنید. عمومی بودن ریپو به‌تنهایی به معنی مجوز متن‌باز نیست.

---

## English

A growing collection of practical AI agent skills for SEO specialists, developers, and website owners — without mandatory paid SEO tools or API subscriptions.

## Skills

| Skill | What it does | Status |
| --- | --- | --- |
| [Technical SEO](skills/technical-seo/SKILL.md) | Implements technical SEO in website code and admin panels | Published · runtime testing pending |

### Technical SEO

Designed for existing and new websites, including e-commerce, corporate and editorial sites. It adapts to the existing technology stack.

- Editable URLs, metadata, canonical tags and structured data
- XML sitemaps, robots.txt and crawler controls
- Rendering, semantic HTML, headings and image optimization
- Lighthouse, PageSpeed Insights and Core Web Vitals
- Internal links, breadcrumbs, broken links and redirects
- Search Console, Analytics and launch indexing controls

[Full requirements](skills/technical-seo/references/requirements.md)

## Quick start

Clone the repository:

```bash
git clone https://github.com/yaserghaderi/awesome-seo-skills.git
```

Copy the entire `skills/technical-seo` directory, including its references, into the skill directory supported by your agent. For project-local installation, commonly used paths are `.agents/skills/` for Codex and `.claude/skills/` for Claude Code. Check your installed agent's documentation if these paths differ.

Example prompt:

> Use the technical-seo skill to inspect my website project. Identify existing SEO features and missing requirements, propose a plan, then implement the approved changes and report actual test results.

Start with a development branch. Review changes before deployment. The skill does not guarantee rankings, indexing, or performance scores.

## Compatibility and cost

The skill uses Markdown instructions and does not require a paid SEO API. Codex and Claude Code are intended targets; end-to-end compatibility has not yet been verified. Optional Google integrations require appropriate account access and authorization. Agent subscriptions, model usage and hosting costs are separate.

## Roadmap

Potential additions (not yet published): internal linking, keyword research, competitor analysis, traffic diagnostics and structured data skills.

## Contributing

Issues and pull requests are welcome. Include the upstream source and license for third-party skills, installation instructions, dependencies, supported agents and reproducible test results. Do not submit secrets or proprietary customer data. Clearly distinguish tested features from proposed features.

## License

Check the repository and individual skill files for applicable license terms. Public visibility alone does not grant an open-source license; third-party material must retain its applicable license.
