# Страницы rudn.ru для парсинга в бота-помощника

Разделы: Наука, Жизнь в РУДН, Карьера. Формат записи: `[Путь] URL`.

Критерии отбора:

1. Страница «плоская»: текст и документы, мало интерактива.
2. Страница полезна абитуриентам и студентам.
3. Если страница служит хабом (в теле только ссылки на подразделы), берём не её, а дочерние страницы.

## 1. Проверено: листья с контентом

- [Наука/Аспирантура и докторантура/Аспирантура/Поступление] https://www.rudn.ru/science/dad/aspirantura/postuplenie
- [Наука/Аспирантура и докторантура/Аспирантура/Обучение] https://www.rudn.ru/science/dad/aspirantura/obuchenie
- [Наука/Аспирантура и докторантура/Докторантура] https://www.rudn.ru/science/dad/doctorantura
- [Жизнь в РУДН/Кампус] https://www.rudn.ru/life/our-campus
- [Жизнь в РУДН/Социальные вопросы/Стипендии] https://www.rudn.ru/life/social/stipend

## 2. Найдено при спуске по хабу, страница не открывалась

- [Наука/Аспирантура и докторантура/Аспирантура/Окончание] https://www.rudn.ru/science/dad/aspirantura/okonchanie

## 3. Хабы (не брать, брать только потомков)

- [Наука/Аспирантура и докторантура/Аспирантура] https://www.rudn.ru/science/dad/aspirantura
  - потомки: `/postuplenie`, `/obuchenie`, `/okonchanie`

## 4. Кандидаты, ещё не проверенные на хабы

### Наука

- [Наука/Аспирантура и докторантура/Прикрепление] https://www.rudn.ru/science/dad/prikreplenie
- [Наука/Аспирантура и докторантура/Конкурсы для аспирантов] https://www.rudn.ru/science/dad/konkurs
- [Наука/Молодым учёным] https://www.rudn.ru/science/smu
- [Наука/Студенческая наука] https://www.rudn.ru/science/students-and-research
- [Наука/Гранты и конкурсы/Студенческие гранты и конкурсы] https://www.rudn.ru/science/grants/studencheskie-granty-i-konkursy
- [Наука/Гранты и конкурсы/Гранты РУДН для ученых] https://www.rudn.ru/science/grants/granty-rudn-dlya-uchenyh
- [Наука/Диссертационные советы/Информация для соискателей ученых степеней] https://www.rudn.ru/science/dissovet/informaciya-dlya-soiskateley-uchenyh-stepeney
- [Наука/Научная библиотека] https://www.rudn.ru/science/library
- [Наука/Патенты] https://www.rudn.ru/science/patents

### Жизнь в РУДН

- [Жизнь в РУДН/Проживание] https://www.rudn.ru/life/accomodation
- [Жизнь в РУДН/Проживание/Информация о предоставлении общежитий] https://www.rudn.ru/life/accomodation/informaciya-o-predostavlenii-obshchejitiy
- [Жизнь в РУДН/Проживание/Центр адаптации иностранных граждан] https://www.rudn.ru/life/accomodation/centr-adaptacii-inostrannyh-grajdan
- [Жизнь в РУДН/Социальные вопросы/Материальная поддержка] https://www.rudn.ru/life/social/materialnaya-podderjka
- [Жизнь в РУДН/Медицинское обслуживание] https://www.rudn.ru/life/safety-health-and-wellness
- [Жизнь в РУДН/Психологическая служба] https://www.rudn.ru/life/psihologicheskaya-slujba
- [Жизнь в РУДН/МФЦ] https://www.rudn.ru/life/multifunctional-center
- [Жизнь в РУДН/Профсоюзная организация] https://www.rudn.ru/life/tradeunion
- [Жизнь в РУДН/Спортивная жизнь] https://www.rudn.ru/life/sports
- [Жизнь в РУДН/Студенческие организации/Студенческий совет] https://www.rudn.ru/life/student-organizations/studencheskiy-sovet-rudn
- [Жизнь в РУДН/Студенческие организации/Студенческий бизнес-клуб] https://www.rudn.ru/life/student-organizations/studencheskiy-biznes-klub-rudn
- [Жизнь в РУДН/Студенческие организации/Студенческий строительный отряд] https://www.rudn.ru/life/student-organizations/construction
- [Жизнь в РУДН/Студенческие организации/Профессиональные объединения] https://www.rudn.ru/life/student-organizations/professionalnye-studencheskie-obedineniya
- [Жизнь в РУДН/Культурная жизнь/Интерклуб] https://www.rudn.ru/life/culture-and-events/interklub

### Карьера

- [Карьера/Практики и стажировки] https://www.rudn.ru/career/internships
- [Карьера/Трудоустройство обучающихся и выпускников] https://www.rudn.ru/career/trudoustroystvo-obuchayushchihsya-i-vypusknikov
- [Карьера/Трудоустройство обучающихся с инвалидностью и ОВЗ] https://www.rudn.ru/career/trudoustroystvo-obuchayushchihsya-s-invalidnostyu-i-ovz

### Возможны карточки, фильтры или каталоги (проверить в первую очередь)

- [Жизнь в РУДН/Культурная жизнь] https://www.rudn.ru/life/culture-and-events
- [Жизнь в РУДН/Ежегодные мероприятия] https://www.rudn.ru/life/annual-events
- [Жизнь в РУДН/Студенческие организации/Землячества и ассоциации] https://www.rudn.ru/life/student-organizations/list
- [Карьера/Карьерные карты] https://www.rudn.ru/career/career-cards
- [Карьера/Библиотека карьеры] https://www.rudn.ru/career/career-library
- [Карьера/Партнеры] https://www.rudn.ru/career/employment-partnerships

## 5. Исключено

- Каталоги и ленты: лаборатории, институты, научные журналы, «Ученые в РУДН», мероприятия, объявления о защитах, приказы диссоветов, вакансии.
- «Работа в РУДН»: раздел для сотрудников.
- Внешние поддомены: `handbook.rudn.ru` («Первокурснику», вероятно, самый ценный источник, но это отдельный сайт), `esystem.rudn.ru`, `sciencedigest.rudn.ru`.

## 6. Заметки для парсинга

- Около 80% HTML каждой страницы занимает дублирующееся меню. Брать нужно только блок после хлебных крошек и до блока соцсетей.
- Часть содержимого лежит в PDF и DOCX по ссылкам (положения, перечень стипендий, формы заявлений). Их парсить отдельно.
- В блоке «Нормативные документы» есть кнопка «Показать больше», список может подгружаться динамически.
- Правило хаба: в теле страницы только `# Заголовок` и ссылки на `/родитель/потомок`, без собственного текста. Тогда в список идут потомки, а сама страница нет. Проверка рекурсивная.
