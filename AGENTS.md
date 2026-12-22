# AGENTS.md — Самі нагадувати клієнтам про оплату

Завдання DevGuide: https://devguide.com.ua/practice/payment-reminder-emails · starter v1.0.0 · категорія: automation

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- `status`: Статус обчислюється з дати й позначки оплати, прострочені виділяються.
- `timing`: Нагадування за 3 дні, у день оплати та через 3 дні після.
- `once`: Один тип нагадування на рахунок і строк, навіть при повторному запуску.
- `paid`: Оплачені й некоректні рахунки не формують повідомлення.
- `message`: Шаблон містить номер, суму й умовну інформацію без справжніх реквізитів.
- `proof`: Є локальний журнал із тестами; реальну пошту не надсилали.

Паспорт: `task.slug` = `payment-reminder-emails`, `task.version` = `1.0.0`.
