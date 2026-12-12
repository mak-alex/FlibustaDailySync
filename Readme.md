**This project is retired.** The original documentation is kept below for reference. Active development of the home library and reader continues in Foliowake.

[![Foliowake, your home ebook library](docs/foliowake-banner.webp)](https://mak-alex.github.io/foliowake/)

Foliowake can catalog existing ZIP + INPX collections or browse and import books from an OPDS catalog. Keep a separate download workflow for scheduled daily archives.

[Foliowake on GitHub](https://github.com/mak-alex/foliowake) · [Downloads](https://github.com/mak-alex/foliowake/releases/latest)

Развитие FlibustaDailySync завершено. Уже скачанные коллекции ZIP + INPX можно подключить в Foliowake.

---

### FlibustaDailySync - A script to synchronize daily archives from Flibusta
#### Description
A script to synchronize daily archives from website Flibusta
#### Dependencies
  - lxml - pip install lxml --user (mandatory)
  - tqdm - pip install tqdm --user (mandatory)
  - urllib - pip install urllib --user (mandatory)
  - requests - pip install requests --user (mandatory)
  - argsparse - pip install argparse --user (mandatory)
#### Usage
    usage: flibusta_daily.py [-h] [-u URL] [-p PATH]

    A script to synchronize daily archives from website Flibusta

    optional arguments:
    -h, --help            show this help message and exit
    -u URL, --url URL     URL address, default: https://flibusta.is/
    -p PATH, --path PATH  The directory in which we will synchronize, default:
                            /tmp/
