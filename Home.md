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

[Диаграмма классов](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1#R7V1bc9o6EP41zLQPZPAVeOSSptNDT9OSTtO%2BMIotsFrbYmQRIL%2F%2BSL4AtmUjwA7pHHcy03iRha39dvXtaqW0tJG3uSNg6XzGNnRbasfetLRxS2X%2F9D77j0u2kaTbiwULguxIpOwFU%2FQCY2Enlq6QDYNUQ4qxS9EyLbSw70OLpmSAELxON5tjN%2F2tS7CAOcHUAm5e%2BgPZ1ImkPbW7l3%2BEaOEk36yY8ft5IGkcv0ngABuvD0TabUsbEYxp9Ju3GUGXD14yLtF9Hwo%2B3T0YgT6VueHzfEnd70Pr4cvTp%2BFkEFiTl3Vbid%2FjGbir%2BI3vgAenFBMYPzbdJmMRrJHnAp9dDefYp9P4E4VdAxctfPa7xR4GEiZ4hoQiNoyD%2BAOKl0xqOci1J2CLV%2FyRAwqsP8nV0MEEvbBugRv3yT4mNEaEaqZaTPmdTNxhUgID1uY%2BGQclI%2FoMNqmGExDQWGBh1wXLAD3tXsMDZIH8IaYUe3Gj%2FDDHI8%2FfEG4ORPGw30HsQUq2rEn8aVsxYwzERtCLL9d7RCndWOYcoqkTC0GM4sWu772i2S%2Bxrk%2FRey%2Bn9zZ%2FTRwgijBT2MDGq3Bc2ACYLVVTorEYho14E%2FZEg4AS5C9yOGHDQkP9EfwHjrCLGSDGPo6Ag1w3I0qw48I5LUROsAQW%2B65J2Gas7yXf4uHiIszunbuhkTnItqHPtY4poCBSMX%2BHJUY%2BDYfTGLIfNsCjzo3RMtiDj9i1sr9mP7w5oSP2tpQAFAIAMvysIceQABrlNnYcMDE%2B%2BIjL4EPT64JHPwePnJZdFGov0nLiG5WzVOwxZYVYi3X6wFU%2Bbis5vWt5vWsCHbvgCbr3OyyPSdQ2o%2FurqdeUNP9eTdpNZqSUdrllP622794zu37G%2FP605Tc2XjEIepI2rl6OgkcPKritjlbf%2Fv1Gxu3tbOBZbfW4iUPfHnAOxSd2FwQBsvgsTL1kho5ugHaOQkmNVn5oDsbCEAxFIiPQBRQ9p79UND7xN9xzOBzMvv30HQFeEQvGjQ4JVHLfbhpX0tO40s18NyMsC0hzPYXq2b3mBXZr5lT2ERLc8LSqeJrZMVIK1qSJmlEXUVPzBD3y1Q4ELn%2BmEqJGMJcnLE3QIPjDPHVQ2mQNwTLkg%2BImzaxQ5ud2Bls58zPrYn5qPjBomF9l6u1fm%2FmJeD03c48ZkMfetpD%2B8UaAcnde2mQVwFnoVYpajdTWoJNDVOM3LgWWJJs0KmCTwkfW8jHFfZwnaOhJNfRE7aTp5%2B76UOmmQOn9usiJpuSUHrkBH3jFzKOx%2FTLb3xnSRZxBBIOk3SUw2BL7ofdxdrtZfrkLPAuo0%2BmvtggFxZGkjYCHffvBQXzA2QcfEP%2B6cLjZVWKpejrUZINGto%2B82U2%2FryeCn5wsdG4U1Ugk482uK361Pby6hwSxN%2BaOpcAmSzUSRXdlbjtumAmIS%2BPcnaYuDGqNzB2yQW02NZ3tp%2BaQNsluNHSzDs%2BQzPbHPENddFPTCuaHaAlhBudzaGU4ZzM7VIsBUbJZhAGtNpKQz2D8iJIKb4kYdv5iYtg2M8zQNCSV3q1A6XfdyVdv6bR%2FjtGn56d529S%2F378KJZA1ma7s9N2%2FwvQdq7CXUYTs9K3qmRvrnq9F6aGjjJ83sIEXlloMQteX%2F5xul%2BkOmkzBCeA%2BIVqQdA21ZbT1vG%2FgqxjTKBf9luaEvzlZ0O6dOycoegVxoljzIrIv5TxyzuFU78LcMwb2weeNWylzK7o83k5MQtS2cKGLYo0mkqxIvaKFC2GOqbZZQy%2FwHeFqQxNJvgIGduUPR0PJCiYQYq%2B7c%2FLLgPbKbH91vv7j%2FvogiCpufehtG9JQFWnILjFostmDSgoghDov4gwS9Q%2BQg2MmXeRQ3KZZvMiDq9RAK6cNRgW0QfjEDWuoT7mi6qma0s%2FCBy6iDBJ1DEk9xCz0IXIlD4GoceMvqoWUoM5BGGaoNWEqX4IZUpAme1FrqYOuy7qSumhIURnmxXnPKDMxy3CVJk0h4z4qKa98Vbqh5PkGT37eE7xgxtY4kMoiGf3s9GdtkYxSxEfgZgkJgr4FS8MZFz5Dt9iRWMz8uOvgPkfYR%2BNLSqmIJo2xN%2BNMjCZ4qU%2B9145elDzVjAx9AVlYEroM5jFKQxMCgeXMQr9R2o73GLqPwlaNG6kPZ9cOaQrOABisqPMBE6%2FhJFVxkm4vk12VpSRKbZREfAyAixeoaM9XeEwACII1JnZT4n2ej6jkQADhykttVKM5EKBG9cqustRFNQQHAnAztxx4JE1K4ALxoeLD2uQ9a4WIJEtIamwuwUjfGv6mvzerh8ehtZ60g8eX31A0VfzAxLUbelBZykJL0wNVdr29kmOChEpX8yvukeFPMLCnTI2wsXqh9stNqPJ5v1vBvC%2Fc2qUen%2FYl6rijDVxFddxpeLAJphP%2Bax1s%2BlJuOoyBHGz6YgLDbJ2x5wtuEH08%2BJ13xtUcXe174hdJR4XGHVVpl%2Fh5Qel5WZHDNSrPjbTTMbLpT%2BlKdOVIR9VVpguRKrGQ%2FxpI7dwozMzTSO12L0LqTS%2Fa8JigtRSr%2FOL4PkcBfkuLxN703ol2NzNxmtkqROkTfozukZ5qBrFoheAqIM7ssWWCnnIZiHXVqB%2FEpSm5tw1iLbMR18ySOmkQZxfPcz1VB2Lh3q88ZwggpYyhBU06scp4wVDOSyf2KijPFSq%2BaLfvHEF%2B6i5fmQw3cjRhQqL0Uvt5kwdACJ9YYtr6HyYHq1HuK%2B7hFz6waI05rJCE1MH2O27Q7xvbrk39sqnh2mxbtApdTElLjgkVTHaHjKw0%2F3QKI6vj5NBdis7U0lPuufu2WWSV6Sl7%2FkJ1JE14%2Butp4bJQrSXZmXNCBaGmL4HN1VBSuIvm9BNnM9kZLbsSXDNKTotHy1HSaaUCymMnNp0Hh%2BIp7Gpo2OUQMkf1XZyc0HuvigWJYrMqT%2Fkye5k0mmLor%2BdWzsRRddmATKmImjV8%2BWyAeqSns2HDLvd%2FvSRqvv8bMNrtfw%3D%3D)