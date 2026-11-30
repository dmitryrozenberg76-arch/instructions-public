# Як створити свою приватну кімнату на GitHub

[Зареєструватися на GitHub](https://github.com/signup) · [Створити приватний репозиторій](https://github.com/new?owner=%40me&visibility=private&name=ai-work-room)

Усе можна зробити в браузері на телефоні або ПК. Встановлювати Git чи GitHub Desktop для цього не потрібно. На схемах цифри відповідають крокам. Під схемами є офіційні знімки GitHub, де вони доступні.

## А. Створи акаунт, якщо його ще немає

![Схема реєстрації GitHub із п’ятьма позначками](images/private-room/01-account.svg)

1. Відкрий [GitHub Sign up](https://github.com/signup) і введи електронну пошту, до якої маєш доступ.
2. Вибери **Username**. Це логін, який буде частиною адреси твого репозиторію.
3. Створи пароль у полі **Password**. Заповнюй поля в порядку, який показує GitHub. Якщо вибрав вхід через Google або Apple, дотримуйся підказок GitHub.
4. Пройди запропоновану перевірку, якщо вона з’явиться, і продовж реєстрацію.
5. Відкрий лист від GitHub та підтвердь пошту способом, указаним у листі. Увійди в акаунт і переходь до розділу Б.

Маєш акаунт? [Увійди в GitHub](https://github.com/login) і переходь до розділу Б. [Довідка GitHub про реєстрацію](https://docs.github.com/en/account-and-profile/how-tos/account-management/creating-an-account-on-github)

## Б. Створи приватний репозиторій

![Схема створення репозиторію з позначкою Private](images/private-room/02-repository.svg)

1. Відкрий [форму створення приватного репозиторію](https://github.com/new?owner=%40me&visibility=private&name=ai-work-room). У полі **Owner** вибери свій особистий акаунт.
2. У полі **Repository name** залиш `ai-work-room` або введи власну назву.
3. У полі **Visibility** перевір, що вибрано **Private**.
4. Увімкни **Add README**.
5. Натисни **Create repository**. Біля назви твого репозиторію перевір позначку **Private**.

![Офіційний знімок GitHub з виділеним полем Repository name для кроку Б2](https://docs.github.com/assets/cb-89988/images/help/repository/create-repository-name.png)

[Довідка GitHub про створення репозиторію](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository)

## В. Створи кімнату й скопіюй посилання

![Схема створення Issue і копіювання його адреси](images/private-room/03-issue.svg)

1. У приватному репозиторії відкрий вкладку **Issues**. Якщо її немає, у **Settings → General → Features** увімкни **Issues**.
2. Натисни **New issue**. Якщо з’явиться вибір шаблону, натисни **Open a blank issue**.
3. У полі **Title** напиши «Робоча кімната». В описі можна додати перше завдання або написати «Тут зберігаю повідомлення й передачі між сесіями».
4. Натисни **Submit new issue**.
5. Скопіюй адресу з рядка браузера. Вона закінчується на `/issues/1` або на інший номер твоєї теми. Встав її в поле **Моя приватна кімната GitHub** у [готовому промті](PROMPT.md).

![Офіційний знімок GitHub з виділеною вкладкою Issues для кроку В1](https://docs.github.com/assets/cb-51267/images/help/repository/repo-tabs-issues-global-nav-update.png)

Поки репозиторій приватний і ти не надав доступу іншим, серед користувачів GitHub кімнату бачиш лише ти. Посилання саме по собі доступу не відкриває. Якщо Codex або Claude не бачить Issue, можеш передавати погоджені повідомлення вручну через свій чат. [Довідка GitHub про створення Issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-an-issue)
