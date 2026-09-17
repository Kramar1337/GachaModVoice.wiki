# GachaModVoice — Wiki

Здесь собраны настройки, запуск и решения проблем — по лаунчеру и по каждой игре отдельно.

**Ссылки:** [Boosty](https://boosty.to/kramar1337) · [Telegram](https://t.me/GachaModVoice) · [YouTube](https://www.youtube.com/@Kranulingus1337)

---

## Лаунчер

<details>
<summary><b>Возможности и настройки</b></summary>

<br>

**Возможности лаунчера:**

- выбор сервера загрузки RU / EU
- пауза и возобновление загрузки
- автоопределение пути для игр, установленных официальным лаунчером
- ручное указание пути к игре
- автоустановка и автообновление русификатора
- переключение озвучки на мужского или женского главного героя
- логирование ошибок

**Чего лаунчер не умеет:**

- бэкапов оригинальных файлов нет. Если файлы устарели или испортились — проверьте целостность игры через официальный лаунчер, он перекачает оригиналы.

</details>

<details>
<summary><b>Антивирус / Защитник Windows блокирует файлы</b></summary>

<br>

Если включён Защитник Windows (или сторонний антивирус), добавьте в исключения:

- папку игры
- папку русификатора

</details>

---

## Игры

### Zenless Zone Zero

<details>
<summary><b>Установка</b></summary>

<br>

⚠️ Установка сильно отличается от других игр. Внимательно прочитайте текст ниже.
 
У игры есть проверка целостности файлов, но это не проблема, скорее неудобство.
 
*Дай Вей заранее знал что я буду делать русификатор, поэтому оставил мне эксплойт.*
 
### Первый запуск
 
1. Выбираем игру, нажимаем «Загрузить».
2. Если у игры нестандартный путь — указать путь к exe игры вручную.
3. Жмём «Установить».
4. Русификатор перемещает звуковые файлы игры в другую папку и создаёт символьную ссылку, затем делает копию звуковых файлов и патчит их русификатором. В итоге получается 2 пачки файлов: оригинальные и модифицированные. По умолчанию подключены оригинальные.
### Порядок запуска игры
 
Далее нужно в правильной последовательности отдавать игре нужные файлы:
 
1. Запускаем игру.
2. В русификаторе жмём кнопку **Origin**.
3. В игре жмём «Нажмите чтобы играть» — игра проверит файлы.
4. Как только проверка завершится — переключаемся на **Mod** в русификаторе.
5. В игре снова жмём «Нажмите, чтобы играть».
### Как это работает
 
У игры 4 фазы:
 
- запуск
- авторизация
- вход в мир
- завершение игры
Перед авторизацией нужно отдать оригиналы игры, а как пройдёт проверка — переключиться на мод. Переключать «Origin / Mod» нужно **при каждом запуске**.
 
Суть: при запуске игры, после нажатия авторизации, идёт проверка файлов.
 
- Переключить файлы на оригинальные — кнопка **Origin**.
- После проверки файлов нажать кнопку **Mod**.
- Далее войти в мир.
### ⚠️ Важно
 
Если отдать игре мод-файлы на проверку, игра их испортит / откатит. Не нужно смотреть на загрузку — в игре нажать Alt+F4 (закрыть игру), в русификаторе нажать «Установить» и подтвердить. Русификатор починит мод-файлы.
 
Оригиналы и копия лежат тут: `ZenlessZoneZero Game\ZZZkramar`
 
### Как удалить русификатор
 
**Автоматически:** в лаунчере нажать «...», далее удалить файлы.
 
**Вручную:**
 
1. Удалить символьную ссылку «En» в папках:
   - `ZenlessZoneZero Game\ZenlessZoneZero_Data\Persistent\Audio\Windows\Full`
   - `ZenlessZoneZero Game\ZenlessZoneZero_Data\StreamingAssets\Audio\Windows\Full`
2. Удалить папку `ZenlessZoneZero Game\ZZZkramar`
3. Проверить целостность кеша в официальном лаунчере.

</details>


### Genshin Impact

<details>
<summary><b>Как это работает</b></summary>

<br>

Скрипт перебирает и перезаписывает файлы.

Если автоопределение не сработало, укажите путь к exe игры в настройках лаунчера.

Пример:
`C:\Genshin Impact game\GenshinImpact.exe`

</details>

<details>
<summary><b>Какие файлы затрагивает русификатор</b></summary>

<br>

**Озвучка:**

- `Genshin Impact game\GenshinImpact_Data\Persistent\AudioAssets\English(US)`
- `Genshin Impact game\GenshinImpact_Data\StreamingAssets\AudioAssets\English(US)`

**Катсцены:**

- `Genshin Impact game\GenshinImpact_Data\Persistent\VideoAssets\StandaloneWindows64`
- `Genshin Impact game\GenshinImpact_Data\StreamingAssets\VideoAssets\StandaloneWindows64`

**Как удалить русификатор:** в официальном лаунчере нажмите проверку целостности кеша — игра удалит изменённые файлы и перекачает оригинальные паки.

</details>

<details>
<summary><b>Известные проблемы</b></summary>

<br>

При крупных обновлениях игра проверяет файлы и перекачивает ~50 ГБ оригинальных данных.

</details>

---

### Honkai: Star Rail

<details>
<summary><b>Как это работает</b></summary>

<br>

Скрипт перебирает и перезаписывает файлы.

Если автоопределение не сработало, укажите путь к exe игры в настройках лаунчера.

Пример:
`C:\Star Rail Games\StarRail.exe`

</details>

<details>
<summary><b>Какие файлы затрагивает русификатор</b></summary>

<br>

**Озвучка:**

- `Star Rail Games\StarRail_Data\Persistent\Audio\AudioPackage\Windows\English`
- `Star Rail Games\StarRail_Data\StreamingAssets\Audio\AudioPackage\Windows\English`

**Катсцены:**

- `Star Rail Games\StarRail_Data\Persistent\Video\Windows\CS_Chap*`
- `Star Rail Games\StarRail_Data\StreamingAssets\Video\Windows\CS_Chap*`

**Как удалить русификатор:** в официальном лаунчере нажмите проверку целостности кеша — игра удалит изменённые файлы и перекачает оригинальные паки.

</details>

<details>
<summary><b>Известные проблемы</b></summary>

<br>

При крупных обновлениях игра проверяет файлы и перекачивает ~50 ГБ оригинальных данных.

</details>

---

### Neverness to Everness

<details>
<summary><b>Как это работает</b></summary>

<br>

Прокси-библиотека `version.dll` загружает байпасер `UniversalSigBypasser.asi`, после чего игра загружает паки из папки `HT\Content\Paks\~mods`, не проверяя подпись.

Если автоопределение не сработало, укажите путь в настройках лаунчера (на выбор):

- ярлык игры
- ярлык лаунчера
- exe игры
- exe лаунчера

Пример:
`C:\Neverness To Everness\NTEGlobal\NTEGlobalLauncher.exe`

</details>

<details>
<summary><b>Какие файлы затрагивает русификатор</b></summary>

<br>

- `Neverness To Everness\Client\WindowsNoEditor\HT\Content\Paks\~mods\pakchunk3-Windows_audio_P.pak`
- `Neverness To Everness\Client\WindowsNoEditor\HT\Content\Paks\~mods\pakchunk3-Windows_audio_P.ucas`
- `Neverness To Everness\Client\WindowsNoEditor\HT\Content\Paks\~mods\pakchunk3-Windows_audio_P.utoc`
- `Neverness To Everness\Client\WindowsNoEditor\HT\Content\Paks\~mods\pakchunk3-Windows_audiof_P.pak`
- `Neverness To Everness\Client\WindowsNoEditor\HT\Content\Paks\~mods\pakchunk3-Windows_audiof_P.ucas`
- `Neverness To Everness\Client\WindowsNoEditor\HT\Content\Paks\~mods\pakchunk3-Windows_audiof_P.utoc`
- `Neverness To Everness\Client\WindowsNoEditor\HT\Binaries\Win64\version.dll`
- `Neverness To Everness\Client\WindowsNoEditor\HT\Binaries\Win64\UniversalSigBypasser.asi`
- `Neverness To Everness\Client\WindowsNoEditor\HT\Binaries\Win64\SigBypasser.log`

**Как удалить русификатор:** удалить перечисленные файлы вручную.

</details>

---

### Arknights: Endfield

<details>
<summary><b>Как это работает</b></summary>

<br>

⚠️ Самая проблемная игра.

Русификатор расшифровывает и патчит звуковые архивы и таблицу таймингов. При каждом обновлении игра проверяет паки и переключается обратно на оригинальные файлы, поэтому патч нужно накатывать заново.

**Алгоритм действий после выхода обновления:**

1. Видим обновление в меню игры.
2. Ждём завершения обновления.
3. Закрываем игру.
4. Патчим файлы русификатором (запускаем лаунчер GachaModVoice → «Играть»).

Если автоопределение пути не сработало (например, версия из Steam), укажите путь в настройках лаунчера (на выбор):

- exe игры
- exe лаунчера

Пример:
`C:\GRYPHLINK\games\EndField Game\Endfield.exe`

</details>

<details>
<summary><b>Какие файлы затрагивает русификатор</b></summary>

<br>

**Звуковые архивы:**

- `GRYPHLINK\games\EndField Game\Endfield_Data\Persistent\VFS\A31457D0\1337228*.chk`
- `GRYPHLINK\games\EndField Game\Endfield_Data\Persistent\VFS\A31457D0\A31457D0.blc`

либо

- `GRYPHLINK\games\EndField Game\Endfield_Data\StreamingAssets\VFS\A31457D0\1337228*.chk`
- `GRYPHLINK\games\EndField Game\Endfield_Data\StreamingAssets\VFS\A31457D0\A31457D0.blc`

**Таблица таймингов** (последние 2 изменённых файла в папке):

- `GRYPHLINK\games\EndField Game\Endfield_Data\Persistent\VFS\42A8FCA6\`

либо

- `GRYPHLINK\games\EndField Game\Endfield_Data\StreamingAssets\VFS\42A8FCA6\`

**Как удалить русификатор:** в официальном лаунчере нажмите проверку целостности кеша — игра удалит изменённые файлы и перекачает оригинальные паки.

</details>

<details>
<summary><b>Известные проблемы</b></summary>

<br>

При каждом обновлении игры русификатор нужно перепатчивать заново — см. алгоритм выше («Как это работает»): дождаться завершения обновления → закрыть игру → запустить лаунчер и нажать «Играть».

</details>

---

*Wiki дополняется по мере поступления вопросов от пользователей.*