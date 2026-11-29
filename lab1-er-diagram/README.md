# Лабораторна робота 1: Збір вимог та розробка схеми ER

## 1. Ролі та процес збору вимог
| Етап | Зацікавлена сторона (грає роль) | Аналітик (ставить питання) |
|---|---|---|
| Інтерв'ю 1: продажі, клієнти, відвідування | Семенюк Ліліана — менеджер мережі | Слив'юк Вікторія |
| Інтерв'ю 2: розклад, тренери, групові заняття | Слив'юк Вікторія — адміністратор клубу | Семенюк Ліліана |

Повні нотатки інтерв'ю — у файлі [docs/interview-notes.md](docs/interview-notes.md).

## 2. Короткий виклад вимог
### 2.1 Призначення системи
Система обслуговує мережу фітнес-клубів у кількох містах: веде облік клієнтів, продаж абонементів і оплат, відвідувань клубів, а також розклад групових занять і запис клієнтів на них.

### 2.2 Потреби зацікавлених сторін
- **Менеджер мережі:** бачити продажі абонементів, виручку та завантаженість клубів.
- **Адміністратор клубу:** реєструвати клієнтів, продавати абонементи, фіксувати вхід/вихід, складати розклад.
- **Тренер:** бачити свої заняття та список записаних.
- **Клієнт:** купувати абонемент, записуватися на заняття та скасовувати запис.

### 2.3 Дані, які потрібно зберігати
Клуби та їхні зали; клієнти; тарифні плани; куплені абонементи; оплати; відвідування клубів; тренери; види занять; заняття в розкладі; записи клієнтів на заняття.

### 2.4 Операції (завдання користувачів)
1. Зареєструвати нового клієнта.
2. Продати абонемент і прийняти оплату (одним платежем або частинами).
3. Зафіксувати вхід (check-in) і вихід (check-out) клієнта в клубі.
4. Створити заняття в розкладі (вид, тренер, зал, час).
5. Записати клієнта на заняття / скасувати запис / позначити відвідування.
6. Звіти: виручка за період, найпопулярніші заняття, завантаженість клубів за годинами, активні абонементи.

### 2.5 Бізнес-правила
| № | Правило |
|---|---|
| BR1 | Телефон і email клієнта та тренера унікальні. |
| BR2 | Клієнту має бути щонайменше 16 років на дату реєстрації. |
| BR3 | Клієнт може мати багато абонементів (історія), але **не більше одного активного** одночасно. |
| BR4 | `end_date` абонемента > `start_date`; базово `end_date = start_date + duration_days` плану. |
| BR5 | Статус абонемента: `active`, `frozen`, `expired`, `cancelled`. |
| BR6 | `visit_limit = NULL` означає безлімітний план; інакше кількість відвідувань за абонементом не може його перевищувати. |
| BR7 | Якщо `all_clubs_access = false`, клієнт може відвідувати лише свій домашній клуб. |
| BR8 | Сума платежу > 0; сума всіх платежів за абонемент не перевищує ціну плану. Абонемент без жодного платежу не існує. |
| BR9 | Ціна плану > 0, тривалість > 0 днів. |
| BR10 | `check_out` > `check_in` (або `check_out` порожній, поки клієнт у клубі). |
| BR11 | max_participants заняття ≤ capacity залу. |
| BR12 | Кількість записів зі статусом booked/attended на заняття ≤ max_participants. |
| BR13 | Записатися на заняття можна лише з активним абонементом на дату заняття; один клієнт — один запис на одне заняття. |
| BR14 | Скасувати запис можна не пізніше ніж за 2 години до початку. |
| BR15 | Тренер і зал не можуть мати два заняття, що перетинаються в часі. |
| BR16 | Тренер проводить заняття лише в залах свого клубу. |

## 3. ER-діаграма
Нотація Crow's Foot: `||` — рівно один, `o{` — нуль або багато, `|{` — один або багато.

```mermaid
erDiagram
    CLUB ||--o{ ROOM : "має"
    CLUB ||--o{ TRAINER : "працевлаштовує"
    CLUB ||--o{ MEMBER : "є домашнім для"
    CLUB ||--o{ VISIT : "приймає"
    MEMBER ||--o{ MEMBERSHIP : "купує"
    MEMBERSHIP_PLAN ||--o{ MEMBERSHIP : "визначає умови"
    MEMBERSHIP ||--|{ PAYMENT : "оплачується"
    MEMBER ||--o{ VISIT : "здійснює"
    CLASS_TYPE ||--o{ CLASS_SESSION : "є типом для"
    TRAINER ||--o{ CLASS_SESSION : "проводить"
    ROOM ||--o{ CLASS_SESSION : "є місцем для"
    MEMBER ||--o{ BOOKING : "робить"
    CLASS_SESSION ||--o{ BOOKING : "містить"

    CLUB { int club_id PK
        string name
        string city
        string address
        string phone
        time open_time
        time close_time }
    ROOM { int room_id PK
        int club_id FK
        string name
        string room_type
        int capacity }
    MEMBER { int member_id PK
        int home_club_id FK
        string first_name
        string last_name
        date birth_date
        string phone UK
        string email UK
        date registered_at }
    MEMBERSHIP_PLAN { int plan_id PK
        string name UK
        int duration_days
        decimal price
        int visit_limit
        boolean all_clubs_access }
    MEMBERSHIP { int membership_id PK
        int member_id FK
        int plan_id FK
        date start_date
        date end_date
        string status }
    PAYMENT { int payment_id PK
        int membership_id FK
        decimal amount
        datetime paid_at
        string method }
    VISIT { int visit_id PK
        int member_id FK
        int club_id FK
        datetime check_in
        datetime check_out }
    TRAINER { int trainer_id PK
        int club_id FK
        string first_name
        string last_name
        string phone UK
        string email UK
        string specialization
        date hired_at }
    CLASS_TYPE { int class_type_id PK
        string name UK
        string description
        int duration_min
        string level }
    CLASS_SESSION { int session_id PK
        int class_type_id FK
        int trainer_id FK
        int room_id FK
        datetime starts_at
        int max_participants }
    BOOKING { int booking_id PK
        int member_id FK
        int session_id FK
        datetime booked_at
        string status }
```
Картинка діаграми: ![ER-діаграма](diagrams/er-diagram.png)
Редагована версія: [diagrams/er-diagram.drawio](diagrams/er-diagram.drawio)


## 4. Сутності та атрибути
Позначення: PK — первинний ключ, FK — зовнішній ключ, UK — унікальне значення.
- **CLUB** (клуб): club_id (PK), name, city, address, phone, open_time, close_time
- **MEMBER** (клієнт): member_id (PK), home_club_id (FK → CLUB), first_name, last_name, birth_date, phone (UK), email (UK), registered_at
- **MEMBERSHIP_PLAN** (тарифний план): plan_id (PK), name (UK), duration_days, price, visit_limit (NULL = безліміт), all_clubs_access
- **MEMBERSHIP** (куплений абонемент): membership_id (PK), member_id (FK → MEMBER), plan_id (FK → MEMBERSHIP_PLAN), start_date, end_date, status
- **PAYMENT** (оплата): payment_id (PK), membership_id (FK → MEMBERSHIP), amount, paid_at, method
- **VISIT** (відвідування клубу): visit_id (PK), member_id (FK → MEMBER), club_id (FK → CLUB), check_in, check_out
- **ROOM** (зал): room_id (PK), club_id (FK → CLUB), name, room_type, capacity
- **TRAINER** (тренер): trainer_id (PK), club_id (FK → CLUB), first_name, last_name, phone (UK), email (UK), specialization, hired_at
- **CLASS_TYPE** (вид заняття): class_type_id (PK), name (UK), description, duration_min, level
- **CLASS_SESSION** (заняття в розкладі): session_id (PK), class_type_id (FK → CLASS_TYPE), trainer_id (FK → TRAINER), room_id (FK → ROOM), starts_at, max_participants
- **BOOKING** (запис на заняття): booking_id (PK), member_id (FK → MEMBER), session_id (FK → CLASS_SESSION), booked_at, status

## 5. Зв'язки
- **CLUB — MEMBER (1:N).** Кожен клієнт має один домашній клуб, а в клубі може бути багато клієнтів.
- **CLUB — VISIT (1:N).** Кожне відвідування відбувається в одному клубі, а клуб приймає багато відвідувань.
- **MEMBER — VISIT (1:N).** Клієнт може прийти в клуб багато разів або жодного.
- **MEMBER — MEMBERSHIP (1:N).** Клієнт за весь час може купити багато абонементів, а кожен абонемент належить одному клієнту.
- **MEMBERSHIP_PLAN — MEMBERSHIP (1:N).** Один тарифний план купують багато клієнтів, а кожен абонемент створено за одним планом.
- **MEMBERSHIP — PAYMENT (1:N, обов'язково хоча б один).** Абонемент оплачується одним або кількома платежами (розстрочка), а кожен платіж стосується одного абонемента.
- CLUB — ROOM (1:N). У клубі може бути багато залів, а кожен зал належить одному клубу.
- CLUB — TRAINER (1:N). Тренер працює в одному клубі, а в клубі може працювати багато тренерів.
- CLASS_TYPE — CLASS_SESSION (1:N). Один вид заняття (наприклад, йога) має багато занять у розкладі.
- TRAINER — CLASS_SESSION (1:N). Тренер веде багато занять, а кожне заняття веде один тренер.
- ROOM — CLASS_SESSION (1:N). У залі проходить багато занять, а кожне заняття — в одному залі.
- MEMBER — CLASS_SESSION (M:N через BOOKING). Клієнт може записатися на багато занять, а на одне заняття записується багато клієнтів. Тому є окрема сутність BOOKING, яка зберігає сам запис: хто, на яке заняття, коли записався і статус.

## 6. Припущення та обмеження
1. Тренер працює лише в одному клубі (спрощення).
2. Спеціалізація тренера зберігається текстом; за потреби її можна винести в окремий зв'язок TRAINER — CLASS_TYPE.
3. Час закінчення заняття не зберігається, бо його можна обчислити: `starts_at + duration_min`.
4. Заморожування абонемента позначається лише статусом `frozen`, історія заморожувань не ведеться.
5. Сума оплати зберігається в PAYMENT, бо через знижки вона може відрізнятися від ціни плану.
6. Персональні тренування, магазин і зарплати тренерів не входять у цю роботу.
## 7. Перевірка моделі сценаріями
1. Новий клієнт купує абонемент і платить карткою: запис у MEMBER → запис у MEMBERSHIP (план, дати, статус `active`) → запис у PAYMENT (сума, `card`).
2. Клієнт записується на йогу, а потім скасовує запис: перевіряємо активний абонемент і вільні місця → запис у BOOKING зі статусом booked → змінюємо статус на cancelled.
3. Звіт «виручка клубу за місяць»: PAYMENT → MEMBERSHIP → MEMBER → CLUB, сума платежів за місяць.

Кожну вимогу з розділу 2 відображено в певній сутності, атрибуті або зв'язку.