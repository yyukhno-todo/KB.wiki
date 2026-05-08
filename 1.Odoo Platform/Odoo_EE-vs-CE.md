
### Разница между CE и EE:

- **Community Edition (CE)** предоставляет бесплатные модули с базовой функциональностью.
- **Enterprise Edition (EE)** расширяет функциональность за счет дополнительных платных модулей и интеграций.


- [Odoo 17 Community Editions](CE/README.md)
- [Odoo 17 Enterprise Editions](EE/README.md)

---

Комплексная модульная система управления ресурсами предприятия (CRM/ERP/etc.) с открытым исходным кодом.

# Core Modules

В Odoo "Core Modules" (ядро системы) включают в себя основные модули, которые поставляются вместе с платформой и обеспечивают базовую функциональность для управления бизнесом. Они доступны в разных версиях и могут варьироваться между **Community Edition (CE)** и **Enterprise Edition (EE)**. Вот список основных модулей:


### **1. Управление продажами и CRM**

- **[Sales (Продажи)](Module-Odoo-Sales.md)** – Модуль для управления продажами и предложениями. (_CE, EE_)
- **[CRM (Управление взаимоотношениями с клиентами)](Module-Odoo-CRM.md)** – Для отслеживания потенциальных клиентов, сделок и анализа продаж. (_CE, EE_)
- **[Subscriptions (Подписки)](Module-Odoo-Subscriptions.md)** – Для управления подписными услугами. (_EE_)



### **2. Управление финансами**

- **[Accounting (Бухгалтерия)](Module-Odoo-Accounting.md)** – Полный бухгалтерский модуль. (_EE_, базовые функции в _CE_)
- **[Invoicing (Счета)](Module-Odoo-Invoicing.md)** – Упрощённое управление счетами-фактурами. (_CE, EE_)
- **[Expenses (Расходы)](Module-Odoo-Expenses.md)** – Для учета и возмещения расходов сотрудников. (_CE, EE_)



### **3. Операции и логистика**

- **[Inventory (Склад)](Module-Odoo-Inventory.md)** – Управление запасами, включая учет и перемещение. (_CE, EE_)
- **[Purchase (Закупки)](Module-Odoo-Purchase.md)** – Управление закупочными заказами. (_CE, EE_)
- **[Manufacturing (Производство)](Module-Odoo-Manufacturing.md)** – Для управления производственными процессами. (_CE, EE_)
- **[Maintenance (Техническое обслуживание)](Module-Odoo-Maintenance.md)** – Планирование и контроль технического обслуживания оборудования. (_CE, EE_)
- **[Repairs (Ремонт)](Module-Odoo-Repairs.md)** – Управление ремонтами оборудования. (_CE, EE_)



### **4. Управление персоналом**

- **[Employees (Сотрудники)](Module-Odoo-Employees.md)** – Базовая информация о сотрудниках. (_CE, EE_)
- **[Recruitment (Рекрутинг)](Module-Odoo-Recruitment.md)** – Для найма сотрудников. (_EE_)
- **[Time Off (Отпуска)](Module-Odoo-Time-Off.md)** – Управление отпусками сотрудников. (_CE, EE_)
- **[Payroll (Зарплата)](Module-Odoo-Payroll.md)** – Расчет заработной платы (локализованные версии). (_EE_)
- **[Appraisal (Оценка сотрудников)](Module-Odoo-Appraisal.md)** – Оценка и отзывы. (_EE_)



### **5. Проекты и задачи**

- **[Project (Проекты)](Module-Odoo-Project.md)** – Управление проектами и задачами. (_CE, EE_)
- **[Timesheets (Табели учета рабочего времени)](Module-Odoo-Timesheets.md)** – Учет времени, затраченного на задачи. (_CE, EE_)
- **[Field Service (Выездное обслуживание)](Module-Odoo-Field%20Service.md)** – Управление задачами на выезде. (_EE_)


### **6. Электронная коммерция и маркетинг**

- **[Module-Odoo-eCommerce](Module-Odoo-eCommerce.md)** – Создание и управление интернет-магазинами. (_EE_)
- **[Website (Сайт)](Module-Odoo-Website.md)** – Инструменты для разработки и управления веб-сайтами. (_CE, EE_)
- **[Email Marketing (Email-маркетинг)](Module-Odoo-Email-Marketing.md)** – Создание email-рассылок. (_CE, EE_)
- **[Marketing Automation (Автоматизация маркетинга)](Module-Odoo-Marketing-Automation.md)** – Автоматизация маркетинговых кампаний. (_EE_)
- **[Social Marketing Marketing (Социальный маркетинг)](Module-Odoo-Social-Marketing.md)** – Управление социальными сетями. (_EE_)
- **[Events (События)](Module-Odoo-Events.md)** – Управление мероприятиями. (_CE, EE_)



### **7. Услуги и клиентская поддержка**

- **[Module-Odoo-Helpdesk](Module-Odoo-Helpdesk.md)** – Управление запросами клиентов. (_EE_)
- **[Module-Odoo-Live-Chat](Module-Odoo-Live-Chat.md)** – Чат для взаимодействия с клиентами в реальном времени. (_CE, EE_)



### **8. Документооборот**

- **[Documents (Документы)](Module-Odoo-Documents.md)** – Хранение, организация и совместное использование файлов. (_EE_)
- **[Sign (Электронные подписи)](Module-Odoo-Sign.md)** – Управление документами с электронной подписью. (_EE_)



### **9. Прочие модули**

- **[Studio (Конструктор приложений)](Module-Odoo-Studio.md)** – Для создания и настройки модулей без программирования. (_EE_)
- **[IoT (Интернет вещей)](Module-Odoo-IoT.md)** – Интеграция с IoT-устройствами. (_EE_)
- **[Module Odoo.KnowledgeKnowledge (База знаний)](Module%20Odoo.KnowledgeKnowledge%20(База%20знаний))** – Создание базы знаний для сотрудников. (_EE_)


---

## Tag Links

- [Python](../2.Development/Python/README.md) - Внутрішньою мовою программування Odoo є Python. Більшість самої платформи створено на Pythton + критичні модулі на C++
