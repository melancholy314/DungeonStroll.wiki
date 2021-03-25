# Игра "Dungeon Stroll"

Добро пожаловать на Вики-страницу игры "Dungeon Stroll"

## О проекте

Наш проект представляет собой игру для персонального компьютера в жанре action-adventure (приключенческий экшн).
Суть игрового процесса можно описать следующим: игрок выбирает класс на котором хочет проходить уровни, далее
его сразу же перенаправляет в игру, где ему нужно проходить уровень за уровнем, убивая различных
врагов, получая за это золото, и периодически заходя в магазин для покупки новых предметов и улучшений.
После прохождения нескольких уровней, на следующем будет предусмотрен босс (очень сильный враг), награда за победу над которым
будет очень большая. В игре предусмотрены элементы сюжета, чтобы игрокам можно было вовлечься и погрузиться в процесс.


### Режимы работы приложения
В нашей игре есть два типа пользователей авторизованные и не авторизированные, которые будут иметь соответствующие привилегии.
 
Авторизированный пользователь не имеет ограничений по времени игры и может свободно прокачивать своего персонажа не теряя при этом своего прогресса, есть возможность изменить его класс. Не авторизированный имеет ограниченное время игры и не может поднять уровень персонажа выше установленного, а так же будет терять весь прогресс по истечении игрового времени.

### Авторизация

Во время запуска игры пользователю будет предложено зарегистрироваться в системе.  Авторизация происходит в отдельном окне, в котором нужно будет вписаться свои личные данные. Email - электронная почта пользователя которая будет прикреплена за игроком в игре.
Ник-Имя пользователя внутри игры. Ник должен быть уникальным среди всех пользователей(Алгоритм будет проверять написанный ник, с никами в базе данных игры). Пароль - личный пароль пользователя для дальнейшей авторизации в игре. Пользователю будет предложено ввести свой пароль в отдельную строку, также будет строка с подтверждение пароля. В случае если пароли совпадают, регистрация продолжается дальше . После регистрации пользователю будет доступен полный режим игры. В котором будет отсутствовать ограничение по времени. В дальнейшем для авторизации в системе пользователю понадобиться только его логин и пароль.

### Интерфейс

#### Интерфейс в главном меню

В левом верхнем углу будет находится кнопка настроек игры;

В центре будут расположены четыре основных кнопки:
* выбор уровня;
* персонаж;
* магазин;
* об игре.

#### Интерфейс выбора уровня

В верхнем правом углу будет находится кнопка возвращения в главное меню, кнопка открытия магазина и кнопка открытия инвентаря персонажа;

В центре будут находится кнопки выбора уровня и номер этого уровня.

#### Интерфейс в процессе прохождения отдельного уровня

В верхнем левом углу экрана будут находится очки здоровья;

В верхнем правом углу будет находится количество монет, кнопка настроек, и кнопка открытия инвентаря персонажа;

По центру экрана будет находится сам игровой персонаж и вражеские существа;

В нижней части экрана будут находится иконки навыков и наименование клавиши,

## Команда проекта:

[Ivanov](https://github.com/melancholy314/DungeonStroll/wiki/Ivanov) - главный разработчик.

[Rogozhin](https://github.com/melancholy314/DungeonStroll/wiki/Rogozhin) - программист.
 
[Korotaev](https://github.com/melancholy314/DungeonStroll/wiki/Korotaev) - программист.

[Egel](https://github.com/melancholy314/DungeonStroll/wiki/Egel) - тестировщик.

[Maksimova](https://github.com/melancholy314/DungeonStroll/wiki/Maksimova) - документовед.

## Правила работы с репозиторием

Каждый разработчик нашего приложения имеет отдельную ветку. В которой он будет разрабатывать отдельный файл. После чего файл отправляется в ветку DEVELOP.
Главный разработчик, по совместительству он также является руководителем проекта, собирает и структурирует эти отдельные файлы в ветке DEVELOP. После обработки файлов главный разработчик отправляет их к тестировщику в ветку Realease branches. Тестировщик занимается проверкой кода на наличие ошибок. После этой проверки он переотправляет файлы разработчикам, попутно указывая на ошибки в коде. Разработчики, в свою очередь, исправляют ошибки и повторяют цикл отправки. Цикл повторяется до тех пор, пока проект не будет готов полностью. 

Документовед для создания и редактирования документации по проекту будет обращаться к веткам Master и Develop.

В свою очередь заказчик сможет контролировать процесс, обращаясь к Документоведу и ветке Master 

###   Диаграмма структуры репозитория
[Диаграмма.](https://inlnk.ru/rjJYp)

## ДОКЕР
[Докер](https://hub.docker.com/repository/docker/dungeonstroll/rep1)

## UseCase 

![DUNGEONSTROLL](https://user-images.githubusercontent.com/55665750/112487927-2de84000-8d8e-11eb-9440-ee1ba128236f.png)

[UseCase](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1&title=USECASE.drawio#R7Vxbc5s4FP41fuwOSCDg0be0D92dTDM73T4SW7FpMfJiOYn31y8XCSQkHBLbiNSZ8TBwkITQd%2B5HZgSnm%2BfPabhd%2F0mWOB4Ba%2Fk8grMRALYDwCj%2FWctDSfEQI6zSaMka1YS76D%2FMiBaj7qMl3kkNKSExjbYycUGSBC%2BoRAvTlDzJzR5ILD91G66wQrhbhDGn%2FuHW9O%2FRkq4Z3UZBfeMLjlZr9nAfoPLGfbj4tUrJPmFPTEiCyzubkA%2FD3nK3DpfkSSDB%2BQhOU0JoebZ5nuI4X1i%2BZrwfPfCJjuBkTTdxdmFnp8Xtm5bOdpfO2XulOKHi41rHQx5YIuQ48CGw8b37CcByiMcw3rMn%2FL3D03CXvb81mlmjiVMc%2FeJYUuAoe7ZvCZSpcLTkjpOi8U1OBOjffb5Mk9k%2BWWGSZLQ7mpJ8gvyO8roUP%2Bf0XdbuF56SmKQZvYAHTh6iOG6QhKV5IAllTAocfs0Gzu8%2F4pRGGfeM42iVZLRNtFzmNychIyyyNcWpdpEZLPkQ%2BFkgsUX%2FjMkG0%2FSQNeF3uXAx2XIZVzwJbOpyQVoLLOowWsiEY1UNXaOcnTCg9aDH33%2BsPn%2F7dpv%2B5WyS28c9pt%2B%2BfHIcZa3xMpMndklSuiYrkoTxvKZOChHB%2BbBWdlW3%2BUrIli3rT0zpga17uKdEBiVbwfTwD%2BtfXPzILzLJZZezZ%2FHm7MCuyrnmE2xoAAWTHdmnC3zkxblqCtMVpsfaQT2iKY5DGj3KEzk%2FPO4HPMfhAUbhQR%2FwHIenRR%2F2Aw%2FXz7VRy21RUNolUFikgjKZC6asNHEep5ctKxM348es%2FaQ4z5wKFOfG6T7NzlaF%2BcrpN8IIpfWbto9czcSV2jeZK%2FM6tvnpfhOPFzS3eJX9%2Bhre4%2FiW7CIakdxs3RNKyUZj4GjOZSI7kT2NoySzqtwfq3lFsWwabmk1dg60JGPnQ9XaeRpbZ8NLGTsYXKm4wo7i6htVpqqL%2FIGO2C4wio4ag3ygIxkbyyQ8avxWmLqZYFTekdlTRv6tDCE0bghdeKXC7HcUZsdoWOGaDcrt4cPjGYXHbFD%2BDuAx6qm4ZoPy4cPjGvVUXO8DnuPwGM2Z%2BHpH0hEcRps7btkRMqePJfvH%2FMRXSgSq0qxBzUF5WkcU323DYg2f0rDhnJ3BD0NOww%2BzNOl3oHHE0MUSEtca8gYdZQEYNfTBeWRh3lIum3FJyeieEAbNhOOcl9SK8dmAPMYCZQjlCE%2BfsUfnFCRI4ly4awnBFpQFdibHZOWEy0dU0wuEF1fjCNNC7TimhZrX747F4kAAxROqpiUFyQzQYLMpx90WGrgt3CVylF%2FXYBkXVV1UFnWF59pyRVfs6HMi4LmBcjLVmJxzgJxm0JuJYoShcZSNTHOUe615a7trnck5NXNddB2naXgQGmxJlNCdMPJtThgJ5fxGZse2UGPjxcs9LKvBH%2BUsam6pXuftDISuNXnbmYFOdrrfxkB2U9e8yEDNHl7QB%2F%2BAD%2F65cExtjH9AH%2Fxzrfnm7gbs1JSZKf5Bbh%2F8c7W71Drzz6mBsin%2Bcb0%2B%2BGdQ2%2BjAIBno1H2Ob%2FSgveMMdBl%2B4KtyDVlO29KUm3tOc5p1H82l%2FG3QUfqA0YoZNOuevQd8jO6Mg9e6H6A7PkbrBHyap5qTxt6pI0UAg1n%2FMhM8MCPnmS%2FlGSlrn1PWum50hK5RXegPyZXvUxd2xgcZ1YUtO1FfpQs7qjefNzZVCROrX416HpCnIbyvvjzsvFT0bVTOGnPOzn1BwfM63NvXp1D5Q1Pzur%2BQaNV8cCk1D4xkEs6oRkDn%2FewnahF9wA9RA1EPykOU82K9GmCdIfIHRjYHmsDvLPkcBT8HyPjBoBt%2Br00MwaCRZnaO5xWb7WHgNtjnAmkkzb%2FmC1vX%2FZ8WlmzTSqPU5M84jrY73IvCtRvpONTVr%2FYvpnA9%2FRqPFXt5w70EbqHrzwnkHaoNKtltWwKFGUmoeAFAiI5ujnydoG%2Bz6Dc2ETi%2BBiXUZ%2FQDWraNnhmlqr8YpdrC6GKoi%2FgzBoub6wb8YyXmkGvZ5Phq5KbC0kPh3JMSDcMFA%2Bk2DvYKBXTPA8W4i7vvKzsKtdvx4IAR41tf5M%2Bn9IoYOpPweLLwCMsvidB7R8zXGapeEXNaUrVqJa%2FyC2w5UH%2FtPm5foFSwiTu4G8kC3lIdxzSaSrEWGt9r7bR44G1wVl6FK2dT3gxtI430G4BqW47GJ%2BkXVb3PP7YVfLiPJ2rGOlt3o4iwuMt%2BpuQi1W%2BZDRAf17zQtTj7YkgrLqWtgDQRwitLZ9bErwVMBG%2BGR9ODQyXwjKPS4siLK64tMBaCosFgLIDkKrJi3rlQMEDANAbclWlioCbr1b%2FIqO7d8ZzEMLUT0vnk%2FWLQsrdLNb6usPpIZ6ALPJqVclEmLLl2Xqk%2BbR7PODbeBf%2FIlF3WHz8t86v152Xh%2FH8%3D)

## Диаграмма классов 

[Диаграмма классов](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1#R7Vxtj9o4EP41SHcfQHkHPgK7bXVH1e2xp%2B71y8qbGEibxMgxC%2ByvPzsvkMROMCHZFynVSsXDxCSeZ2Yej%2B309Jm%2F%2F4zBZv0VOdDraYqz7%2Bk3PY3%2BM8b0PyY5xJLhKBGssOvEIvUkWLgvMBEqiXTrOjDMKRKEPOJu8kIbBQG0SU4GMEa7vNoSeflf3YAV5AQLG3i89IfrkHUsHWnDk%2FwLdFfr9JdVK3k%2BH6TKyZOEa%2BCgXUak3%2Fb0GUaIxJ%2F8%2FQx6bPDScYmv%2B1Ty7fHGMAyIzAVflxvi%2FTu17789%2FTWdT0J7%2FrLrq8lzPANvmzzxZ%2BDDBUEYJrdNDulYhDvX90BAW9MlCsgi%2BUalbeC5q4B%2BtunNQEwFzxATlw7jJPmCoA2V2mvXc%2BbggLbslkMC7N9pa7pG2H2h3QIv6ZN%2BjUmCCM3KaSzYlVSsUCmGIdW5S8dBLYi%2Bgn1OcQ5Ckghs5HlgE7pPx8fwAV65wRQRgvxEiR%2FmZOTZE8J9RpQM%2B2eIfEjwgaok3%2FZVK8FA4gSjpLk7IUodJrJ1Fk1KIgQJilfHvk%2BGph8SW19i9xFn9z57TBS6xEXUYBMHbaNxoQNg9TRdjcdiGikxFXpHk5BgN1hxOKHDQiL7YfQbzpCHKCBuAhQDx%2FW8gijFjgeXpBQ54QbY9Lfmkc6NcZL8kwwXEyF67dKLnGztOg4MmNURAQTEJmbPsEFuQKLhNKf0jw7wTBmYPZPe%2BIy21VOb%2FjF1TGb0aQkGbgQASPGzgwxDAmhU%2B9h5wCT4YCMugw%2FdaAseYw4enJU9N7JebOU0Nqq1TOxTY0VYS2x6z0x%2B01c5u%2Bu83XWBjT3wBL27I5ZvcKxbsP2bmdeSdP9RS9ZNM1LOusyzn7aHP%2F6kfv2M2PV5z%2B98vGEQjCR9XGsLBRaHgi8Qoy7rN5X1LcXMZX1dOu2bbaV9jad7seevIfDYPVWkfYyYPM35AoXwN%2FX7sFJlB8EmYhdilS7GVMWYo8M2ziOstniExtPMjkc0Zt7xW%2FMIEUtkbu5TB%2FLp05aSCaYECAvnlSrbED5GUaVMa6b1JgqHqC5uXAssSW5itsVNdJ6h3iWzzo6eNENPNCVfkzi2s0a3BEYft0VOdJUzehwGAuCXM4%2FO96t8%2F%2BhIV3EGEQxSvWtgcMDO%2FejL4%2B1%2B8%2B1z6NtAWyx%2B9kUoKBgZBs6E1XZpy3GBjwLnfu2yAadffHLZz0XDTVuppzILrYmfejEdNHx4YGqD8dhIBf8xsqAMVM1MJTf7Y1esdci27iB26ROzwJLxSehw9WRJE9HAsoKVcVwRG05kKQw9QNzn%2FK2ITJV0d8eQeQKBWbgiRFtsw0QpW2NOr9sXfr%2Bkn%2FgZuX4inByf6IoIonV0s73IkGb7c5GhLbqp6yX5IS5IP8LlEtoFztllh2YxICpdijCgt0YS%2BArGj7io8J6IofKBiWHfKjBDy5Q0%2BrA1o4vKCGeZIVNwgB8t8E4iF%2BG%2FJ4dNvoNuRikTNy5f0ZKEUGuVT4OnlazavYhrlu8pdnzkSWV%2FVDd2qEYD8wmx5UWkUCp4cMHh0uhCWTgCTub7LqxUhRVDHm8XTlZbK3AbIk7azTgaMq%2BowC2sRbSWNYyS2BFVpbsZxytgQFVlpxwNJBDs7IZL%2FNOEztbqf19%2F%2F9v7%2BUlQkLoNoH%2FoSENTpKFYitZlZ5mNLJQLbV7GGSTWySEDx6P0Yni5Tlfk5sFV6aCN0wazAdogvOOONbRnXNEum5bKlMIbLqMMEuvd6br5YxRD5JbGQ5FyFy%2BahZRgPVw4zdBawhS%2FVS%2BiIF31otUlccOQDSVt0ZCy7XpX1z3jysRjgat0ZQqZ8NHINrxXpRsqzzdY8fMOoxV1ti6ANDaTMWqXP1ubyahlfATuNxC7MLBh5XTGg8%2FQKw8kNnU%2FFjpYzBH20cWSSiqiS2Ps3QQTs5u8tGfet569qDzVjB19Bem0JAoZNGJUTk0wBPb6MYoblXqsxyh8lGp1YaQ9nL31lKbk5PFkS2%2Bn4yMN8RFrmOcjsgsqx6J782YXHzz20MotOxcUHUwGYbhD2Om2AdeLD40cQRauurRGM7ojyC2aV3aFpS2aITiCzNzcXsMzJVIMVy4bKjasXc2zVYhIMoR0f801GBnb01%2Fk1357%2FzC1d%2FN%2B%2BPDyCwqKnpyRMwcBbI%2BmCNfu5ff5713ykPnMdvizgY1bp939rJHb3M8u6isDhaarzOEAZcC2KdU%2BGyDI5fHGeglHyZ4OEI5W2mPhAELlcQFTNG%2B88gRB2S5SvbhJQ%2FZMQd8w8z1pRqGn5k4VCEdWVISVwWFEI6XgqQw0M4tQOXyysyt6Hp7W8JXhmb6S6aOhk9tyUKy%2FSaNTK6KzeD6uZXRKnLC%2BGp3DGugURU9zaLQGz8qjrx8On8a4gM9izKsfPV8ZnxI0vi4%2Bj4GwgLJzGEtJwUBR9Bwx0LQz1IA2aoGzEnNnD%2F6lc%2Bb3Ak4u5Fl1wVk8L6i%2BMjiFiyNNR09DtTIoo6jTrYtRlkn6Zg7tZ7B%2BRegcS6IzPQzybtCp5jFlFc%2Bi1UanWVznbxudfG5nJdI5WlGwFWHa1Uhr1kgNvRDNZDccN%2FJ2xsrMwC3CzBFwFtSMsCt9CK1f7UaNFz%2BHDRQ%2Fhe9A0C5KS2XvQIhJUtk7EPLw6Gm6Ev3LJhuaq9RxNt1QgVlrhnnMhhcUYoRppd40dcjnsvJt35WZ6%2Bo3LOzz2S5NLXXnn8Vsx3XUXI4SIlViJ%2FNrIFUZqPnJJkXqcHgVUgej%2BM0gctPe0pnBpfitPDZz%2Fh0h41dDcH9YSJxW7QqfOTzTU8sgvmwW0CKICy%2BjoYKReh2IjUsqi42BuHKTwrsCsV7g%2BFaR1MkXAot7%2F4o91QYxbZ5eEx%2Brn162r9%2F%2BDw%3D%3D)