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

Авторизированный пользователь играет сколько хочет. Неавторизированный имеет ограниченное время игры.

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

### Авторизация

Во время запуска игры пользователю будет предложено зарегистрироваться в системе.  Авторизация происходит в отдельном окне, в котором нужно будет вписаться свои личные данные. Email - электронная почта пользователя которая будет прикреплена за игроком в игре.
Ник-Имя пользователя внутри игры. Ник должен быть уникальным среди всех пользователей(Алгоритм будет проверять написанный ник, с никами в базе данных игры). Пароль - личный пароль пользователя для дальнейшей авторизации в игре. Пользователю будет предложено ввести свой пароль в отдельную строку, также будет строка с подтверждение пароля. В случае если пароли совпадают, регистрация продолжается дальше . После регистрации пользователю будет доступен полный режим игры. В котором будет отсутствовать ограничение по времени. В дальнейшем для авторизации в системе пользователю понадобиться только его логин и пароль.

## Команда проекта:

[Ivanov](https://github.com/melancholy314/DungeonStroll/wiki/Ivanov) - главный разработчик

[Rogozhin](https://github.com/melancholy314/DungeonStroll/wiki/Rogozhin) - программист
 
[Korotaev](https://github.com/melancholy314/DungeonStroll/wiki/Korotaev) - программист

[Egel](https://github.com/melancholy314/DungeonStroll/wiki/Egel) - тестировщик

[Maksimova](https://github.com/melancholy314/DungeonStroll/wiki/Maksimova) - документовед

##  Диаграмма структуры репозитория:
[Диаграмма](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1#R5VzbcqM4EP0aP2YKxP3RF2amtpLdVLw7m3lkjWKzg40Lk9jer19xh5YcMAZBSFWKstpYwDmtVveRyESab0%2FffGu%2FefBs7E6QYJ8m0mKCkCgjNAn%2FBPscWzTdiA1r37GTk3LD0vkPJ0Yhsb46Nj6UTgw8zw2cfdm48nY7vApKNsv3vWP5tBfPLV91b60xZViuLJe2%2Fu3YwSa26kjL7d%2Bxs96kVxbV5Pm2Vnpy8iSHjWV7x4JJMifS3Pe8IP60Pc2xG4KX4hL%2F7uuFb7Mb8%2FEuqPODn6u%2F0Nvm4bdn5Re%2Bmy%2BUJ%2FP47S5h581yX5MHTm42OKcIHDdOgJd7axW2j4TliTTbBFuXtETy0TrsY9xfnBMml5olPWI%2FwKeLtypmABDPwd4WB%2F6ZnJL%2BIMUscRo9aR5zBkQ1sW2K6KdGK2F9nXWdA0M%2BJNhcgZNUjZPvve7sEIGFQFCoQK0FkGRhaCAZNEgEi6kQHmfxUZuQx9eLFjE6mpEdRUctsujRcUr6m5hoossTQxUpzAl6QRnYQ%2BB7v%2FDccz2fWHbejpw5e3FcF5gs11nvSHNF0MbEPgu5cMi4nyZfbB3bDi%2FDZLLMdRseLyklMg0GmRKDTNQVlyIjMrRKJj2ARkOmDMJX%2F2R%2BgPAlqTRKEit%2BkV92BZM8PJiyaJ3AJDLCvM5ASeoMJIUZGIyvhWBgRkfidMKYQ7ZezYzMdZSrw3NfWS7Pa6KmUCClJj7uq13jvmOepGoEFq7um3Y8KPetnqPYIHU2R6EaUzne2dOw9M19j0IF21TZCzAhdbblr3FQyRgNXgEdhQFOavOxawXOW%2Fk%2BWIAlV3j0HHKHl7jJ8om0h4P36q9w8qNiXQz6MQDHCugnhoHqhyBsnQun7cMTDpdvF%2Bns%2B82dIe4xd40M0Ru8pUZGw8tb4iS0P29pyV1khY%2B%2FaGof%2FsJO7qbRcaZEc6SYVndxXQdmzbjqM8pV31jnUECRpDGmB4HrHMpIAcPsRoqYmBUq9Zi%2FRcRWbDfC6hwW9A1K%2FLGSrcCClcE2U3Drjm1GLtt7xoTQl3LKn6khRZwQA6fOdEmkDw8nBaQdA0CJId8ODSVF7BultDCtVz9K4w2HMsy%2FZZoaljDVWTSUEMXMw3T5p%2Fk0Xg5UUankgOuMJNHV6cL8Yd7%2F8ThiEoDar0g0CazCpjsSGEl834FchOUXQ0nhHMjpVPnJvDenS3OCVDd0zX988mkdfpo9TX%2BffzeX43ViUQT8sJJbVinTmdClaBTaoQyxTJqeH2y8tbezXDO3Alzyc%2B49b58Q9C8OgnOyz8R6DbwyffjkBM%2BFzz%2FDrkhCG7cWp6TnqHEuwV9HI4k1hvecMnnoSjFFvkBnbZXktrEzxMKj7MAqQ85mSrV6Vw4si0MEqQZKrKXp7lCqUXW8q1CSJ%2FfPz8VGPGaRkrbzURu1rh%2B2laNxUMqmCBOLpsqmBvq5IGy2pT0qNcbL4D0B9ekJcNtcY08QtX49ga7kohpbK8iQU0qk%2FCQyJCRZY0giXOtuhbHGFLIlF7SQacRQrELP07WETH9G5fWD7Ft5vCzKcISxhC2uSwdKDZG0EH5XrnU4OKsLEVgoRmCxIvwyc%2B7BZdyxiNxXaIerxypMyOqGdkkCHcGdNh3H9nTfZ%2FNZnlmhadxKtHiXVV9%2BoIC4IRpGMz%2FQYdYIO%2BraD3jtY%2BmLKQiwApWSpkwhuHOha6au20Py%2FsQAUnOembkxDm8ARZpscPaGW%2Bv1oY9bKCRRw632TKv2O27TmWK0TEGApablbu9M3ap8fBqmNL2io66ZujV7HTpTEOBsw8WHY6rGEkX9cragIdapaOuyPPiy8%2BJ6wa3aMu%2ByU2tT3QBJrMZzpUHp0x2o7Vhwdb6uO6hyRZi5ehN16w5zXZ7LdphEqsgXkPlKW736CnyjWW7qK%2FANSCSCe2lpwz28jsRjw30aT%2Fmrri0GpX4lMfgeZmNHQ0AalWsGpdZ84TpJ7H1fuBO%2BCCIqT1Q6uUKFFB%2B2HrHvkGcJV0laz2a0Pj0lWzyBm5yu9hSgwsqck1u9xg6%2FD12GUEw1HdMSfIMT6m5dM1XjnewPzVQlwLVTQlgw8maq3YJRKxWMAr%2FJuN%2BCsZLF2voBmIwRZ51bb3U5vEf9oNdlD7g3vrF%2BoIIZl7d%2BoI992UMF401rLNHKFR11zFQaJ0bLVCXATZmSOY8pA90eYj8aWRTGtclKVY%2Bs5OC7X8NoszgV%2BsqNep0MFZl6NbrpdKgYVFe8B293u0I%2Biz%2B0ttamQ%2BEKVsuNfYE0839QG5%2Be%2F5tfyfwf)
