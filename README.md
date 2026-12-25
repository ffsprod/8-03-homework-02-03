# Домашнее задание к занятию «Ветвления в Git» - Нефедов Александр


Задание 1
<details>

Ветвление, merge и rebase.

В каталоге branching создайте два одинаковых скрипта merge.sh и rebase.sh для вывода параметров запуска.

От коммита `prepare for merge and rebase` создайте ветки git-merge и git-rebase. В git-merge измените merge.sh, в main и git-rebase внесите разные изменения в rebase.sh.

Слейте git-merge с main. Для git-rebase выполните интерактивный rebase на main, объедините два коммита с помощью fixup и разрешите конфликты.

Обновите git-rebase в репозитории и слейте её с main простой перемоткой.

В качестве результата приложите ссылки на файл с ответом и граф веток.

---
</details>

[Граф веток на GitHub](https://github.com/ffsprod/8-03-homework-02-03/network)

Для задания создал отдельный репозиторий. В нём три ветки — [main](https://github.com/ffsprod/8-03-homework-02-03/tree/main), [git-merge](https://github.com/ffsprod/8-03-homework-02-03/tree/git-merge) и [git-rebase](https://github.com/ffsprod/8-03-homework-02-03/tree/git-rebase).

Изначально [merge.sh](branching/merge.sh) и [rebase.sh](branching/rebase.sh) были одинаковые. В цикле использовался `"$*"`, из-за этого все переданные параметры выводились одной строкой.

Обе ветки создал от коммита `0c3eaef prepare for merge and rebase`.

В git-merge сначала заменил `"$*"` на `"$@"`. Затем переделал цикл на while с использованием shift. На каждой итерации выводится первый аргумент, после shift его место занимает следующий.

```text
3588a94 merge: @ instead *
1c889a5 merge: use shift
```

В main изменил rebase.sh, добавил номер параметра и разделитель `=====`. В git-rebase в этой же строке сначала указал `Parameter:`, затем `Next parameter:`.

При выполнении `git merge git-merge` конфликтов не было, т.к. в ветках менялись разные файлы. У коммита слияния `fcfa889` два родителя, `b984bb7` из main и `1c889a5` из git-merge.

![Три ветки до и после git merge](img/before.png)

Далее перешёл в git-rebase и выполнил `git rebase -i main`. Для второго коммита указал fixup.

```text
pick e2d2521 git-rebase 1
fixup 8a5b1aa git-rebase 2
```

При переносе первого коммита получил конфликт в branching/rebase.sh. В обеих ветках изменилась одна и та же строка. Оставил вариант из main.

```bash
    echo "\$@ Parameter #$count = $param"
```

![Первый конфликт и порядок применения коммитов](img/conflict.png)

После `git add branching/rebase.sh` разницы с main уже не было. Поэтому сохранил первый коммит пустым через `git commit --allow-empty -C e2d2521`, чтобы к нему применился fixup.

После `git rebase --continue` получил второй конфликт. В этот раз оставил строку из git-rebase.

```bash
    echo "Next parameter: $param"
```

Ещё раз выполнил `git add branching/rebase.sh` и `git rebase --continue`. Вместо двух коммитов получился один `dd60bce git-rebase 1`.

![Второй конфликт и завершение rebase](img/resolve.png)

Отправку до и после rebase проверил на локальной копии репозитория. Обычный push был отклонён с ошибкой `non-fast-forward`. До rebase ветка указывала на `8a5b1aa`, а в новой истории этого коммита уже нет.

Обновил только ветку git-rebase с проверкой старого состояния и вернулся в main.

```bash
git push --force-with-lease origin git-rebase
git switch main
git merge --ff-only git-rebase
```

В результате main переместилась с `fcfa889` на `dd60bce`. При слиянии git-merge появился отдельный коммит с двумя родителями, а в случае с git-rebase хватило простой перемотки.

![Отказ при обычном push и fast-forward](img/after.png)

Для проверки передал скриптам три параметра, второй с пробелом. В исходном варианте получил одну строку. После изменений merge.sh вывел три пронумерованных параметра, а rebase.sh вывел каждый с подписью `Next parameter:` и в конце добавил разделитель. В обоих случаях «два слова» остались одним параметром.

![Проверка скриптов с аргументом из двух слов](img/args.png)

Отправил все три ветки на GitHub и проверил их командой `git ls-remote --heads origin`. На момент проверки main и git-rebase указывали на `dd60bce`, а git-merge на `1c889a5`. После этого в main отдельным коммитом добавил README со скриншотами.

![Ветки на GitHub и история коммитов после перемотки](img/on-github.png)

![Граф GitHub Network после слияния](img/github-network.png)
