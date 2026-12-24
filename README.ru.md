# ChatGPT Desktop на Steam Deck (SteamOS)

[English](README.md)

Ручная установка и обновление **официального ChatGPT Desktop с Codex** на Steam Deck в Desktop Mode (KDE). Без sudo, pacman и изменения системного раздела.

## Что реально проверено

24 декабря 2026 года я вручную обновил ранее установленное приложение из Arch-пакета до версии **26.1218.51550** на Steam Deck x86_64.

| Проверка | Результат |
| --- | --- |
| Загрузка официального пакета | Подтверждено |
| Проверка цифровой подписи и отпечатка ключа | Подтверждено |
| Копирование профиля Codex | Подтверждено |
| Распаковка и проверка прямых зависимостей | Подтверждено |
| Запуск новой сборки | Подтверждено |
| Сохранение авторизации | Подтверждено |
| Перенос новой сборки на прежний путь | Подтверждено |
| Создание KDE-ярлыка и назначение иконки | Команды выполнены |
| Доступ ко всем старым локальным проектам | Подтверждаю |
| Установка с нуля | Подтверждаю |
| Gaming Mode, автоматические обновления | Не проверены |

Метод основан на [комментарии Exdraui от 30 октября](https://github.com/openai/codex/discussions/41527#discussioncomment-19293304). Подробные шаги воспроизводят мой сценарий **обновления**. Также подтверждаю, что установка с нуля работает.

### Установка с нуля

Выполни шаги 2–4 для скачивания и проверки пакета. Если прежней установки и профиля нет, шаги 1 и 5 не нужны. В шаге 6 распакуй пакет сразу в новый пустой каталог `~/.local/opt/chatgpt-arch-test` вместо `chatgpt-new` и соответственно измени пути в проверке зависимостей. Запусти приложение из этого каталога и авторизуйся. Перемещение и удаление старой сборки (шаг 8) пропусти, затем создай ярлык по шагу 9. Не перезаписывай существующие профили и каталоги приложения.

## 1. Определи существующую установку

В Desktop Mode открой Konsole:

```bash
command -v chatgpt
readlink -f ~/.local/bin/chatgpt
ls -lah ~/.local/opt/
grep -E '^(Exec|Icon)=' ~/.local/share/applications/*chatgpt*.desktop
```

У меня прежняя сборка была в `~/.local/opt/chatgpt-arch-test`, соответствующий ярлык не был найден. Если у тебя иной путь, не копируй команды перемещения или удаления вслепую.

## 2. Узнай актуальную версию

Скачай официальный скрипт OpenAI, **не запуская его**:

```bash
cd ~/Downloads
curl -fL -o install-arch.sh https://persistent.oaistatic.com/codex-app-prod/linux/install-arch.sh
grep -nEi 'version|pkg\.tar|https://|x86_64' install-arch.sh
```

На момент проверки были указаны версии 26.1218.51550, 26.1218.42203 и 26.1215.61830. Я использовал первую. Для будущих обновлений нужно заново сверить метаданные, URL и отпечаток ключа. Не запускай официальный Arch-установщик с sudo на SteamOS.

## 3. Скачай пакет и проверь метаданные подписи

```bash
cd ~/Downloads
curl -fL --retry 2 -O https://persistent.oaistatic.com/codex-app-prod/linux/arch/26.1218.51550/x86_64/chatgpt-bin-26.1218.51550-1-x86_64.pkg.tar.zst
ls -lh chatgpt-bin-26.1218.51550-1-x86_64.pkg.tar.zst
sed -n '1,100p' install-arch.sh
```

## 4. Проверь цифровую подпись

```bash
(
  set -e
  cd ~/Downloads
  BASE="https://persistent.oaistatic.com/codex-app-prod/linux/arch/26.1218.51550"
  PKG="chatgpt-bin-26.1218.51550-1-x86_64.pkg.tar.zst"

  curl -fL -O "$BASE/repository-signing-key.gpg"
  curl -fL -O "$BASE/x86_64/$PKG.sig"

  VERIFY=$(mktemp -d)
  chmod 700 "$VERIFY"

  FPR=$(gpg --homedir "$VERIFY" --batch --show-keys --with-colons repository-signing-key.gpg | awk -F: '$1=="pub"{p=1} $1=="sub"{p=0} $1=="fpr" && p{print $10;p=0}')

  test "$FPR" = "3BFA0E4AE8B8CC16A2D9BA684A3B4A566C4660E4" || {
    echo "ERROR: fingerprint mismatch"
    exit 1
  }

  gpg --homedir "$VERIFY" --batch --import repository-signing-key.gpg
  gpg --homedir "$VERIFY" --batch --verify "$PKG.sig" "$PKG"
)
```

Я получил действительную подпись «Codex Linux Repository». Отпечаток ключа совпал с указанным в официальном скрипте. Предупреждение GPG об отсутствии доверенной заверяющей подписи не означает, что проверка пакета не прошла: отпечаток сверялся отдельно. При ошибке подписи или отпечатка продолжать нельзя. Для будущих версий отпечаток нужно сверять заново.

## 5. Найди и сохрани пользовательские данные

```bash
find ~/.config ~/.local/share ~/.cache ~/.codex \
  -maxdepth 2 -type d \
  \( -iname '*chatgpt*' -o -iname '*codex*' -o -name '.codex' \) \
  2>/dev/null
du -sh ~/.local/opt/chatgpt-arch-test
df -h ~
```

У меня были найдены `~/.config/Codex` и `~/.codex`.

Полностью закрой ChatGPT и Codex:

```bash
BACKUP="$HOME/.local/backups/chatgpt-$(date +%Y%m%d-%H%M%S)"
mkdir -p -m 700 "$BACKUP"
cp -a ~/.config/Codex ~/.codex "$BACKUP/"
du -sh "$BACKUP"
```

Моя резервная копия заняла около 1,1 ГБ. **Не публикуй свою резервную копию:** она может содержать приватную информацию и токены. Это копия профиля, а не произвольных папок проектов вне этих каталогов.

## 6. Распакуй новую сборку рядом со старой

```bash
mkdir -p ~/.local/opt/chatgpt-new
tar --zstd -xf ~/Downloads/chatgpt-bin-26.1218.51550-1-x86_64.pkg.tar.zst \
  -C ~/.local/opt/chatgpt-new

ls -lh ~/.local/opt/chatgpt-new/usr/lib/chatgpt/ChatGPT
ldd ~/.local/opt/chatgpt-new/usr/lib/chatgpt/ChatGPT | grep 'not found'
```

У меня исполняемый файл весил 321 МБ, прямых отсутствующих библиотек не обнаружено. Код grep 1 без вывода нормален; это не доказывает полноценную совместимость всех функций.

## 7. Запусти и проверь

```bash
~/.local/opt/chatgpt-new/usr/lib/chatgpt/ChatGPT
```

У меня приложение запустилось, прежняя авторизация сохранилась. Я подтверждаю, что доступ ко всем старым проектам сохранился.

До замены старой версии отдельно проверь историю, старые проекты, доступ к их файлам и номер версии. Новая версия может мигрировать общий профиль.

## 8. Замени старую сборку

Полностью закрой ChatGPT. Убедись, что каталога chatgpt-old ещё нет, и пути соответствуют твоей установке:

```bash
mv ~/.local/opt/chatgpt-arch-test ~/.local/opt/chatgpt-old
mv ~/.local/opt/chatgpt-new ~/.local/opt/chatgpt-arch-test
```

Я выполнил эти команды на своём Steam Deck. Теперь запуск:

```bash
~/.local/opt/chatgpt-arch-test/usr/lib/chatgpt/ChatGPT
```

Сохрани старую сборку до проверки. Откат бинарника не отменяет возможные изменения профиля; восстановление профиля из копии я отдельно не проверял.

### Необязательная очистка

На моём Steam Deck старая директория содержала стандартные элементы Arch-пакета: .BUILDINFO, .INSTALL, .MTREE, .PKGINFO, etc и usr.

Проверь содержимое:

```bash
ls -lah ~/.local/opt/chatgpt-old
```

Только если в ней нет пользовательских файлов или проектов, а новая версия полностью проверена, можно удалить именно старую сборку:

```bash
rm -rf -- ~/.local/opt/chatgpt-old
```

Удаление необратимо; команда не затрагивает внешние каталоги проектов, `~/.codex`, `~/.config/Codex` или резервную копию.

## 9. Создай ярлык KDE

```bash
mkdir -p ~/.local/share/applications
cat > ~/.local/share/applications/chatgpt.desktop <<EOF_LAUNCHER
[Desktop Entry]
Name=ChatGPT
Exec=$HOME/.local/opt/chatgpt-arch-test/usr/lib/chatgpt/ChatGPT
Icon=applications-internet
Type=Application
Terminal=false
Categories=Network;Utility;
EOF_LAUNCHER
```

Найди оригинальную иконку:

```bash
find ~/.local/opt/chatgpt-arch-test/usr/share \
  -type f \( -iname '*.png' -o -iname '*.svg' \)
```

Я обнаружил `usr/share/pixmaps/chatgpt.png` внутри пакета. Пропиши её путь и обнови кэш KDE:

```bash
sed -i "s|^Icon=.*|Icon=$HOME/.local/opt/chatgpt-arch-test/usr/share/pixmaps/chatgpt.png|" ~/.local/share/applications/chatgpt.desktop
kbuildsycoca6
```

**Поздравляю!**
