# JobHunter — приложение по поиску работы на основе AI.

Репозиторий содержит документацию по разработке приложения JobHunter.

JobHunter — это приложение по поиску работы на основе AI, выполняющий поиск вакансий из разных источников. JobHunter создается для Digital-специалистов, в частности, ищущих работу через Telegram.

## Ключевые возможности JobHunter:

- **Поиск и фильтрация вакансий:** по заданным пользователем параметрам, AI-поиск.
- **Просмотр и оценка вакансий:** карточки вакансий, контакты работодателей, проверка соответствия навыкам, оценка риска мошенничества, комплексная оценка соответствия вакансии и профиля (резюме), генерация сопроводительных писем.
- **Обратная связь по вакансиям:** оценка релевантности и жалобы на спам или мошенничество.
- **Личный кабинет соискателя:** управление профилем, персональными фильтрами, избранными вакансиями и согласием на обработку персональных данных; загрузка файлов резюме.
- **Персональная доставка вакансий:** регулярные дайджесты и уведомления о новых предложениях в мессенджере.
- **Сбор и обработка данных:** сбор публикаций из разных источников (Telegram, работные сайты) с антифрод-проверкой и анализом риска мошенничества.
- **Администрирование:** управление источниками публикаций вакансий, правилами фильтрации, учётными записями, обратной связью, системными оповещениями; модерация вакансий.
- **Отчётность и аналитика:** сбор метрик, отчёты по KPI, регуляторная отчётность, интеграция с BI системой.

## Стек

- **Frontend:** web, Telegram chatbot.
- **Backend:** Python (FastAPI, Telethon).
- **Data Layer:** PostgreSQL. 

# JobHunter — an AI-powered job search app.

This repository contains documentation on the development of the JobHunter app.

JobHunter is an AI-powered job search app that searches for job openings from various sources. JobHunter is designed for digital professionals, particularly those looking for work via Telegram.

## Key Features of JobHunter:

- **Search and filter job openings:** based on user-specified parameters, AI-powered search.
- **Viewing and evaluating job listings:** job listings, employer contact information, skill match verification, fraud risk assessment, comprehensive evaluation of the match between the job listing and the user’s profile (resume), and cover letter generation.
- **Feedback on job postings:** relevance assessment and reports of spam or fraud.
- **Job seeker’s personal account:** managing your profile, personal filters, favorite job postings, and consent to the processing of personal data; uploading resume files.
- **Personalized Job Delivery:** Regular digests and notifications about new job offers via messenger.
- **Data Collection and Processing:** Collection of job postings from various sources (Telegram, job sites) with anti-fraud checks and fraud risk analysis.
- **Administration:** managing job posting sources, filtering rules, user accounts, feedback, and system notifications; moderating job postings.
- **Reporting and Analytics:** collecting metrics, KPI reports, regulatory reporting, and integration with the BI system.

## Tech Stack

- **Frontend:** web, Telegram chatbot.
- **Backend:** Python (FastAPI, Telethon).
- **Data Layer:** PostgreSQL.

## License

© 2026 Alex Z. All rights reserved.

This repository is published for portfolio and
professional demonstration purposes.
No license is granted for reuse of its content.