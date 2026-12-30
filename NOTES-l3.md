## Варіант 10, Гордієнко

## 1. stash list рядок із вашим -m
stash@{0}: On lab3/variant-10-Гордієнко: чернетка відповідального v10

Я сховав зміни разом із новим файлом через -u, тому draft-v10.txt теж потрапив у stash. Після pop запис зі списку зник.

## 2. cherry-pick два хеші і чому вони різні
feature/pick-10: cb3161b
lab3/variant-10-Гордієнко: 7a72b21

Хеші різні, бо cherry-pick створив новий коміт із новим хешем, хоча патч той самий.

## 3. reflog два рядки до і після amend
b35f9cc (HEAD -> lab3/variant-10-Гордієнко, origin/lab3/variant-10-Гордієнко) HEAD@{0}: rebase (finish): returning to refs/heads/lab3/variant-10-Гордієнко
b35f9cc (HEAD -> lab3/variant-10-Гордієнко, origin/lab3/variant-10-Гордієнко) HEAD@{1}: rebase (squash): WIP: чернетка
eb77b85 HEAD@{2}: rebase (start): checkout HEAD~2
4fe3f55 HEAD@{3}: rebase (abort): returning to refs/heads/lab3/variant-10-Гордієнко
b8c8a22 (tag: v0.1-Гордієнко, recover/v10) HEAD@{4}: rebase (start): checkout HEAD~2
4fe3f55 HEAD@{5}: rebase (finish): returning to refs/heads/lab3/variant-10-Гордієнко
4fe3f55 HEAD@{6}: rebase (start): checkout HEAD~2
4fe3f55 HEAD@{7}: commit: fix typo
eb77b85 HEAD@{8}: commit: WIP: чернетка
b8c8a22 (tag: v0.1-Гордієнко, recover/v10) HEAD@{9}: checkout: moving from recover/v10 to lab3/variant-10-Гордієнко

У reflog видно старий і новий хеші — це підтвердило, що amend замінив останній локальний коміт до push.

## 4. revert log --oneline, видно обидва коміти
b35f9cc (HEAD -> lab3/variant-10-Гордієнко, origin/lab3/variant-10-Гордієнко) WIP: чернетка
b8c8a22 (tag: v0.1-Гордієнко, recover/v10) Revert "Зіпсування рядка"
7ea8fab Зіпсування рядка
7a72b21 Уточнення варіанта 10
51c1e4b README.md
d45c552 (origin/main, origin/HEAD) Initial commit
У log лишилися обидва коміти: «Зіпсувати рядок» і Revert "Зіпсувати рядок". Поганого рядка на кінчику гілки вже не було.

## 5. тег фрагмент git show: tag, Tagger, повідомлення
tag v0.1-Гордієнко
Tagger: Dmitro <gordienkodmitriy08@gmail.com>
Перший зріз варіанта 10

Тег був анотований через -a, тому в git show є Tagger і повідомлення з таблиці Б.

## 6. blame один рядок
b35f9cce (Dmitro 2026-12-30 21:15:18 +0200 4) fix

Цей рядок показав, який коміт і автор відповідають за рядок у SCHEDULE.md.

## 7. fork origin, upstream, куди push і куди PR
origin — це мій власний fork. upstream — оригінальний репозиторій.
Я робив fetch upstream, push у origin, а PR створюю в upstream/main.
