# Сторонние компоненты «Читаю чат»

В [репозитории](https://github.com/Koffelov/chat-reader) и в архиве для Windows рядом с этим документом лежит папка `third-party`. Пути `app/runtime` и `app/vosk` ниже относятся к распакованному архиву. Каждый компонент сохраняет свою лицензию.

## Распознавание речи

[Vosk API 0.3.45](https://github.com/alphacep/vosk-api/tree/v0.3.45) и русская модель [vosk-model-small-ru-0.22](https://alphacephei.com/vosk/models) от Alpha Cephei распространяются по Apache License 2.0. Текст лицензии находится в `app/vosk/Apache-2.0.txt`. В архив вошли [модель](https://alphacephei.com/vosk/models/vosk-model-small-ru-0.22.zip) и четыре DLL без изменений из [пакета Vosk для Windows x64](https://pypi.org/project/vosk/0.3.45/#files).

В [сборке Vosk для Windows](https://github.com/alphacep/vosk-api/blob/v0.3.45/travis/Dockerfile.win) используются следующие компоненты.

| Компонент | Авторы и условия |
|---|---|
| [Kaldi](https://github.com/alphacep/kaldi/tree/vosk-android) | [Авторы Kaldi и Apache 2.0](third-party/Kaldi.txt) |
| [OpenFst](https://github.com/alphacep/openfst) | Google LLC, [Apache 2.0](third-party/OpenFst.txt) |
| [OpenBLAS 0.3.20](https://github.com/OpenMathLib/OpenBLAS/tree/v0.3.20) | The OpenBLAS Project, [BSD-3-Clause](third-party/OpenBLAS.txt). Включает [GotoBLAS](third-party/GotoBLAS.txt) Университета Техаса в Остине |
| [CLAPACK 3.2.1](https://github.com/alphacep/clapack/tree/v3.2.1) | University of Tennessee, [BSD-3-Clause](third-party/CLAPACK.txt). Для libf2c действуют [условия AT&T, Lucent Technologies и Bellcore](third-party/libf2c.txt) |
| [SimpleJSON](https://github.com/alphacep/vosk-api/blob/v0.3.45/src/json.h) | nbsdx, WTFPL |

## Библиотеки GCC и MinGW-w64

`libgcc_s_seh-1.dll` и `libstdc++-6.dll` принадлежат Free Software Foundation и другим участникам GCC. Применяется [GNU GPL версии 3](third-party/GCC-GPL-3.0.txt) с [GCC Runtime Library Exception 3.1](third-party/GCC-Runtime-Exception-3.1.txt). Для `libwinpthread-1.dll` сохранены [условия Winpthreads](third-party/Winpthreads.txt) проекта MinGW-w64 и Lockless Inc. См. также [лицензию MinGW-w64](third-party/MinGW-w64.txt) и [уведомления для среды выполнения](third-party/MinGW-w64-runtime.txt).

### Исходники и инструкции сборки

Контрольные суммы SHA-256 трёх DLL совпадают с файлами Debian 11 из пакетов `gcc-mingw-w64-x86-64-posix-runtime 10.2.1-6+24.2` и `mingw-w64-x86-64-dev 8.0.0-1`. Ниже даны прямые ссылки на соответствующие исходники, изменения Debian и сценарии сборки.

- GCC 10.2.1-6 — [исходники](https://deb.debian.org/debian/pool/main/g/gcc-10/gcc-10_10.2.1.orig.tar.xz), [изменения Debian](https://deb.debian.org/debian/pool/main/g/gcc-10/gcc-10_10.2.1-6.debian.tar.xz), [описание и контрольные суммы](https://deb.debian.org/debian/pool/main/g/gcc-10/gcc-10_10.2.1-6.dsc).
- gcc-mingw-w64 24.2 — [сценарии кросс-сборки](https://deb.debian.org/debian/pool/main/g/gcc-mingw-w64/gcc-mingw-w64_24.2.tar.xz), [описание и контрольные суммы](https://deb.debian.org/debian/pool/main/g/gcc-mingw-w64/gcc-mingw-w64_24.2.dsc).
- MinGW-w64 8.0.0-1 — [исходники](https://deb.debian.org/debian/pool/main/m/mingw-w64/mingw-w64_8.0.0.orig.tar.bz2), [изменения Debian](https://deb.debian.org/debian/pool/main/m/mingw-w64/mingw-w64_8.0.0-1.debian.tar.xz), [описание и контрольные суммы](https://deb.debian.org/debian/pool/main/m/mingw-w64/mingw-w64_8.0.0-1.dsc).

## Python и звук

В `app/runtime` используется [встраиваемый CPython 3.12.10 для Windows x64](https://www.python.org/downloads/release/python-31210/) от Python Software Foundation. [Лицензия PSF версии 2](https://docs.python.org/3.12/license.html) и уведомления о включённых компонентах находятся в `app/runtime/LICENSE.txt`.

В `python312._pth` добавлен путь к папке приложения. Из пакета исключены `pyexpat.pyd`, `winsound.pyd`, `_bz2.pyd`, `_lzma.pyd`, `_msi.pyd`, `_sqlite3.pyd`, `sqlite3.dll`, `python.cat`, `vcruntime140.dll` и `vcruntime140_1.dll`. Остальные файлы пакета CPython сохранены без изменений.

Две библиотеки `vcruntime140.dll` и `vcruntime140_1.dll` приложение использует из установленного в Windows пакета [Microsoft Visual C++ Redistributable x64](https://learn.microsoft.com/ru-ru/cpp/windows/latest-supported-vc-redist). Этот пакет Microsoft распространяет отдельно.

| Компонент | Авторы и условия |
|---|---|
| [OpenSSL 3.0.16](https://github.com/openssl/openssl/tree/openssl-3.0.16) | The OpenSSL Project, Apache 2.0. Текст в `app/runtime/LICENSE.txt` |
| [libffi 3.4.4](https://github.com/libffi/libffi/tree/v3.4.4) | Anthony Green, Red Hat и другие участники, MIT. Текст в `app/runtime/LICENSE.txt` |
| [zlib 1.3.1](https://github.com/madler/zlib/tree/v1.3.1) | Jean-loup Gailly и Mark Adler, [лицензия zlib](third-party/zlib.txt) |
| [CFFI 2.1.1](https://pypi.org/project/cffi/2.1.1/) | Разработчики CFFI. Модуль `_cffi_backend` распространяется по MIT-0, см. `app/runtime/cffi-LICENSE.txt` |
| [sounddevice 0.5.2](https://pypi.org/project/sounddevice/0.5.2/) | Matthias Geier, MIT. Текст в `app/runtime/sounddevice-LICENSE.txt` |
| [PortAudio V19.7.0-devel](https://github.com/spatialaudio/portaudio-binaries) | Ross Bencina и Phil Burk, MIT. Сборка без ASIO из пакета sounddevice. Текст в `app/runtime/portaudio-LICENSE.txt` |

## Графика и шрифт

В тренировочном режиме используются 44 неизменённых изображения PNG из [Twemoji](https://github.com/jdecked/twemoji). © Twitter, Inc. and other contributors. Лицензия [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) разрешает копирование, распространение и переработку с указанием авторства, ссылкой на лицензию и обозначением внесённых изменений. [Полный текст лицензии](third-party/Twemoji-CC-BY-4.0.txt).

Аватары, значки и эмоции Twitch и 7TV загружаются по запросу с серверов соответствующих сервисов. Эти файлы в архив не входят. Права на них сохраняют их владельцы.

Шрифт [Russo One](https://github.com/google/fonts/tree/main/ofl/russoone) используется только в оформлении репозитория и в архив для Windows не входит. © 2011–2012 Jovanny Lemonad. Зарезервированное название шрифта — Russo. Лицензия SIL Open Font License 1.1 находится в `assets/russoone-OFL.txt` в репозитории.
