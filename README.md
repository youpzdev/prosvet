<div align="center">

<img src="assets/icon.png" width="96" alt="">

# Prosvet

Обход блокировок для Windows: одна кнопка вместо папки с bat-файлами.

[![Версия](https://img.shields.io/github/v/release/youpzdev/prosvet?label=версия&color=2da44e)](../../releases/latest)
[![Скачивания](https://img.shields.io/github/downloads/youpzdev/prosvet/total?label=скачали&color=2da44e)](../../releases)
![Windows 10 и 11](https://img.shields.io/badge/Windows-10%20и%2011-2da44e)

### [Скачать последнюю версию](../../releases/latest)

<img src="assets/screens.webp" width="900" alt="Prosvet: главный экран, замер сайтов и подбор стратегии">

<sub>Цифры на снимках взяты для примера, у вас будут свои.</sub>

<br>

</div>

Prosvet работает на движке [zapret](https://github.com/bol-van/zapret). Движок отличный, но
стратегию для него надо искать руками, перебирая файлы с именами вроде `general (ALT7).bat`.
Здесь перебор делает программа, а вам остается кнопка.

Пока обход выключен, фон серый. Включили, и он стал цветным.

## <img src="assets/icons/power.svg" width="26" align="absmiddle" alt=""> Что внутри

<table>
<tr>
<td width="60" align="center"><img src="assets/icons/measure.svg" width="28" height="28" alt=""></td>
<td><b>Замер.</b> Показывает, какие сайты молчат, и ищет причину: подмену DNS, прокси, чужой туннель, второй обходчик.</td>
</tr>
<tr>
<td width="60" align="center"><img src="assets/icons/tune.svg" width="28" height="28" alt=""></td>
<td><b>Подбор.</b> Перебирает стратегии на вашем провайдере и сохраняет ту, что оживила больше сайтов. Можно выбрать и вручную.</td>
</tr>
<tr>
<td width="60" align="center"><img src="assets/icons/pause.svg" width="28" height="28" alt=""></td>
<td><b>Пауза рядом с VPN.</b> Если поднят VPN или запущен другой обходчик, движок ждет и не портит соединение.</td>
</tr>
<tr>
<td width="60" align="center"><img src="assets/icons/list.svg" width="28" height="28" alt=""></td>
<td><b>Свои домены и игры.</b> Списки сайтов и исключений, импорт из файла, порты и адреса игровых серверов.</td>
</tr>
<tr>
<td width="60" align="center"><img src="assets/icons/update.svg" width="28" height="28" alt=""></td>
<td><b>Обновления.</b> Ставятся из программы, но только с верной подписью.</td>
</tr>
</table>

## <img src="assets/icons/install.svg" width="26" align="absmiddle" alt=""> Установка

1. Скачайте `prosvet-*.exe` со [страницы релизов](../../releases/latest).
2. Запустите. Windows спросит права администратора: они нужны службе и драйверу WinDivert,
   через который движок видит трафик.
3. Откройте "Подбор" и дождитесь результата.

Сертификата у программы нет, поэтому Windows покажет синее окно SmartScreen. Нажмите
"Подробнее", затем "Выполнить в любом случае". Перед этим лучше сверить файл, как описано ниже.

## <img src="assets/icons/shield.svg" width="26" align="absmiddle" alt=""> Как проверить файл

Под видом обходчиков часто раздают стилеры и майнеры. Типичная схема: архив под паролем и
просьба отключить антивирус. Prosvet выкладывается только в релизах этого репозитория, без
зеркал и архивов, и отключить антивирус никогда не попросит.

Посчитайте сумму скачанного файла:

```powershell
Get-FileHash .\prosvet-*.exe -Algorithm SHA256
```

Она должна совпасть со строкой в `checksums.txt` из того же релиза. Не совпала, значит файл
не запускайте.

Рядом лежит `checksums.txt.sig`, подпись этих сумм. Открытый ключ вшит в программу, и
встроенное обновление без верной подписи не поставится, даже если подменят сам релиз.

На WinDivert антивирус может ругаться как на потенциально опасный инструмент: он перехватывает
трафик, это его работа. А вот `Stealer`, `Miner` или `Injector` в названии угрозы означают, что
файл надо удалить и написать в [Issues](../../issues).

## <img src="assets/icons/limit.svg" width="26" align="absmiddle" alt=""> Когда не поможет

Обход обманывает фильтр, который смотрит внутрь пакетов. Против другого он бессилен:

- сайт заблокирован по IP;
- оператор пускает только на разрешенные сайты, как при отключениях мобильного интернета;
- сервис сам закрыт для вашей страны.

Тут нужен VPN. Подмену DNS замер тоже покажет, но чинится она в настройках сети.

## <img src="assets/icons/question.svg" width="26" align="absmiddle" alt=""> Вопросы

<details>
<summary>Написано "служба не запущена"</summary>
<br>

Без службы обход не включится. Поставьте последнюю версию поверх старой. Если не помогло,
откройте Issue и приложите `C:\ProgramData\Prosvet\prosvet-install.log`.

</details>

<details>
<summary>Обход включен, а сайт не открывается</summary>
<br>

Запустите "Замер": он покажет, что мешает. Если помех нет, повторите "Подбор". Провайдеры
меняют фильтры, и стратегия, которая работала месяц назад, могла устареть.

</details>

<details>
<summary>Куда программа ходит в интернет</summary>
<br>

К проверяемым сайтам, к `dns.google`, чтобы заметить подмену DNS, и на GitHub за обновлениями.
Статистику она не собирает.

</details>

<details>
<summary>Что останется после удаления</summary>
<br>

Программа и служба удаляются. Настройки и ваши списки остаются в `C:\ProgramData\Prosvet`,
папку можно стереть руками.

</details>

## <img src="assets/icons/engine.svg" width="26" align="absmiddle" alt=""> Движок

Обход делает [zapret](https://github.com/bol-van/zapret) автора bol-van, трафик перехватывает
[WinDivert](https://github.com/basil00/WinDivert). У обоих свои лицензии.
