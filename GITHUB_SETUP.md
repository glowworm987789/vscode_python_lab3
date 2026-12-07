# Подключение проекта к GitHub

1. На GitHub создайте новый пустой репозиторий с именем `vscode_python_lab3`.
2. Не добавляйте README, .gitignore или лицензию при создании репозитория.
3. Откройте эту папку в Visual Studio Code.
4. Откройте Terminal → New Terminal.
5. Выполните команды ниже, заменив `USERNAME` на свой логин GitHub:

```bash
git remote add origin https://github.com/USERNAME/vscode_python_lab3.git
git push -u origin main
git push -u origin feature
```

Чтобы проверить `pull`:
1. Откройте `README.md` в репозитории на GitHub.
2. Нажмите Edit (карандаш), добавьте строку `Изменение для проверки pull.`
3. Нажмите Commit changes и сохраните изменение в ветке `main`.
4. Вернитесь в терминал VS Code и выполните:

```bash
git pull origin main
```

5. Откройте локальный `README.md` и убедитесь, что новая строка появилась.

Если GitHub запросит авторизацию, войдите в аккаунт через браузер.

Примечание: в локальном Git уже подготовлены коммиты и ветки для практической части.
Публикацию в личный аккаунт GitHub нужно выполнить самостоятельно.
