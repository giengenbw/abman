<p align="center">
  <img src="assets/logo.png" alt="MAN AB checker" width="128" />
</p>

<h1 align="center">MAN AB checker</h1>

<p align="center">Internal local checker that compares a MAN Bestellunterlagen PDF with an Auftragsbestätigung (AB) PDF and writes review reports.</p>

<p align="center">
  <a href="#readme-en"><img alt="English" src="https://img.shields.io/badge/English-EN-0F766E?style=for-the-badge" /></a>
  <a href="#readme-de"><img alt="Deutsch" src="https://img.shields.io/badge/Deutsch-DE-0F766E?style=for-the-badge" /></a>
  <a href="#readme-zh"><img alt="中文" src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-ZH-0F766E?style=for-the-badge" /></a>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="version" src="https://img.shields.io/badge/version-n%2Fa-0F172A?style=flat-square" />
  <img alt="status" src="https://img.shields.io/badge/status-internal-B45309?style=flat-square" />
</p>

<a id="readme-en"></a>

## English

### Overview

This repository holds internal Python scripts for comparing MAN order documents (`Bestellunterlagen`) with a supplier order confirmation (`Auftragsbestätigung`, AB). The scripts extract text locally and apply fixed rules. They do not connect to SAP, and a passing result is not a commercial or technical approval.

There is no `requirements.txt` and no `LICENSE` file.

### What it does

The current comparison logic is in `ab_bestellunterlagen_checker_v3.py`. `ab_bestellunterlagen_checker_v4.py` imports that module and adds one check row per technical code. `ab_bestellunterlagen_checker_standalone.py` contains the same V4 behaviour without a separate import. Older files `ab_bestellunterlagen_checker.py` and `ab_bestellunterlagen_checker_v2.py` remain in the tree; use `--help` on the file you actually run.

Checked items in V3/V4:

- `Angebotsnummer` on the order document against `Kundenbestellung` on the AB. By default the comparison is strict. `--ignore-version` strips a trailing `_V` plus digits.
- Net price (`Preis pro Fahrzeug` or `Summe Preis gesamt` against `Nettobetrag`).
- Model (`Variantenbeschreibung`), wheelbase, power in kW, total weight, front- and rear-axle load, trailer weight (`Anhängelast`), and gross train weight. Numeric fields ignore German thousands separators. The first column of a load row is used when several values are extracted.
- Delivery text, loosely normalized. Status is `WARNING` unless both sides extract and match; the note says the delivery wording still needs a human check.
- Configuration codes matched by `CODE_RE`: `0P…`, `DE…`, `ZLS` plus two digits, `ZS…`, `ZF…`. A required code missing from the AB is an error. A missing code whose nearby description contains `Ohne` is ignored. Extra AB codes are reported and are not automatic errors. V4 writes one row per code with status `OK`, `ERROR`, `IGNORED`, or `INFO`.
- Payment terms and delivery address are always `REVIEW`.

Outputs for a base name `AB_Check_Report` (V3 writer, also used by V4 and the standalone script):

- `AB_Check_Report.json`
- `AB_Check_Report.csv` (UTF-8 with BOM)
- `AB_Check_Report_ZH.html`
- `AB_Check_Report_DE.html`

Overall text is `不正确/需供应商澄清` if any check is `ERROR`, otherwise `需人工复核` if any check is `WARNING` or `REVIEW`, otherwise `正确`. Because payment and address are `REVIEW`, a normal run is at least “manual review”. Exit code `0` means no `ERROR`. Exit code `2` means at least one `ERROR` (argparse also uses code 2 for bad arguments). Other failures, such as a missing PDF tool, raise an exception.

Text extraction prefers `pdftotext -layout` when Poppler is on `PATH`, otherwise `pypdf`. If the visible text is shorter than 200 non-space characters and OCR is allowed, the script runs `ocrmypdf --skip-text --deskew` into a temporary directory and reads that file. `--no-ocr` skips that step and fails if the PDF has almost no extractable text.

`cleanup_outputs.py` lists ordinary files in one directory (no recursion, no directory deletion) and deletes them only with `--yes`. It keeps `.py`, `.pyw`, `.md`, common dependency manifests, and Git metadata files.

`提示词.txt` is a prompt note with embedded source. It is not an entry point. Do not treat it as the supported interface.

### Repository layout

- `ab_bestellunterlagen_checker_v4.py` — per-code checks; requires V3 in the same directory.
- `ab_bestellunterlagen_checker_standalone.py` — self-contained V4-style checker.
- `ab_bestellunterlagen_checker_v3.py` — extractor, comparison, and bilingual reports.
- `ab_bestellunterlagen_checker_v2.py`, `ab_bestellunterlagen_checker.py` — earlier checkers.
- `cleanup_outputs.py` — preview or delete generated files in one folder.
- `提示词.txt` — prompt note, not executed by the checkers.

### Requirements

- Python 3.10 or newer is a reasonable baseline; the scripts use `pathlib`, type hints, and `list[str]`.
- Required package for the checkers: `pypdf`.
- Optional: Poppler `pdftotext` (preferred extractor), and `ocrmypdf` plus Tesseract when the PDF is a scan.
- No pinned `requirements.txt` is in the repository.

### Quick start

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install pypdf
python ab_bestellunterlagen_checker_v4.py private_input/BESTELLUNG.pdf private_input/AB.pdf -o AB_Check_Report
```

On Windows PowerShell, activate with `.\.venv\Scripts\Activate.ps1`. If V3 is not beside V4, run the standalone file instead:

```bash
python ab_bestellunterlagen_checker_standalone.py private_input/BESTELLUNG.pdf private_input/AB.pdf -o AB_Check_Report --no-ocr
```

Arguments: positional Bestellunterlagen PDF, positional AB PDF, `-o` / `--output` (default `AB_Check_Report`), `--ignore-version`, `--no-ocr`, `-h`.

Preview cleanup, then delete only after checking the list:

```bash
python cleanup_outputs.py
python cleanup_outputs.py --yes
```

### Notes

- Run only on an approved company machine. Order PDFs, prices, codes, addresses, and the JSON, CSV, and HTML reports are confidential. Do not commit them or upload them to public storage, online OCR, or unapproved services.
- The script does not read SAP. Net price, payment terms, delivery address, delivery meaning, `Ohne` context, extra AB codes, and OCR output still need a person to check them.
- Multiple vehicles, versions, or prices in one PDF can leave only the first regex match. Load tables may contain national approval, technical load, and “Technical Load Plus”; the numeric comparison uses the first extracted value.
- OCR can confuse characters. `cleanup_outputs.py` without `--yes` does not delete. With `--yes` it deletes every non-kept file in the top level of the target directory, including PDFs and reports.
- This repository has no `LICENSE` file.

<a id="readme-de"></a>

## Deutsch

### Überblick

Dieses Repository enthält interne Python-Skripte zum Vergleich von MAN-Bestellunterlagen mit einer Auftragsbestätigung (AB). Die Skripte lesen Text lokal und wenden feste Regeln an. Sie verbinden sich nicht mit SAP. Ein positives Ergebnis ist keine kaufmännische oder technische Freigabe.

Eine `requirements.txt` und eine `LICENSE`-Datei sind nicht vorhanden.

### Funktionsumfang

Die aktuelle Vergleichslogik steht in `ab_bestellunterlagen_checker_v3.py`. `ab_bestellunterlagen_checker_v4.py` importiert dieses Modul und ergänzt je technischem Code eine Prüfzeile. `ab_bestellunterlagen_checker_standalone.py` enthält dasselbe V4-Verhalten ohne separaten Import. `ab_bestellunterlagen_checker.py` und `ab_bestellunterlagen_checker_v2.py` bleiben im Baum; maßgeblich ist `--help` der tatsächlich gestarteten Datei.

Geprüft wird in V3/V4:

- `Angebotsnummer` der Bestellunterlagen gegen `Kundenbestellung` der AB. Standard ist der strenge Vergleich. `--ignore-version` entfernt ein abschließendes `_V` plus Ziffern.
- Nettopreis (`Preis pro Fahrzeug` oder `Summe Preis gesamt` gegen `Nettobetrag`).
- Modell (`Variantenbeschreibung`), Radstand, Leistung in kW, Gesamtgewicht, Vorder- und Hinterachslast, Anhängelast und Gesamtzuggewicht. Bei Zahlen werden deutsche Tausenderpunkte ignoriert. Bei mehreren Werten einer Lastzeile wird der erste Wert verglichen.
- Liefertext, grob normalisiert. Status `WARNING`, außer beide Seiten werden gelesen und stimmen überein. Der Hinweis verlangt weiterhin eine fachliche Prüfung der Formulierung.
- Konfigurationscodes über `CODE_RE`: `0P…`, `DE…`, `ZLS` plus zwei Ziffern, `ZS…`, `ZF…`. Ein in der AB fehlender Pflichtcode ist ein Fehler. Fehlt ein Code, dessen nahe Beschreibung `Ohne` enthält, wird er ignoriert. Zusätzliche AB-Codes werden gemeldet und nicht automatisch als Fehler gewertet. V4 schreibt je Code eine Zeile mit `OK`, `ERROR`, `IGNORED` oder `INFO`.
- Zahlungsbedingungen und Lieferadresse sind immer `REVIEW`.

Ausgaben zum Basisnamen `AB_Check_Report` (Schreiber von V3, auch von V4 und vom Standalone-Skript genutzt):

- `AB_Check_Report.json`
- `AB_Check_Report.csv` (UTF-8 mit BOM)
- `AB_Check_Report_ZH.html`
- `AB_Check_Report_DE.html`

Gesamttext: `不正确/需供应商澄清` bei mindestens einem `ERROR`, sonst `需人工复核` bei `WARNING` oder `REVIEW`, sonst `正确`. Weil Zahlung und Adresse `REVIEW` sind, lautet ein normaler Lauf mindestens „manuelle Prüfung“. Exit-Code `0` bedeutet kein `ERROR`. Exit-Code `2` bedeutet mindestens ein `ERROR` (argparse nutzt 2 auch bei ungültigen Argumenten). Andere Fehler, etwa ein fehlendes PDF-Werkzeug, werfen eine Exception.

Die Textextraktion bevorzugt `pdftotext -layout`, wenn Poppler im `PATH` liegt, sonst `pypdf`. Sind weniger als 200 sichtbare Nicht-Leerzeichen vorhanden und OCR erlaubt, startet das Skript `ocrmypdf --skip-text --deskew` in ein temporäres Verzeichnis. `--no-ocr` überspringt das und bricht ab, wenn fast kein Text extrahierbar ist.

`cleanup_outputs.py` listet gewöhnliche Dateien eines Verzeichnisses (keine Rekursion, keine Verzeichnisse) und löscht sie nur mit `--yes`. Behalten werden `.py`, `.pyw`, `.md`, übliche Abhängigkeitsdateien und Git-Metadaten.

`提示词.txt` ist eine Prompt-Notiz mit eingebettetem Quelltext, kein Startpunkt und keine unterstützte Schnittstelle.

### Verzeichnisstruktur

- `ab_bestellunterlagen_checker_v4.py` — Prüfung je Code; V3 muss im selben Verzeichnis liegen.
- `ab_bestellunterlagen_checker_standalone.py` — eigenständiger Checker im V4-Verhalten.
- `ab_bestellunterlagen_checker_v3.py` — Extraktion, Vergleich und zweisprachige Berichte.
- `ab_bestellunterlagen_checker_v2.py`, `ab_bestellunterlagen_checker.py` — frühere Checker.
- `cleanup_outputs.py` — Vorschau oder Löschen erzeugter Dateien in einem Ordner.
- `提示词.txt` — Prompt-Notiz, wird von den Checkern nicht ausgeführt.

### Voraussetzungen

- Python 3.10 oder neuer ist eine sinnvolle Untergrenze; die Skripte nutzen `pathlib`, Typhinweise und `list[str]`.
- Erforderliches Paket: `pypdf`.
- Optional: Poppler `pdftotext` (bevorzugte Extraktion) sowie `ocrmypdf` und Tesseract bei Scans.
- Eine festgeschriebene `requirements.txt` liegt nicht im Repository.

### Schnellstart

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install pypdf
python ab_bestellunterlagen_checker_v4.py private_input/BESTELLUNG.pdf private_input/AB.pdf -o AB_Check_Report
```

Unter Windows PowerShell aktivieren mit `.\.venv\Scripts\Activate.ps1`. Liegt V3 nicht neben V4, das Standalone-Skript verwenden:

```bash
python ab_bestellunterlagen_checker_standalone.py private_input/BESTELLUNG.pdf private_input/AB.pdf -o AB_Check_Report --no-ocr
```

Argumente: Bestellunterlagen-PDF, AB-PDF, `-o` / `--output` (Standard `AB_Check_Report`), `--ignore-version`, `--no-ocr`, `-h`.

Bereinigung zuerst anzeigen, danach nur nach Prüfung der Liste löschen:

```bash
python cleanup_outputs.py
python cleanup_outputs.py --yes
```

### Hinweise

- Nur auf einem freigegebenen Firmenrechner ausführen. Bestell-PDFs, Preise, Codes, Adressen sowie JSON-, CSV- und HTML-Berichte sind vertraulich. Nicht committen und nicht in öffentliche Speicher, Online-OCR oder nicht freigegebene Dienste hochladen.
- SAP wird nicht gelesen. Nettopreis, Zahlungsbedingungen, Lieferadresse, Bedeutung des Liefertermins, `Ohne`-Kontext, zusätzliche AB-Codes und OCR-Ergebnisse müssen fachlich geprüft werden.
- Mehrere Fahrzeuge, Versionen oder Preise in einer PDF können nur den ersten Regex-Treffer liefern. Lasttabellen können nationale Zulassung, technische Last und „Technical Load Plus“ enthalten; verglichen wird der erste extrahierte Zahlenwert.
- OCR kann Zeichen verwechseln. `cleanup_outputs.py` ohne `--yes` löscht nichts. Mit `--yes` löscht es jede nicht behaltene Datei in der obersten Ebene des Zielordners, einschließlich PDFs und Berichten.
- Eine `LICENSE`-Datei ist nicht vorhanden.

<a id="readme-zh"></a>

## 中文

### 概述

本仓库是内部 Python 脚本，用于比较 MAN 订购资料（Bestellunterlagen）与供应商订单确认书（Auftragsbestätigung，AB）。脚本在本地提取文本并套用固定规则。不连接 SAP。自动通过不等于商务或技术批准。

仓库没有 `requirements.txt`，也没有 `LICENSE` 文件。

### 功能

当前比较逻辑在 `ab_bestellunterlagen_checker_v3.py`。`ab_bestellunterlagen_checker_v4.py` 导入该模块，并为每个技术码增加一行检查。`ab_bestellunterlagen_checker_standalone.py` 自带同样的 V4 行为，无需再导入。`ab_bestellunterlagen_checker.py` 与 `ab_bestellunterlagen_checker_v2.py` 仍在目录中；以实际运行文件的 `--help` 为准。

V3/V4 检查：

- 订购资料中的 `Angebotsnummer` 与 AB 中的 `Kundenbestellung`。默认严格比较。`--ignore-version` 去掉末尾 `_V` 加数字。
- 净价（`Preis pro Fahrzeug` 或 `Summe Preis gesamt` 对 `Nettobetrag`）。
- 车型（`Variantenbeschreibung`）、轴距、功率 kW、总重、前轴与后轴载荷、挂车重量（`Anhängelast`）和列车总重。数值比较忽略德文千位点。载荷行抽出多个值时，使用第一个值。
- 交期文本做宽松规范化。除非两侧都抽到且一致，否则状态为 `WARNING`；提示仍要求人工确认措辞。
- 配置码由 `CODE_RE` 匹配：`0P…`、`DE…`、`ZLS` 加两位数字、`ZS…`、`ZF…`。订购资料中的必需码在 AB 中缺失为错误。描述附近含 `Ohne` 的缺失码按规则忽略。AB 多出的码只报告，不自动判错。V4 为每个码写一行，状态为 `OK`、`ERROR`、`IGNORED` 或 `INFO`。
- 付款条件与送货地址始终为 `REVIEW`。

基础名 `AB_Check_Report` 的输出（V3 的写出函数，V4 与独立脚本共用）：

- `AB_Check_Report.json`
- `AB_Check_Report.csv`（UTF-8 带 BOM）
- `AB_Check_Report_ZH.html`
- `AB_Check_Report_DE.html`

任一项为 `ERROR` 时总体结论为 `不正确/需供应商澄清`；否则若有 `WARNING` 或 `REVIEW` 则为 `需人工复核`；否则为 `正确`。由于付款与地址固定为 `REVIEW`，正常运行至少是“需人工复核”。退出码 `0` 表示没有 `ERROR`。退出码 `2` 表示至少有一个 `ERROR`（参数错误时 argparse 也使用 2）。缺少 PDF 工具等其他失败会抛出异常。

若 `PATH` 中有 Poppler，优先用 `pdftotext -layout`，否则用 `pypdf`。可见非空白字符少于 200 且允许 OCR 时，脚本在临时目录运行 `ocrmypdf --skip-text --deskew` 再读取。`--no-ocr` 跳过该步骤；几乎抽不出文本时会失败。

`cleanup_outputs.py` 只列出一个目录的顶层普通文件（不递归、不删目录），仅在加上 `--yes` 时删除。保留 `.py`、`.pyw`、`.md`、常见依赖清单和 Git 元数据文件。

`提示词.txt` 是内嵌源码的提示词笔记，不是程序入口，也不构成受支持的接口。

### 目录结构

- `ab_bestellunterlagen_checker_v4.py` — 逐码检查；须与 V3 放在同一目录。
- `ab_bestellunterlagen_checker_standalone.py` — 自包含的 V4 行为检查器。
- `ab_bestellunterlagen_checker_v3.py` — 提取、比较与中德文报告。
- `ab_bestellunterlagen_checker_v2.py`、`ab_bestellunterlagen_checker.py` — 较早版本。
- `cleanup_outputs.py` — 预览或删除一个文件夹中的生成文件。
- `提示词.txt` — 提示词笔记，检查器不会执行它。

### 运行环境

- 建议 Python 3.10 或更高；脚本使用 `pathlib`、类型注解和 `list[str]`。
- 检查器必需包：`pypdf`。
- 可选：Poppler 的 `pdftotext`（优先提取），扫描件需要 `ocrmypdf` 与 Tesseract。
- 仓库中没有锁定版本的 `requirements.txt`。

### 快速开始

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install pypdf
python ab_bestellunterlagen_checker_v4.py private_input/BESTELLUNG.pdf private_input/AB.pdf -o AB_Check_Report
```

Windows PowerShell 用 `.\.venv\Scripts\Activate.ps1` 激活。若 V4 旁边没有 V3，改用独立脚本：

```bash
python ab_bestellunterlagen_checker_standalone.py private_input/BESTELLUNG.pdf private_input/AB.pdf -o AB_Check_Report --no-ocr
```

参数：订购资料 PDF、AB PDF、`-o` / `--output`（默认 `AB_Check_Report`）、`--ignore-version`、`--no-ocr`、`-h`。

清理先预览，确认列表后再删除：

```bash
python cleanup_outputs.py
python cleanup_outputs.py --yes
```

### 说明

- 只在公司批准的电脑上运行。订单 PDF、价格、配置码、地址，以及 JSON、CSV、HTML 报告均属机密。不要提交到仓库，也不要上传到公共存储、在线 OCR 或未批准的服务。
- 脚本不读取 SAP。净价、付款条件、送货地址、交期含义、`Ohne` 上下文、AB 额外码和 OCR 结果仍须人工确认。
- 同一 PDF 含多辆车、多个版本或多个价格时，可能只保留第一个正则匹配。载荷表可能包含国家许可值、技术值和 “Technical Load Plus”；数值比较使用抽出的第一个值。
- OCR 可能认错字符。`cleanup_outputs.py` 不加 `--yes` 不会删除。加上 `--yes` 会删除目标目录顶层所有未保留文件，包括 PDF 和报告。
- 本仓库没有 `LICENSE` 文件。
