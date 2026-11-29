# Profile filamentów QIDI Q2

[English](README.md)

Profile startowe dla **QIDI Q2 i Q2 Combo, dysza 0,4 mm, filament 1,75 mm**. Opracowane na podstawie fabrycznych presetów QIDI Studio V02.07.02.73, z naciskiem na jakość i powtarzalność. Q2 Combo to Q2 z QIDI Box. Q2C ma osobny preset i inną konfigurację grzania komory.

## Import

1. Pobierz plik `.qdsflmt` z katalogu producenta. Na GitHub kliknij **Download raw file**.
2. W QIDI Studio aktywuj drukarkę **Q2 0.4 nozzle**. Wybierz **File → Import → Import Configs** i wskaż plik.
3. Wybierz zaimportowany filament i fabryczną płytę teksturowaną PEI. Jeśli używasz QIDI Box, sprawdź przypisanie fizycznego slotu przed wysłaniem wydruku.

## Ustawienia startowe

Temperatury w °C. Pierwsza wartość oznacza pierwszą warstwę. Limit to ustawienie początkowe w mm³/s.

| Profil | Dysza | Teksturowane PEI | Limit | Źródło i uwagi |
| --- | --- | --- | ---: | --- |
| [Fiberlogy Easy PETG](Fiberlogy/) | 240 / 235 | 90 / 90 | 9 | [Producent](https://fiberlogy.com/filamenty/petg/easy-petg/) · [TDS](https://fiberlogy.com/wp-content/uploads/2019/04/TDS-EASY-PET-G-PL.pdf). Suszenie 60°C przez 4 h. Główny nawiew do 25%, także na nawisach. |
| [Fiberlogy Easy PLA](Fiberlogy/) | 215 / 215 | 60 / 60 | 10 | [Producent](https://fiberlogy.com/en/filaments/pla-en/easy-pla-en/) · [TDS](https://fiberlogy.com/wp-content/uploads/2018/05/TDS-EASY-PLA_EN-1.pdf). Suszenie 50°C przez 4 h. Easy PLA Aurora wymaga według producenta dyszy min. 0,5 mm. |
| [Fiberlogy Easy PLA White](Fiberlogy/) | 230 / 230 | 60 / 60 | 10 | [Producent](https://fiberlogy.com/en/filaments/pla-en/easy-pla-en/) wskazuje minimum 230°C ze względu na pigment. |
| [SUNLU PETG](SUNLU/) | 245 / 245 | 70 / 70 | 12 | [SUNLU PETG](https://www.sunlu.com/products/331). Profil dotyczy zwykłego PETG. PETG 2.0 ma własną specyfikację. |
| [SUNLU PLA+ 2.0](SUNLU/) | 215 / 215 | 60 / 55 | 9 | [SUNLU PLA+ 2.0](https://www.sunlu.com/products/223). Limit przepływu odpowiada w przybliżeniu 100 mm/s przy linii 0,45 mm i warstwie 0,20 mm. |
| [Prof. LAB TPU 95A Gray](Prof-LAB/) | 225 / 225 | 55 / 55 | 4 | [Dane produktu](https://professionallab.cz/pl/products/prof-lab-tpu-gray-seda-1-kg). Podawanie bezpośrednie z zewnętrznej szpuli. [QIDI Box nie obsługuje TPU 95A](https://qidi3d.com/products/qidi-box). |
| [Spectrum PETG Premium](Spectrum/) | 245 / 240 | 75 / 75 | 10 | [TDS](https://spectrumfilaments.com/wp-content/uploads/2022/06/pl_tds_spectrum_petg_premium.pdf). Limit odpowiada w przybliżeniu 111 mm/s przy linii 0,45 mm i warstwie 0,20 mm. |
| [ROSA3D PETG Standard](ROSA3D/) | 240 / 235 | 75 / 70 | 9 | [TDS](https://rosa3d.pl/wp-content/uploads/2019/11/TDS-PET-G-Standard-EN.pdf). Suszenie 60°C przez 4 h. Profil dotyczy Standard. Producent publikuje osobne [profile Bambu dla Standard HS](https://www.rosa3d.pl/en/filament-profiles). |
| [Devil Design PETG](Devil-Design/) | 240 / 235 | 80 / 75 | 9 | [Karta producenta](https://devildesign.pl/download/PET-G_-_karta_produktu.pdf). Umiarkowany nawiew modelu, wyższy na nawisach. |
| [SUNLU ABS](SUNLU/) | 260 / 260 | 100 / 100 | 9 | [SUNLU ABS, w tym Sunny Orange](https://www.sunlu.com/products/abs-3d-printing-filament). Komora 55°C, nawiew modelu wyłączony. |
| [Prof. LAB PETG Black](Prof-LAB/) | 240 / 235 | 80 / 75 | 6 | [Dane dla czarnego PETG](https://professionallab.cz/en/products/prof-lab-petg-black-cerna-1-kg) · [TDS](https://filamentor.pl/cdn/shop/files/PETG_ProfLab.pdf?v=12181548981137746923). Zwykłe czarne PETG. 80°C na pierwszej warstwie pokrywa się z zaleceniami obu źródeł. |
| [Devil Design PA12 Natural](Devil-Design/) | 260 / 260 | 105 / 105 | 4 | [Karta PA12, obejmuje SOLO 0,33 kg](https://devildesign.com/download/PA12_-_product_card.pdf). Komora startowo 45°C. Podawanie z suchego zewnętrznego zasobnika. |
| [Fiberlogy Nylon PA12](Fiberlogy/) | 265 / 265 | 110 / 110 | 4 | [Fiberlogy Nylon PA12](https://fiberlogy.com/filamenty/nylon/nylon-pa12/). Komora startowo 45°C, suszenie 70°C / 4 h. Podawanie z suchego zewnętrznego zasobnika. |
| [Fiberlogy ASA](Fiberlogy/) | 265 / 260 | 110 / 110 | 9 | [Fiberlogy ASA](https://fiberlogy.com/filamenty/asa/asa-asa/). Komora 55°C, nawiew do 25%, suszenie 80°C / 4 h według producenta. |
| [SUNLU PETG 2.0](SUNLU/) | 240 / 240 | 80 / 75 | 9 | [SUNLU PETG 2.0](https://www.sunlu.com/products/petg-2.0). Ustawienia dla odmiany 2.0. |

Dla PA12 użyj na teksturowanej PEI warstwy kleju do poliamidu. 45°C w komorze oraz 4 mm³/s to ustawienia startowe dla Q2. Profile PA12 dziedziczą ustawienia ekstrudowania z QIDI UltraPA, zmieniają typ na `PA` i wyłączają grzanie QIDI Box. Devil Design zaleca suszenie PA12 bez podania temperatury i czasu na karcie produktu. Dla Prof. LAB PETG Black pozostawiono retrakcję QIDI, ponieważ karta rodziny PETG podaje 7 mm bez wskazania konstrukcji ekstrudera.

## Weryfikacja i kalibracja

Sprawdzono strukturę archiwów, ścieżki w manifestach, unikalność nazw i identyfikatorów oraz dziedziczenie ustawień z fabrycznych profili Q2. Porównano temperatury z dokumentacją materiałów. Profile nie przeszły testu importu w aplikacji ani fizycznego wydruku. Flow Ratio, Pressure Advance i retrakcja są wartościami odziedziczonymi z baz QIDI. Limity przepływu są zachowawczymi wartościami startowymi do indywidualnej kalibracji.

Grzanie komory jest aktywne w profilach ABS, ASA i PA12. Dla tych materiałów użyj zamkniętej komory, zapewnij wentylację pomieszczenia i pozostaw Polar Cooler wyłączony podczas rozgrzewania komory. Polar Cooler ustawiasz z poziomu drukarki lub opcji wysyłania w QIDI Studio. Temperatury innych powierzchni niż fabryczne teksturowane PEI pochodzą z profili bazowych. Zgodność z QIDI Box zależy także od szpuli i toru podawania. Sprawdź [specyfikację QIDI Box](https://qidi3d.com/products/qidi-box) przed użyciem.

Własne profile i dokumentacja są dostępne na licencji [MIT](LICENSE). Archiwa zawierają jedynie własne presety i ich nadpisania. Fabryczne presety QIDI są ładowane z instalacji użytkownika.
