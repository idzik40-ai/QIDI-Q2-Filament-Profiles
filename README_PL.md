# Profile filamentów QIDI Q2

[English](README.md#english) · **Polski**

Profile startowe dla **QIDI Q2 i Q2 Combo, dysza 0,4 mm, filament 1,75 mm**. Opracowane na podstawie fabrycznych presetów QIDI Studio V02.07.02.73, z naciskiem na jakość i powtarzalność. Q2 Combo to Q2 z QIDI Box. Q2C ma osobny preset i inną konfigurację grzania komory.

> [!IMPORTANT]
> Profile zostały wygenerowane przez AI i są udostępniane w dobrej wierze jako ustawienia startowe. Korzystasz z nich na własne ryzyko. W zakresie dopuszczalnym przez obowiązujące prawo właściciel konta GitHub `idzik40-ai` nie ponosi odpowiedzialności za szkody powstałe w wyniku korzystania z tych profili.

Biblioteka obejmuje **161 profili sześciu producentów**.

## Import

1. Pobierz plik `.qdsflmt` z katalogu producenta. Na GitHub kliknij **Download raw file**.
2. W QIDI Studio aktywuj drukarkę **Q2 0.4 nozzle**. Wybierz **File → Import → Import Configs** i wskaż plik.
3. Wybierz zaimportowany filament i fabryczną płytę teksturowaną PEI. Jeśli używasz QIDI Box, sprawdź przypisanie fizycznego slotu przed wysłaniem wydruku.

## Producenci

| Producent | Profile | Dokumentacja materiałów |
| --- | --- | --- |
| [Fiberlogy](Fiberlogy/) | 29 profili dla PLA, PETG, PCTG, ABS, ASA, PA oraz materiałów elastycznych i rozpuszczalnych materiałów podporowych | [Ustawienia i pliki](#rozszerzenie-fiberlogy) |
| [SUNLU](SUNLU/) | 40 profili dla PLA, PETG, ABS, ASA, TPU, PP, nylonu, PC i materiałów podporowych | [Porównanie SUNLU](https://www.sunlu.com/wiki/fdm-performance-comparison) · [Ustawienia i pliki](#rozszerzenie-sunlu) |
| [Prof. LAB](Prof-LAB/) | 17 profili dla PLA, PETG, ABS+, ASA, TPU i PA12 | [Ustawienia i pliki](#rozszerzenie-prof-lab) |
| [Spectrum](Spectrum/) | 33 profile dla The Filament Lite, PLA, PETG, PCTG, ABS, ASA, HIPS, S-Flex i nylonu | [Porównanie Spectrum](https://spectrumfilaments.com/en/material-comparison/) · [Ustawienia i pliki](#rozszerzenie-spectrum) |
| [ROSA3D](ROSA3D/) | 32 profile dla PLA, PETG, PCTG, ABS, ASA oraz materiałów elastycznych i rozpuszczalnych materiałów podporowych | [Ustawienia i pliki](#rozszerzenie-rosa3d) |
| [Devil Design](Devil-Design/) | 10 profili dla PLA, PETG, SILK, ABS, ASA, TPU, HIPS i PA12 | [Ustawienia i pliki](#rozszerzenie-devil-design) |

Fiberlogy Easy PETG i ROSA3D PETG Standard suszy się w 60°C przez 4 h zgodnie z dokumentacją materiałów. Dla Fiberlogy Easy PLA producent zaleca 50°C przez 4 h. Profil Easy PLA White wykorzystuje zalecane minimum 230°C. Dla Easy PLA Aurora producent zaleca dyszę 0,5 mm lub większą. TPU 95A podawaj ze szpuli zewnętrznej. [Zgodność materiałów z QIDI Box](https://qidi3d.com/products/qidi-box)

Sprawdzono integralność archiwów, dziedziczenie ustawień i zgodność z dokumentacją materiałów. Import w QIDI Studio oraz fizyczne wydruki pozostają niezweryfikowane. Flow Ratio, Pressure Advance i retrakcja dziedziczą wartości fabryczne QIDI. Limity przepływu to wartości startowe do kalibracji.

Profile Fiberlogy PA12 z CF lub GF wymagają dyszy odpornej na ścieranie i suchego zasobnika zewnętrznego. PA12 podawaj z suchej szpuli zewnętrznej i użyj kleju do nylonu na teksturowanej płycie PEI. Polar Cooler ustawiasz z poziomu drukarki lub opcji wysyłania w QIDI Studio. Temperatury stołu sprawdzono dla fabrycznej płyty teksturowanej PEI. [Tabela ustawień startowych](#q2-starting-settings-pl)

Profile i dokumentacja są dostępne na licencji [MIT](LICENSE). Archiwa odwołują się do fabrycznych presetów z lokalnej instalacji QIDI Studio.

<a name="q2-starting-settings-pl"></a>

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

## Dodatkowe materiały

Temperatury dotyczą fabrycznej teksturowanej PEI. Komora z wartością 0 oznacza brak aktywnego grzania. Limit jest ustawieniem startowym w mm³/s.

| Profil | Dysza °C | Stół °C | Komora °C | Limit | Źródło i uwagi |
| --- | --- | --- | ---: | ---: | --- |
| [Devil Design ABS+](Devil-Design/Devil-Design-ABS%2B-Q2-0.4.qdsflmt) | 240 | 100 / 95 | 50 | 7 | Nawiew modelu wyłączony. [Dane materiału](https://devildesign.com/download/ABS%2B_-_product_card.pdf). |
| [Devil Design ASA](Devil-Design/Devil-Design-ASA-Q2-0.4.qdsflmt) | 240 / 235 | 100 / 95 | 55 | 7 | Nawiew modelu wyłączony. [Dane materiału](https://devildesign.com/download/ASA_-_product_card.pdf). |
| [Devil Design PLA](Devil-Design/Devil-Design-PLA-Q2-0.4.qdsflmt) | 215 / 210 | 60 / 55 | 0 | 10 | Nawiew modelu z bazy Q2 po pierwszych warstwach. [Dane materiału](https://devildesign.com/download/PLA_-_product_card.pdf). |
| [Devil Design TPU 55D](Devil-Design/Devil-Design-TPU-55D-Q2-0.4.qdsflmt) | 225 / 220 | 50 | 0 | 4 | Zewnętrzna szpula i spokojne tempo. [Dane materiału](https://devildesign.com/download/TPU_-_product_card.pdf). |
| [Fiberlogy Easy ABS](Fiberlogy/Fiberlogy-Easy-ABS-Q2-0.4.qdsflmt) | 250 / 245 | 100 | 45 | 9 | Suszenie 60°C / 4 h. [Dane materiału](https://fiberlogy.com/filamenty/abs/easy-abs/). |
| [Fiberlogy FiberFlex 40D](Fiberlogy/Fiberlogy-FiberFlex-40D-Q2-0.4.qdsflmt) | 215 | 70 | 0 | 3.5 | Suszenie 60°C / 4 h. Zewnętrzna szpula, klej na PEI. Jeżeli linie są węższe, w procesie ogranicz prędkość do poniżej 45 mm/s. [Dane materiału](https://fiberlogy.com/filamenty/flex/fiberflex-40d/). |
| [Fiberlogy Nylon PA12+CF15](Fiberlogy/Fiberlogy-Nylon-PA12%2BCF15-Q2-0.4.qdsflmt) | 265 | 100 | 45 | 5 | 100°C według zakresu TDS dla CF15, aktualna karta produktu podaje 110°C. Suszenie 80°C / 4 h. [Dane materiału](https://fiberlogy.com/en/filaments/nylon-en/nylon-pa12cf-en/). |
| [Fiberlogy Nylon PA12+GF15](Fiberlogy/Fiberlogy-Nylon-PA12%2BGF15-Q2-0.4.qdsflmt) | 265 | 110 | 45 | 4.5 | 110°C według karty produktu. Suszenie 80°C / 4 h. [Dane materiału](https://fiberlogy.com/product/filament-nylon-pa12gf/). |
| [Fiberlogy PCTG](Fiberlogy/Fiberlogy-PCTG-Q2-0.4.qdsflmt) | 260 / 255 | 90 | 0 | 8 | Suszenie 60°C / 4 h. [Dane materiału](https://fiberlogy.com/product/filament-pctg/). |
| [Prof. LAB ABS+ Black](Prof-LAB/Prof.-LAB-ABS%2B-Black-Q2-0.4.qdsflmt) | 250 / 245 | 100 / 95 | 50 | 8 | Wariant czarny ABS+. [Dane materiału](https://professionallab.cz/en/products/prof-lab-abs-black-1-kg). |
| [Prof. LAB PETG Matte Black](Prof-LAB/Prof.-LAB-PETG-Matte-Black-Q2-0.4.qdsflmt) | 240 / 235 | 95 | 0 | 7 | Wariant Matte Black, EAN 5903707923977. 95°C to dolna granica zalecenia dla tego produktu. [Dane materiału](https://www.professionallab.cz/en/products/professional-lab-petg-matte-black-1kg). |
| [Prof. LAB PLA Matte](Prof-LAB/Prof.-LAB-PLA-Matte-Q2-0.4.qdsflmt) | 215 / 210 | 55 | 0 | 8 | Wariant matowy. [Dane materiału](https://www.professionallab.cz/en/products/prof-lab-pla-matte-black-1-kg). |
| [ROSA3D PCTG](ROSA3D/ROSA3D-PCTG-Q2-0.4.qdsflmt) | 255 / 250 | 80 / 75 | 0 | 9 | Suszenie 60°C / 4 h. [Dane materiału](https://rosa3d.pl/wp-content/uploads/2023/09/TDS-PCTG-EN-1.pdf). |
| [ROSA3D PETG Standard HS](ROSA3D/ROSA3D-PETG-Standard-HS-Q2-0.4.qdsflmt) | 245 / 240 | 75 | 0 | 12 | 12 mm³/s jako punkt wyjścia dla jakości. Osobna odmiana HS. [Dane materiału](https://www.rosa3d.pl/filament/pet-g/pet-g-standard-hs). |
| [ROSA3D PLA Starter](ROSA3D/ROSA3D-PLA-Starter-Q2-0.4.qdsflmt) | 215 / 210 | 60 / 55 | 0 | 10 | Nawiew 70–100% po pierwszych warstwach. [Dane materiału](https://rosa3d.pl/wp-content/uploads/2023/11/TDS-ROSA3D-PLA-Starter-EN_v11.2023.pdf). |
| [SUNLU ASA](SUNLU/SUNLU-ASA-Q2-0.4.qdsflmt) | 260 / 255 | 100 / 95 | 55 | 9 | Temperatury dyszy w przedziale producenta dla niższych prędkości. [Dane materiału](https://www.sunlu.com/products/asa-uv-resistant-filament). |
| [SUNLU PLA Meta](SUNLU/SUNLU-PLA-Meta-Q2-0.4.qdsflmt) | 200 / 195 | 55 | 0 | 9 | TDS podaje suszenie przy 50°C. [Dane materiału](https://media.sunlu.com/prod/20260330/2bb3a5ff-6427-4a96-9bad-636abcd2c883.pdf). |
| [SUNLU TPU 95A](SUNLU/SUNLU-TPU-95A-Q2-0.4.qdsflmt) | 210 | 55 | 0 | 4 | Zewnętrzna szpula. TDS podaje suszenie przy 50–60°C. [Dane materiału](https://www.sunlu.com/products/267). |
| [Spectrum ABS GP450](Spectrum/Spectrum-ABS-GP450-Q2-0.4.qdsflmt) | 250 / 245 | 100 | 50 | 10 | Nawiew modelu do 20%, nawisy do 25%. [Dane materiału](https://spectrumfilaments.com/wp-content/uploads/2021/09/en_tds_spectrum_abs_gp450.pdf). |
| [Spectrum ASA 275](Spectrum/Spectrum-ASA-275-Q2-0.4.qdsflmt) | 235 / 230 | 60 | 0 | 9 | 60°C to wspólna wartość tabeli online i katalogu producenta. Zamknięta komora dla większych wydruków, bez aktywnego grzania. [Dane materiału](https://spectrumfilaments.com/porownanie-materialow/). |
| [Spectrum PLA Premium](Spectrum/Spectrum-PLA-Premium-Q2-0.4.qdsflmt) | 210 / 205 | 45 | 0 | 9 | 45°C na PEI, górna granica z tabeli producenta. [Dane materiału](https://spectrumfilaments.com/wp-content/uploads/2024/11/spectrum-portfolio-2025-en.pdf). |
| [Spectrum PLA Tough](Spectrum/Spectrum-PLA-Tough-Q2-0.4.qdsflmt) | 220 / 215 | 45 | 0 | 9 | 45°C na PEI, górna granica TDS. [Dane materiału](https://www.spectrumfilaments.com/wp-content/uploads/2022/05/en_tds_spectrum_pla_tough.pdf). |

Fiberlogy PA12+CF15 i PA12+GF15 wymagają dyszy odpornej na ścieranie. Profile są przypisane do Q2 z dyszą 0,4 mm i zakładają dyszę z hartowanej stali lub wkładkę odporną na ścieranie. Użyj kleju do poliamidu na PEI i podawaj filament z suchego zewnętrznego zasobnika. Osobną wartość dla CF15 podaje [TDS producenta](https://fiberlogy.com/wp-content/uploads/2021/12/FIBERLOGY_NYLON_PA12CF15_TDS.pdf). Zalecany przez Fiberlogy cykl 80°C przez 4 h wykracza poza zakres suszarki do 75°C. [Wymagania dotyczące dyszy](https://fiberlogy.com/faq/jakiej-dyszy-uzywac-do-filamentow-wzmacnianych-wloknem/).

## Rozszerzenie SUNLU

SUNLU ma 40 profili w bibliotece. Poniższa tabela obejmuje 33 dodane pozycje. Temperatury stołu dotyczą wybranej w QIDI Studio płyty teksturowanej PEI. Przy materiałach wymagających warstwy adhezyjnej należy użyć odpowiedniego środka na płycie. Pierwsza wartość w parze dotyczy pierwszej warstwy. Limit przepływu to wartość początkowa, nie limit prędkości ścieżki. [Dane producenta](https://www.sunlu.com/wiki/fdm-performance-comparison).

| Profil SUNLU | Dysza °C | Stół °C | Komora °C | Limit mm³/s | Suszenie według SUNLU |
| --- | --- | --- | ---: | ---: | --- |
| [ABS-FR](SUNLU/SUNLU-ABS-FR-Q2-0.4.qdsflmt) | 250 / 247 | 90 / 90 | 50 | 8 | 80°C / 2–4 h |
| [ABS-GF](SUNLU/SUNLU-ABS-GF-Q2-0.4.qdsflmt) | 270 / 265 | 100 / 95 | 55 | 8 | 80°C / 2–4 h |
| [Easy PA](SUNLU/SUNLU-Easy-PA-Q2-0.4.qdsflmt) | 265 / 260 | 50 / 50 | 40 | 4 | 80-110°C / 4–12 h |
| [High Speed ABS](SUNLU/SUNLU-High-Speed-ABS-Q2-0.4.qdsflmt) | 270 / 265 | 100 / 100 | 55 | 13 | 75–85°C / 6–8 h |
| [High Speed Marble PLA](SUNLU/SUNLU-High-Speed-Marble-PLA-Q2-0.4.qdsflmt) | 220 / 215 | 60 / 55 | 0 | 10 | 50–55°C / 6–8 h |
| [High Speed Matte PETG](SUNLU/SUNLU-High-Speed-Matte-PETG-Q2-0.4.qdsflmt) | 250 / 245 | 80 / 75 | 0 | 11 | 60-65°C / 6–8 h |
| [High Speed Matte PLA](SUNLU/SUNLU-High-Speed-Matte-PLA-Q2-0.4.qdsflmt) | 220 / 215 | 60 / 55 | 0 | 10 | 50–55°C / 6–8 h |
| [High Speed PLA+ 2.0](SUNLU/SUNLU-High-Speed-PLA%2B-2.0-Q2-0.4.qdsflmt) | 215 / 215 | 60 / 55 | 0 | 13 | 50–55°C / 6–8 h |
| [High Speed PLA+](SUNLU/SUNLU-High-Speed-PLA%2B-Q2-0.4.qdsflmt) | 225 / 220 | 60 / 55 | 0 | 12 | 50–55°C / 6–8 h |
| [High Speed PLA](SUNLU/SUNLU-High-Speed-PLA-Q2-0.4.qdsflmt) | 220 / 215 | 60 / 55 | 0 | 12 | 50–55°C / 6–8 h |
| [LW-PLA](SUNLU/SUNLU-LW-PLA-Q2-0.4.qdsflmt) | 200 / 195 | 60 / 55 | 0 | 6 | 50–55°C / 6–8 h |
| [PA12-CF](SUNLU/SUNLU-PA12-CF-Q2-0.4.qdsflmt) | 275 / 270 | 70 / 65 | 45 | 5 | 80-110°C / 8–12 h |
| [PA6-CF](SUNLU/SUNLU-PA6-CF-Q2-0.4.qdsflmt) | 285 / 280 | 70 / 65 | 50 | 5 | 80-110°C / 6–12 h |
| [PA6-GF](SUNLU/SUNLU-PA6-GF-Q2-0.4.qdsflmt) | 280 / 275 | 70 / 65 | 50 | 5 | 80-110°C / 8–12 h |
| [PC-ABS](SUNLU/SUNLU-PC-ABS-Q2-0.4.qdsflmt) | 275 / 270 | 105 / 100 | 55 | 8 | 70-80°C / 6–8 h |
| [PC](SUNLU/SUNLU-PC-Q2-0.4.qdsflmt) | 275 / 270 | 110 / 105 | 60 | 7 | 70-80°C / 6–8 h |
| [PETG-CF](SUNLU/SUNLU-PETG-CF-Q2-0.4.qdsflmt) | 250 / 245 | 70 / 65 | 0 | 7 | 60–70°C / 6–8 h |
| [PLA+](SUNLU/SUNLU-PLA%2B-Q2-0.4.qdsflmt) | 215 / 215 | 60 / 55 | 0 | 9 | 50–55°C / 6–8 h |
| [PLA-CF](SUNLU/SUNLU-PLA-CF-Q2-0.4.qdsflmt) | 225 / 222 | 60 / 55 | 0 | 8 | 50°C / 6–8 h |
| [PLA Classic](SUNLU/SUNLU-PLA-Classic-Q2-0.4.qdsflmt) | 215 / 210 | 60 / 55 | 0 | 10 | 50–55°C / 6–8 h |
| [PLA Glow in the Dark](SUNLU/SUNLU-PLA-Glow-in-the-Dark-Q2-0.4.qdsflmt) | 215 / 210 | 60 / 55 | 0 | 8 | 50–55°C / 6–8 h |
| [PLA Lite](SUNLU/SUNLU-PLA-Lite-Q2-0.4.qdsflmt) | 210 / 205 | 55 / 55 | 0 | 9 | 50–55°C / 6–8 h |
| [PLA Matte](SUNLU/SUNLU-PLA-Matte-Q2-0.4.qdsflmt) | 215 / 212 | 60 / 55 | 0 | 9 | 50–55°C / 6–8 h |
| [PLA](SUNLU/SUNLU-PLA-Q2-0.4.qdsflmt) | 210 / 208 | 60 / 55 | 0 | 9 | 50–55°C / 6–8 h |
| [PLA Wood](SUNLU/SUNLU-PLA-Wood-Q2-0.4.qdsflmt) | 215 / 210 | 60 / 55 | 0 | 7 | 50–55°C / 6–8 h |
| [PP Pro 2.0](SUNLU/SUNLU-PP-Pro-2.0-Q2-0.4.qdsflmt) | 250 / 245 | 40 / 40 | 0 | 5 | 50–80°C / 2–4 h |
| [PP](SUNLU/SUNLU-PP-Q2-0.4.qdsflmt) | 225 / 220 | 60 / 55 | 0 | 2.6 | 50–80°C / 2–4 h |
| [PVA](SUNLU/SUNLU-PVA-Q2-0.4.qdsflmt) | 210 / 205 | 60 / 55 | 0 | 3 | 75–85°C / 8–12 h |
| [PVB](SUNLU/SUNLU-PVB-Q2-0.4.qdsflmt) | 210 / 210 | 60 / 55 | 0 | 7 | 50°C / 1–2 h |
| [Silk PLA+ 2.0](SUNLU/SUNLU-Silk-PLA%2B-2.0-Q2-0.4.qdsflmt) | 220 / 215 | 60 / 55 | 0 | 7.5 | 55°C / 6–8 h |
| [Silk PLA+](SUNLU/SUNLU-Silk-PLA%2B-Q2-0.4.qdsflmt) | 225 / 220 | 60 / 55 | 0 | 7 | 50–55°C / 6–8 h |
| [Silk TPU](SUNLU/SUNLU-Silk-TPU-Q2-0.4.qdsflmt) | 235 / 230 | 65 / 60 | 0 | 4 | 50°C / 6–8 h |
| [TPU 90A](SUNLU/SUNLU-TPU-90A-Q2-0.4.qdsflmt) | 230 / 230 | 50 / 50 | 0 | 3 | 60-70°C / 6–8 h |

- **PP i PP Pro 2.0.** Użyj powierzchni lub warstwy adhezyjnej przeznaczonej do PP. Dla zwykłego PP ogranicz też prędkość w ustawieniach procesu do 30 mm/s.
- **TPU 90A i Silk TPU.** Podawaj z zewnętrznej szpuli. Dla TPU 90A ustaw do 40 mm/s w procesie.
- **PVA.** Profil oznaczono jako materiał rozpuszczalny i podporowy. Użyj go jako filamentu podpór lub interfejsu podpór i dopasuj materiał główny oraz temperaturę stołu. Wymaga suchego toru podawania.
- **Easy PA, PA6-CF, PA6-GF i PA12-CF.** Podawaj z suchego zewnętrznego zasobnika. Dla PA6-CF i PA6-GF przyjęto nowsze wartości stołu z tabeli SUNLU, które różnią się od 30–50°C w katalogu ze stycznia 2026. Temperatury komory są punktami startowymi dla Q2.
- **CF, GF i PLA Glow.** Użyj dyszy odpornej na ścieranie. PLA Wood ma wypełniacz i przy dyszy 0,4 mm wymaga obserwowania przepływu.
- **PLA+, PLA+ 2.0 oraz High Speed PLA+ 2.0.** Pliki są przypisane do osobnych nazw handlowych. Zwykłe PLA+ i PLA+ 2.0 mają identyczne parametry druku w tabeli SUNLU.
- **Pominięte.** PEEK wymaga 390–420°C, podczas gdy Q2 ma limit 370°C. PCL drukuje się w 75–85°C, a standardowego trybu podawania i druku Q2 w tym zakresie nie potwierdzono.

## Rozszerzenie Spectrum

Katalog Spectrum obejmuje 33 profile, w tym serię The Filament. Poniżej podano ustawienia 28 dodanych profili dla teksturowanej PEI. Pierwsza temperatura w parze dotyczy pierwszej warstwy. Limit przepływu ma jednostkę mm³/s i jest wartością startową.

| Profil Spectrum | Dysza °C | Stół °C | Komora °C | Limit | Źródło i uwagi |
| --- | --- | --- | ---: | ---: | --- |
| [GreenyPro](Spectrum/Spectrum-GreenyPro-Q2-0.4.qdsflmt) | 215 / 210 | 45 / 45 | 0 | 9 | [Dane Spectrum](https://spectrumfilaments.com/wp-content/uploads/2023/10/en_tds_spectrum_greeny_pro.pdf). |
| [HIPS-X](Spectrum/Spectrum-HIPS-X-Q2-0.4.qdsflmt) | 245 / 240 | 95 / 90 | 45 | 8 | [Dane Spectrum](https://spectrumfilaments.com/en/material-comparison/). |
| [PA12 CF15](Spectrum/Spectrum-PA12-CF15-Q2-0.4.qdsflmt) | 275 / 270 | 95 / 90 | 45 | 5 | Dysza odporna na ścieranie, suchy zasobnik zewnętrzny. Jeśli wilgotny: 80°C przez co najmniej 6 h. [Dane Spectrum](https://www.spectrumfilaments.com/wp-content/uploads/2024/11/en_tds_spectrum_pa12_cf15.pdf). |
| [PA6 Low Warp](Spectrum/Spectrum-PA6-Low-Warp-Q2-0.4.qdsflmt) | 270 / 265 | 100 / 95 | 50 | 4.5 | Suchy zasobnik zewnętrzny. Jeśli wilgotny: 60°C przez co najmniej 12 h według TDS. [Dane Spectrum](https://spectrumfilaments.com/wp-content/uploads/2021/09/en_tds_spectrum_pa6_low_warp.pdf). |
| [PCTG Premium](Spectrum/Spectrum-PCTG-Premium-Q2-0.4.qdsflmt) | 260 / 255 | 85 / 80 | 0 | 9 | [Dane Spectrum](https://www.spectrumfilaments.com/wp-content/uploads/2022/05/en_tds_spectrum_pctg.pdf). |
| [PET-G Glitter](Spectrum/Spectrum-PET-G-Glitter-Q2-0.4.qdsflmt) | 245 / 240 | 75 / 70 | 0 | 8 | [Dane Spectrum](https://spectrumfilaments.com/en/material-comparison/). |
| [PET-G Glow in the Dark](Spectrum/Spectrum-PET-G-Glow-in-the-Dark-Q2-0.4.qdsflmt) | 245 / 240 | 75 / 70 | 0 | 8.5 | Dysza odporna na ścieranie. [Dane Spectrum](https://spectrumfilaments.com/en/material-comparison/). |
| [PET-G HT100](Spectrum/Spectrum-PET-G-HT100-Q2-0.4.qdsflmt) | 265 / 260 | 100 / 100 | 40 | 8 | 100°C na stole jest wspólne dla katalogu i strony produktu. Susz materiał przed drukiem. [Dane Spectrum](https://spectrumfilaments.com/filament/pet-g-ht100/). |
| [PETG MATT](Spectrum/Spectrum-PETG-MATT-Q2-0.4.qdsflmt) | 245 / 240 | 75 / 75 | 0 | 6 | [Dane Spectrum](https://spectrumfilaments.com/en/material-comparison/). |
| [PETG Premium High Speed](Spectrum/Spectrum-PETG-Premium-High-Speed-Q2-0.4.qdsflmt) | 250 / 245 | 75 / 70 | 0 | 13 | Jeśli wilgotny: 60°C przez co najmniej 4 h. Limit startowy 13 mm³/s. [Dane Spectrum](https://spectrumfilaments.com/wp-content/uploads/2024/11/en_tds_spectrum_petg_premium_high_speed.pdf). |
| [PETG V0](Spectrum/Spectrum-PETG-V0-Q2-0.4.qdsflmt) | 245 / 240 | 75 / 70 | 0 | 6 | [Dane Spectrum](https://spectrumfilaments.com/en/material-comparison/). |
| [PLA Glitter](Spectrum/Spectrum-PLA-Glitter-Q2-0.4.qdsflmt) | 210 / 205 | 45 / 45 | 0 | 8 | Producent dopuszcza dyszę od 0,4 mm. [Dane Spectrum](https://spectrumfilaments.com/en/material-comparison/). |
| [PLA Glow in the Dark](Spectrum/Spectrum-PLA-Glow-in-the-Dark-Q2-0.4.qdsflmt) | 215 / 210 | 45 / 45 | 0 | 8 | Dysza odporna na ścieranie. [Dane Spectrum](https://spectrumfilaments.com/en/material-comparison/). |
| [PLA MATT](Spectrum/Spectrum-PLA-MATT-Q2-0.4.qdsflmt) | 215 / 210 | 45 / 45 | 0 | 9 | [Dane Spectrum](https://spectrumfilaments.com/en/material-comparison/). |
| [PLA Pro](Spectrum/Spectrum-PLA-Pro-Q2-0.4.qdsflmt) | 215 / 210 | 45 / 45 | 0 | 10 | [Dane Spectrum](https://spectrumfilaments.com/en/material-comparison/). |
| [PLA SILK](Spectrum/Spectrum-PLA-SILK-Q2-0.4.qdsflmt) | 225 / 220 | 55 / 50 | 0 | 8 | [Dane Spectrum](https://spectrumfilaments.com/en/material-comparison/). |
| [PLA Stone Age](Spectrum/Spectrum-PLA-Stone-Age-Q2-0.4.qdsflmt) | 210 / 205 | 45 / 45 | 0 | 7 | [Dane Spectrum](https://spectrumfilaments.com/en/material-comparison/). |
| [PLA Thermoactive](Spectrum/Spectrum-PLA-Thermoactive-Q2-0.4.qdsflmt) | 210 / 205 | 45 / 45 | 0 | 9 | [Dane Spectrum](https://spectrumfilaments.com/en/material-comparison/). |
| [S-Flex 85A](Spectrum/Spectrum-S-Flex-85A-Q2-0.4.qdsflmt) | 225 / 220 | 55 / 55 | 0 | 2.2 | Podawanie zewnętrzne, krótki tor filamentu. [Dane Spectrum](https://spectrumfilaments.com/wp-content/uploads/2022/05/en_tds_spectrum_sflex_85a.pdf). |
| [S-Flex 90A](Spectrum/Spectrum-S-Flex-90A-Q2-0.4.qdsflmt) | 225 / 220 | 55 / 55 | 0 | 3 | Podawanie zewnętrzne. [Dane Spectrum](https://spectrumfilaments.com/en/material-comparison/). |
| [S-Flex 98A](Spectrum/Spectrum-S-Flex-98A-Q2-0.4.qdsflmt) | 225 / 225 | 60 / 55 | 0 | 4 | Podawanie zewnętrzne. Gęstość według katalogu 2025. [Dane Spectrum](https://spectrumfilaments.com/en/material-comparison/). |
| [The Filament ASA](Spectrum/Spectrum-The-Filament-ASA-Q2-0.4.qdsflmt) | 250 / 245 | 95 / 90 | 50 | 9 | [Dane Spectrum](https://www.spectrumfilaments.com/wp-content/uploads/2025/09/en_tds_the_filament_asa.pdf). |
| [The Filament PETG Lite](Spectrum/Spectrum-The-Filament-PETG-Lite-Q2-0.4.qdsflmt) | 245 / 240 | 60 / 60 | 0 | 9 | 60°C na stole według TDS. Osobna seria względem PET-G Premium. [Dane Spectrum](https://shop.spectrumfilaments.com/data/include/cms/download/tds/EN_TDS_The_Filament_PETG_Lite.pdf?v=1756980721386). |
| [The Filament PLA Lite](Spectrum/Spectrum-The-Filament-PLA-Lite-Q2-0.4.qdsflmt) | 210 / 205 | 50 / 45 | 0 | 9 | [Dane Spectrum](https://shop.spectrumfilaments.com/data/include/cms/download/tds/EN_TDS_The_Filament_PLA_Lite.pdf?v=1756980721386). |
| [WOOD](Spectrum/Spectrum-WOOD-Q2-0.4.qdsflmt) | 200 / 195 | 45 / 45 | 0 | 4.5 | Zakres wspólny karty produktu i tabeli porównawczej. Producent dopuszcza 0,4 mm. [Dane Spectrum](https://spectrumfilaments.com/en/filament/wood/). |
| [rPETG](Spectrum/Spectrum-rPETG-Q2-0.4.qdsflmt) | 245 / 240 | 75 / 70 | 0 | 9 | [Dane Spectrum](https://spectrumfilaments.com/wp-content/uploads/2024/11/spectrum-portfolio-2025-en.pdf). |
| [rPLA](Spectrum/Spectrum-rPLA-Q2-0.4.qdsflmt) | 210 / 205 | 50 / 45 | 0 | 8 | [Dane Spectrum](https://spectrumfilaments.com/en/material-comparison/). |
| [smart ABS](Spectrum/Spectrum-smart-ABS-Q2-0.4.qdsflmt) | 250 / 245 | 100 / 100 | 50 | 8.5 | [Dane Spectrum](https://spectrumfilaments.com/en/material-comparison/). |

- **The Filament PETG Lite** i **PET-G Premium** mają osobne profile. Karta PETG Lite podaje 60°C na stole i nawiew 75–100% po pierwszych warstwach.
- **S-Flex 85A, 90A i 98A** podawaj z zewnętrznej szpuli. Limity przepływu wynoszą odpowiednio 2,2, 3 i 4 mm³/s.
- **PA6 Low Warp i PA12 CF15** podawaj z suchego zewnętrznego zasobnika. Wartości komory są punktami startowymi z uwzględnieniem możliwości Q2. Dla PA12 CF15 użyj dyszy odpornej na ścieranie.
- **PLA Carbon i PET-G Carbon** pozostają poza zestawem 0,4 mm, ponieważ producent zaleca większą średnicę. Karta PA6 CF15 podaje minimum 0,50 mm. PC 275 odłożono, ponieważ jego TDS opracowano na dyszy 0,5 mm i dopuszcza stół do 130°C, podczas gdy Q2 osiąga 120°C. [PLA Carbon](https://spectrumfilaments.com/en/filament/pla-carbon/) · [PET-G Carbon](https://spectrumfilaments.com/en/filament/pet-g-carbon/) · [PA6 CF15](https://spectrumfilaments.com/wp-content/uploads/2021/09/spectrum_pa6_cf15.pdf) · [PC 275](https://spectrumfilaments.com/wp-content/uploads/2023/10/en_tds_spectrum_pc_275.pdf).

## Rozszerzenie Fiberlogy

Fiberlogy ma 29 profili w bibliotece. Poniżej podano ustawienia 19 nowych pozycji. Pierwsza wartość w parze dotyczy pierwszej warstwy. Temperatury stołu dotyczą teksturowanej PEI z przygotowaniem powierzchni wskazanym w uwagach. Przepływ w mm³/s jest ustawieniem startowym.

| Profil | Dysza °C | Stół °C | Komora °C | Limit | Źródło i uwagi |
| --- | --- | --- | ---: | ---: | --- |
| [Fiberlogy ABS+GF](Fiberlogy/Fiberlogy-ABS%2BGF-Q2-0.4.qdsflmt) | 280 / 275 | 90 / 90 | 55 | 8 | Suszenie 60°C przez 4 h. Dysza odporna na ścieranie. [Dane materiału](https://fiberlogy.com/product/filament-absgf/). |
| [Fiberlogy ABS Plus](Fiberlogy/Fiberlogy-ABS-Plus-Q2-0.4.qdsflmt) | 260 / 255 | 100 / 100 | 55 | 9 | Suszenie 60°C przez 4 h. [Dane materiału](https://fiberlogy.com/product/filament-abs-plus/). |
| [Fiberlogy BVOH](Fiberlogy/Fiberlogy-BVOH-Q2-0.4.qdsflmt) | 210 / 205 | 60 / 60 | 0 | 3 | Materiał podporowy rozpuszczalny w wodzie. Suszenie 50°C przez 4 h. [Dane materiału](https://fiberlogy.com/filamenty/support/bvoh/). |
| [Fiberlogy CPE HT](Fiberlogy/Fiberlogy-CPE-HT-Q2-0.4.qdsflmt) | 275 / 270 | 120 / 120 | 0 | 7 | 120°C na stole to górny limit Q2. Karta produktu podaje suszenie 80°C przez 4 h. [Dane materiału](https://fiberlogy.com/en/filaments/cpe-en/cpe-ht-en/). |
| [Fiberlogy FiberFlex 30D](Fiberlogy/Fiberlogy-FiberFlex-30D-Q2-0.4.qdsflmt) | 215 / 210 | 70 / 70 | 0 | 2.5 | Suszenie 60°C przez 4 h. Podawanie zewnętrzne, klej na PEI. W procesie ustaw prędkości druku poniżej 35 mm/s. [Dane materiału](https://fiberlogy.com/en/filaments/flex-en/fiberflex-30d-en/). |
| [Fiberlogy FiberSatin](Fiberlogy/Fiberlogy-FiberSatin-Q2-0.4.qdsflmt) | 215 / 210 | 60 / 60 | 0 | 9 | Suszenie 40°C przez 4 h. Na PEI zastosuj warstwę rozdzielającą zgodną z zaleceniami producenta. [Dane materiału](https://fiberlogy.com/filamenty/pla/pla-fibersatin/). |
| [Fiberlogy FiberSilk](Fiberlogy/Fiberlogy-FiberSilk-Q2-0.4.qdsflmt) | 225 / 220 | 60 / 60 | 0 | 7.5 | Suszenie 40°C przez 4 h. [Dane materiału](https://fiberlogy.com/filamenty/pla/pla-fibersilk/). |
| [Fiberlogy FiberWORKS PETG](Fiberlogy/Fiberlogy-FiberWORKS-PETG-Q2-0.4.qdsflmt) | 250 / 245 | 70 / 70 | 0 | 9 | Suszenie 60°C przez 4 h. [Dane materiału](https://fiberlogy.com/en/filaments/fiberworks/fiberworks-petg/). |
| [Fiberlogy FiberWORKS PLA](Fiberlogy/Fiberlogy-FiberWORKS-PLA-Q2-0.4.qdsflmt) | 215 / 210 | 60 / 60 | 0 | 10 | Suszenie 50°C przez 4 h. [Dane materiału](https://fiberlogy.com/filamenty/fiberworks/fiberworks-pla/). |
| [Fiberlogy FiberWood](Fiberlogy/Fiberlogy-FiberWood-Q2-0.4.qdsflmt) | 200 / 195 | 60 / 60 | 0 | 4.5 | Wspólny zakres temperatur dyszy z TDS i karty produktu. Suszenie 50°C przez 6 h. Dysza odporna na ścieranie. [Dane materiału](https://fiberlogy.com/product/filament-pla-fiberwood/). |
| [Fiberlogy HD PLA](Fiberlogy/Fiberlogy-HD-PLA-Q2-0.4.qdsflmt) | 215 / 210 | 60 / 60 | 0 | 9 | Wygrzewanie gotowego wydruku jest odrębnym etapem. [Dane materiału](https://fiberlogy.com/wp-content/uploads/2017/03/Instrukcja-wygrzewania-HD-PLA-Fiberlogy.pdf). |
| [Fiberlogy HIPS](Fiberlogy/Fiberlogy-HIPS-Q2-0.4.qdsflmt) | 240 / 235 | 100 / 100 | 45 | 7.5 | Suszenie 60°C przez 4 h. [Dane materiału](https://fiberlogy.com/filamenty/hips/hips-hips/). |
| [Fiberlogy MattFlex 40D](Fiberlogy/Fiberlogy-MattFlex-40D-Q2-0.4.qdsflmt) | 225 / 220 | 70 / 70 | 0 | 3 | Suszenie 50°C przez 4 h. Podawanie zewnętrzne, klej na PEI. [Dane materiału](https://fiberlogy.com/filamenty/flex/mattflex-40d/). |
| [Fiberlogy PCTG+CF](Fiberlogy/Fiberlogy-PCTG%2BCF-Q2-0.4.qdsflmt) | 265 / 260 | 100 / 100 | 0 | 7 | Suszenie 60°C przez 4 h. Dysza odporna na ścieranie. [Dane materiału](https://fiberlogy.com/product/filament-pctgcf/). |
| [Fiberlogy PCTG+GF](Fiberlogy/Fiberlogy-PCTG%2BGF-Q2-0.4.qdsflmt) | 265 / 260 | 100 / 100 | 0 | 6.5 | Suszenie 60°C przez 4 h. Dysza odporna na ścieranie. [Dane materiału](https://fiberlogy.com/filamenty/pctg/pctggf/). |
| [Fiberlogy PETG+CF](Fiberlogy/Fiberlogy-PETG%2BCF-Q2-0.4.qdsflmt) | 250 / 245 | 90 / 90 | 0 | 7 | Suszenie 60°C przez 4 h. Dysza odporna na ścieranie. [Dane materiału](https://fiberlogy.com/product/filament-petgcf/). |
| [Fiberlogy PLA Impact](Fiberlogy/Fiberlogy-PLA-Impact-Q2-0.4.qdsflmt) | 230 / 225 | 60 / 60 | 0 | 9 | Suszenie 50°C przez 4 h. [Dane materiału](https://fiberlogy.com/product/filament-pla-impact/). |
| [Fiberlogy PP](Fiberlogy/Fiberlogy-PP-Q2-0.4.qdsflmt) | 240 / 235 | 0 / 0 | 0 | 5 | Profil dla zgodnej powierzchni PP lub taśmy PP, zgodnie z kartą produktu. 0°C wyłącza grzanie stołu. Suszenie 50°C przez 4 h. [Dane materiału](https://fiberlogy.com/filamenty/pp/pp-pp/). |
| [Fiberlogy PVB FiberSmooth](Fiberlogy/Fiberlogy-PVB-FiberSmooth-Q2-0.4.qdsflmt) | 225 / 220 | 75 / 75 | 0 | 7 | Suszenie 40°C przez 4 h. [Dane materiału](https://fiberlogy.com/product/filament-pvb-fibersmooth-s2/). |

- **PEI 9085** wymaga stołu 160°C i komory powyżej 80°C. Limity Q2 to 120°C i 65°C. [Fiberlogy PEI 9085](https://fiberlogy.com/filamenty/pei/pei-9085/) · [Specyfikacja Q2](https://qidi3d.com/products/qidi-q2).
- **Easy PLA Aurora** pozostaje poza zakresem dyszy 0,4 mm. **PETG+GF** ma wzmiankę w FAQ, lecz brakuje karty konkretnego materiału z parametrami druku. W zestawie jest osobny profil dla udokumentowanego **PCTG+GF**.
- Przy **FiberWood** zestawiono [nowszy TDS](https://fiberlogy.com/app/uploads/2026/08/FIBERLOGY_FIBERWOOD_TDS.pdf) i stronę produktu. TDS dokumentuje próbkę z dyszy 0,4 mm. Dla **FiberFlex 30D** przyjęto 70°C na stole z bieżącej strony producenta, która różni się od starszego TDS.

## Rozszerzenie Prof. LAB

Prof. LAB ma 17 profili w bibliotece. Poniżej podano ustawienia 12 nowych pozycji. Pierwsza wartość w parze dotyczy pierwszej warstwy. Temperatury stołu dotyczą teksturowanej PEI z przygotowaniem powierzchni wskazanym w uwagach. Przepływ w mm³/s jest ustawieniem startowym.

| Profil | Dysza °C | Stół °C | Komora °C | Limit | Źródło i uwagi |
| --- | --- | --- | ---: | ---: | --- |
| [Prof. LAB ASA](Prof-LAB/Prof.-LAB-ASA-Q2-0.4.qdsflmt) | 250 / 250 | 105 / 100 | 55 | 7 | [Dane materiału](https://professionallab.cz/en/products/prof-lab-asa-white-bila-1-kg). |
| [Prof. LAB HS-PLA](Prof-LAB/Prof.-LAB-HS-PLA-Q2-0.4.qdsflmt) | 215 / 215 | 60 / 55 | 0 | 9 | Limit odpowiada ok. 100 mm/s dla linii 0,45 mm i warstwy 0,20 mm. [Dane materiału](https://www.professionallab.cz/en/products/prof-lab-pla-hyper-gray-1-kg). |
| [Prof. LAB PA12+CF15 Black](Prof-LAB/Prof.-LAB-PA12%2BCF15-Black-Q2-0.4.qdsflmt) | 270 / 265 | 100 / 95 | 45 | 5 | Dysza odporna na ścieranie, suchy zasobnik zewnętrzny. Zalecane suszenie 80–90°C przez około 4 h. [Dane materiału](https://professionallab.cz/pl/products/nylon-pa12cf15-cerny-karbonovy-filament-professional-lab). |
| [Prof. LAB PA12 Black](Prof-LAB/Prof.-LAB-PA12-Black-Q2-0.4.qdsflmt) | 265 / 260 | 100 / 95 | 45 | 4.5 | Suchy zasobnik zewnętrzny. Sprzedawca zaleca suszenie przed długim drukiem bez podania konkretnego cyklu. [Dane materiału](https://professionallab.cz/en/products/professional-lab-pa12-black-cerna-1-kg). |
| [Prof. LAB PETG CF Black](Prof-LAB/Prof.-LAB-PETG-CF-Black-Q2-0.4.qdsflmt) | 260 / 255 | 90 / 85 | 0 | 5.4 | Dysza odporna na ścieranie. [Dane materiału](https://www.professionallab.cz/en/products/professional-lab-petg-cf-black-1kg). |
| [Prof. LAB PETG Transparent](Prof-LAB/Prof.-LAB-PETG-Transparent-Q2-0.4.qdsflmt) | 240 / 235 | 75 / 70 | 0 | 7 | [Dane materiału](https://professionallab.cz/products/prof-lab-petg-transparent-pruhledna-1-kg). |
| [Prof. LAB PLA+](Prof-LAB/Prof.-LAB-PLA%2B-Q2-0.4.qdsflmt) | 215 / 210 | 60 / 55 | 0 | 6.3 | Limit przepływu dostosowany do prędkości 30–70 mm/s wskazanej w TDS PLA+. [Dane materiału](https://professionallab.cz/en/products/prof-lab-pla-plus-black-cerna-1-kg). |
| [Prof. LAB PLA Basic](Prof-LAB/Prof.-LAB-PLA-Basic-Q2-0.4.qdsflmt) | 210 / 205 | 60 / 55 | 0 | 6.3 | Limit przepływu dostosowany do prędkości 30–70 mm/s wskazanej w TDS PLA. [Dane materiału](https://professionallab.cz/en/products/prof-lab-pla-basic-1-kg). |
| [Prof. LAB PLA Meta](Prof-LAB/Prof.-LAB-PLA-Meta-Q2-0.4.qdsflmt) | 210 / 205 | 55 / 55 | 0 | 8 | [Dane materiału](https://professionallab.cz/en/products/prof-lab-pla-meta-meta-yellow-metalicka-zluta-1-kg). |
| [Prof. LAB PLA Pastel Yellow](Prof-LAB/Prof.-LAB-PLA-Pastel-Yellow-Q2-0.4.qdsflmt) | 205 / 200 | 55 / 50 | 0 | 7 | Udokumentowany wariant Pastel Yellow. [Dane materiału](https://professionallab.cz/en/products/professional-lab-pla-pastel-yellow-zluta-1-kg). |
| [Prof. LAB PLA Silk](Prof-LAB/Prof.-LAB-PLA-Silk-Q2-0.4.qdsflmt) | 220 / 215 | 60 / 55 | 0 | 7 | Zachowawczy przepływ dla równomiernego połysku. [Dane materiału](https://www.professionallab.cz/en/products/prof-lab-pla-silk-black-1-kg). |
| [Prof. LAB PLA Wood](Prof-LAB/Prof.-LAB-PLA-Wood-Q2-0.4.qdsflmt) | 210 / 205 | 60 / 55 | 0 | 5 | Konserwatywny przepływ. Opis produktu nie określa minimalnej średnicy dyszy. [Dane materiału](https://professionallab.cz/en/products/prof-lab-pla-basic-wood-drevo-1-kg). |

- Dla PLA Basic i PLA+ wykorzystano także [TDS PLA](https://c.cdnmp.net/712781591/content/Profesional%20Lab%20TDS_PLA.pdf) i [TDS PLA+](https://rpishop.cz/wp-content/uploads/2025/06/LAB001_4.pdf). Limity przepływu odnoszą się do przykładowej linii 0,45 mm i warstwy 0,20 mm.
- Dla PA12, PA12+CF15, ASA i PETG CF wykorzystano karty konkretnych produktów. Temperatury komory i przepływ są wartościami startowymi dla Q2. Brakujące wartości statystyczne, takie jak gęstość, dziedziczą profil fabryczny.

## Rozszerzenie ROSA3D

ROSA3D ma 32 profili. Poniżej podano ustawienia 28 nowych pozycji dla teksturowanej PEI. Pierwsza wartość w parze dotyczy pierwszej warstwy. Limit jest ustawieniem startowym w mm³/s.

| Profil | Dysza °C | Stół °C | Komora °C | Limit | Źródło i uwagi |
| --- | --- | --- | ---: | ---: | --- |
| [ROSA3D ABS+ Matt](ROSA3D/ROSA3D-ABS%2B-Matt-Q2-0.4.qdsflmt) | 255 / 250 | 100 / 100 | 55 | 8.5 | Suszenie 80°C przez 3–4 h, przy dolnej granicy TDS (80–90°C). [Dane materiału](https://rosa3d.pl/wp-content/uploads/2022/10/TDS-ROSA-ABS-EN.pdf). |
| [ROSA3D ABS V0 FR](ROSA3D/ROSA3D-ABS-V0-FR-Q2-0.4.qdsflmt) | 250 / 245 | 100 / 95 | 55 | 5.4 | Przepływ 5,4 mm³/s odpowiada ok. 60 mm/s dla linii 0,45 mm i warstwy 0,20 mm. [Dane materiału](https://rosa3d.pl/wp-content/uploads/2022/01/TDS-ROSA3D-ABS-V0-FR-PL.pdf). |
| [ROSA3D ASA](ROSA3D/ROSA3D-ASA-Q2-0.4.qdsflmt) | 245 / 240 | 100 / 95 | 55 | 8 | [Dane materiału](https://rosa3d.pl/wp-content/uploads/2020/01/TDS-ROSA-ASA-PL.pdf). |
| [ROSA3D BioCREATE HT](ROSA3D/ROSA3D-BioCREATE-HT-Q2-0.4.qdsflmt) | 245 / 240 | 70 / 65 | 0 | 8.5 | Suszenie 50°C przez 4 h. Bez nawiewu na pierwszych warstwach. [Dane materiału](https://www.rosa3d.pl/biocreate-ht-filament-biodegradowalny-i-odporny-termicznie). |
| [ROSA3D BioWOOD](ROSA3D/ROSA3D-BioWOOD-Q2-0.4.qdsflmt) | 195 / 190 | 50 / 45 | 0 | 5.5 | Producent dopuszcza dyszę 0,4 mm. [Dane materiału](https://www.rosa3d.pl/biowood-kompostowalny-filament-z-wloknami-drewnianymi). |
| [ROSA3D PETG CarbonLook](ROSA3D/ROSA3D-PETG-CarbonLook-Q2-0.4.qdsflmt) | 245 / 240 | 75 / 70 | 0 | 9 | Suszenie 60°C przez 4 h. [Dane materiału](https://rosa3d.pl/wp-content/uploads/2020/03/TDS-ROSA-PET-G-CarbonLook-PL.pdf). |
| [ROSA3D PETG ESD](ROSA3D/ROSA3D-PETG-ESD-Q2-0.4.qdsflmt) | 250 / 245 | 75 / 70 | 0 | 7.5 | Suszenie 60°C przez 4 h. [Dane materiału](https://www.rosa3d.pl/filament-3d-petg-esd-black-05kg-175mm). |
| [ROSA3D PETG Galaxy HS](ROSA3D/ROSA3D-PETG-Galaxy-HS-Q2-0.4.qdsflmt) | 245 / 240 | 75 / 70 | 0 | 10 | Suszenie 60°C przez 4 h. [Dane materiału](https://www.rosa3d.pl/filament-3d-pet-g-galaxy-hs-black-1kg-175mm). |
| [ROSA3D PETG HT](ROSA3D/ROSA3D-PETG-HT-Q2-0.4.qdsflmt) | 255 / 250 | 85 / 80 | 0 | 8 | Suszenie 70°C przez 6–8 h przed każdym wydrukiem. [Dane materiału](https://www.rosa3d.pl/filament-3d-refill-pet-g-ht-winter-white-refill-1kg-175mm). |
| [ROSA3D PETG Structure HS](ROSA3D/ROSA3D-PETG-Structure-HS-Q2-0.4.qdsflmt) | 245 / 240 | 70 / 65 | 0 | 10 | Suszenie 60°C przez 4 h. [Dane materiału](https://smart3d.s2.cdn-upgates.com/n/n691af984348c5-tds-filament-3d-refill-pet-g-structure-hs.pdf). |
| [ROSA3D PETG True Matt](ROSA3D/ROSA3D-PETG-True-Matt-Q2-0.4.qdsflmt) | 245 / 240 | 75 / 70 | 0 | 8 | Suszenie 60°C przez 4 h. [Dane materiału](https://www.rosa3d.pl/filament-3d-petg-true-matt-winter-white-1kg-175mm). |
| [ROSA3D PETG V0 FR](ROSA3D/ROSA3D-PETG-V0-FR-Q2-0.4.qdsflmt) | 245 / 240 | 70 / 65 | 0 | 7.5 | Suszenie 60°C przez 4 h. [Dane materiału](https://www.rosa3d.pl/filament-3d-pet-g-v0-fr-black-1kg-175mm). |
| [ROSA3D PLA CarbonLook](ROSA3D/ROSA3D-PLA-CarbonLook-Q2-0.4.qdsflmt) | 215 / 210 | 60 / 55 | 0 | 8 | Odmiana CarbonLook ma osobny profil od PLA-CF. [Dane materiału](https://download.kamami.pl/p587730-TDS-ROSA-PLA-CarbonLook-PL.pdf). |
| [ROSA3D PLA Galaxy](ROSA3D/ROSA3D-PLA-Galaxy-Q2-0.4.qdsflmt) | 215 / 210 | 60 / 55 | 0 | 9 | [Dane materiału](https://zadar.pl/userdata/public/assets/karty-filamentow/tds-pla-galaxy-rosa-3d.pdf). |
| [ROSA3D PLA High Speed](ROSA3D/ROSA3D-PLA-High-Speed-Q2-0.4.qdsflmt) | 210 / 205 | 60 / 55 | 0 | 11 | Dla standardowego tempa z TDS. Suszenie 60°C przez 4 h. [Dane materiału](https://rosa3d.pl/wp-content/uploads/2023/12/TDS-ROSA-PLA-HS-EN.pdf). |
| [ROSA3D PLA Magic](ROSA3D/ROSA3D-PLA-Magic-Q2-0.4.qdsflmt) | 215 / 210 | 55 / 50 | 0 | 7.5 | Parametry standardowej prędkości z karty wariantu Goblin. [Dane materiału](https://www.rosa3d.pl/filament-3d-refill-pla-magic-goblin-refill-1kg-175mm). |
| [ROSA3D PLA Pastel](ROSA3D/ROSA3D-PLA-Pastel-Q2-0.4.qdsflmt) | 210 / 205 | 55 / 50 | 0 | 9 | Suszenie 50°C przez 4 h. [Dane materiału](https://rosa3d.pl/wp-content/uploads/2023/03/TDS-ROSA-PLA-Pastel-EN-1.pdf). |
| [ROSA3D PLA Plus ProSpeed Impact](ROSA3D/ROSA3D-PLA-Plus-ProSpeed-Impact-Q2-0.4.qdsflmt) | 220 / 215 | 60 / 60 | 0 | 10 | [Dane materiału](https://rosa3d.pl/wp-content/uploads/2022/05/TDS-ROSA3D-PLA-Plus-ProSpeed-PL.pdf). |
| [ROSA3D PLA Rainbow](ROSA3D/ROSA3D-PLA-Rainbow-Q2-0.4.qdsflmt) | 215 / 210 | 55 / 50 | 0 | 8 | Suszenie 50°C przez 4 h. [Dane materiału](https://rosa3d.pl/wp-content/uploads/2021/05/TDS-ROSA-PLA-Rainbow.pdf). |
| [ROSA3D PLA Silk](ROSA3D/ROSA3D-PLA-Silk-Q2-0.4.qdsflmt) | 215 / 210 | 55 / 50 | 0 | 7.5 | Umiarkowany przepływ pod równomierne wykończenie. [Dane materiału](https://rosa3d.pl/wp-content/uploads/2022/03/TDS-ROSA3D-PLA-SILK-PL.pdf). |
| [ROSA3D PLA Speed Matt](ROSA3D/ROSA3D-PLA-Speed-Matt-Q2-0.4.qdsflmt) | 230 / 225 | 60 / 55 | 0 | 10 | Suszenie 50°C przez 4 h. Gęstość z zakresu TDS. [Dane materiału](https://smart3d.s2.cdn-upgates.com/s/s68dab5fe95dea-filament-3d-refill-pla-speed-matt-black-1-75mm-1kg.pdf). |
| [ROSA3D PVA](ROSA3D/ROSA3D-PVA-Q2-0.4.qdsflmt) | 205 / 200 | 60 / 55 | 0 | 3 | Materiał podporowy rozpuszczalny w wodzie. Druk z suchego zasobnika. [Dane materiału](https://rosa3d.pl/wp-content/uploads/2022/03/TDS-ROSA3D-PVA-PL.pdf). |
| [ROSA3D PVB](ROSA3D/ROSA3D-PVB-Q2-0.4.qdsflmt) | 220 / 215 | 70 / 70 | 0 | 7 | Suszenie 45°C przez 4 h według aktualizacji karty ROSA3D. [Dane materiału](https://download.kamami.pl/p587912-p587731-TDS-ROSA-PVB-PL.pdf). |
| [ROSA3D R-PCTG](ROSA3D/ROSA3D-R-PCTG-Q2-0.4.qdsflmt) | 255 / 250 | 80 / 75 | 0 | 8 | Suszenie 60°C przez 4 h. TDS zaleca zamkniętą komorę. [Dane materiału](https://filamentia.s22.cdn-upgates.com/0/068c8012f2048f-filament-3d-refill-r-pctg-black.pdf). |
| [ROSA3D R-PETG Impact](ROSA3D/ROSA3D-R-PETG-Impact-Q2-0.4.qdsflmt) | 250 / 245 | 75 / 70 | 0 | 8.5 | Suszenie 60°C przez 4–6 h. [Dane materiału](https://www.rosa3d.pl/filament-3d-refill-r-pet-g-impact-black-refill-1kg-175mm). |
| [ROSA3D R-PLA](ROSA3D/ROSA3D-R-PLA-Q2-0.4.qdsflmt) | 215 / 210 | 60 / 55 | 0 | 9 | Suszenie 50°C przez 4 h. [Dane materiału](https://rosa3d.pl/wp-content/uploads/2022/07/TDS-R-PLA-PL-1.pdf). |
| [ROSA3D ROSA-Flex 85A](ROSA3D/ROSA3D-ROSA-Flex-85A-Q2-0.4.qdsflmt) | 235 / 230 | 50 / 50 | 0 | 2.3 | Suszenie 80°C przez co najmniej 4 h. Podawanie zewnętrzne, z krótkim torem filamentu. [Dane materiału](https://rosa3d.pl/wp-content/uploads/2021/09/TDS-ROSA-Flex-85A-EN-1.pdf). |
| [ROSA3D ROSA-Flex 96A](ROSA3D/ROSA3D-ROSA-Flex-96A-Q2-0.4.qdsflmt) | 235 / 230 | 55 / 50 | 0 | 4 | Suszenie 80°C przez 4 h. Podawanie zewnętrzne. [Dane materiału](https://rosa3d.pl/wp-content/uploads/2021/03/TDS-ROSA-Flex-96A-PL-3.pdf). |

- **ROSA-Flex 85A i 96A:** TDS podaje 80°C przez odpowiednio co najmniej 4 h i 4 h. Profile są przeznaczone do podawania zewnętrznego.
- **PA12+15CF, PETG+10CF, PCTG+10CF i PCTG+10GF** wymagają lub mają zalecenie szerszej dyszy niż 0,4 mm. Nie dołączono ich do tej paczki. [PA12+15CF](https://rosa3d.pl/wp-content/uploads/2019/10/TDS-ROSA-PA12-15CF-PL-1.pdf) · [PETG+10CF](https://filamentia.s22.cdn-upgates.com/0/068c7f13785484-filament-3d-pet-g-10cf-1kg.pdf) · [PCTG+10CF](https://www.rosa3d.pl/filament-3d-pctg-plus-10cf-black-03kg-175mm) · [PCTG+10GF](https://www.rosa3d.pl/filament-3d-pctg-plus-10gf-black-03kg-175mm).
- Dla **PC+PTFE** producent rekomenduje suszenie 110°C przez co najmniej 3 h. Tego materiału nie włączono do partii opracowanej z uwzględnieniem suszenia przy 80°C. [TDS PC+PTFE](https://rosa3d.pl/wp-content/uploads/2022/04/TDS-ROSA3D-PCPTFE-PL.pdf).
- Warianty **PLA LW Aero** i **TPU Flex LW** pozostają do osobnego opracowania. Są to materiały aktywnie spieniane i wymagają powiązania temperatury z przepływem oraz oczekiwaną gęstością. [Katalog ROSA3D](https://www.rosa3d.pl/files/eabda58e-fd49-4426-8955-f184cb59e8a5).

## Rozszerzenie Devil Design

Devil Design ma 10 profili. Poniżej podano ustawienia 4 nowych pozycji dla teksturowanej PEI. Pierwsza wartość w parze dotyczy pierwszej warstwy. Limit jest ustawieniem startowym w mm³/s.

| Profil | Dysza °C | Stół °C | Komora °C | Limit | Źródło i uwagi |
| --- | --- | --- | ---: | ---: | --- |
| [Devil Design ABS-T](Devil-Design/Devil-Design-ABS-T-Q2-0.4.qdsflmt) | 240 / 235 | 100 / 95 | 50 | 7 | Nawiew modelu wyłączony zgodnie z kartą produktu. [Dane materiału](https://devildesign.com/download/ABS-T_-_product_card.pdf). |
| [Devil Design HIPS](Devil-Design/Devil-Design-HIPS-Q2-0.4.qdsflmt) | 240 / 235 | 100 / 95 | 45 | 7 | Nawiew modelu wyłączony zgodnie z kartą produktu. [Dane materiału](https://devildesign.com/download/HIPS_-_product_card.pdf). |
| [Devil Design SILK DUAL](Devil-Design/Devil-Design-SILK-DUAL-Q2-0.4.qdsflmt) | 235 / 230 | 60 / 55 | 0 | 7 | Dla dwukolorowej żyłki współwytłaczanej. Karta opisuje chłodzenie jako opcjonalne. [Dane materiału](https://devildesign.com/download/SILK_DUAL_-_product_card.pdf). |
| [Devil Design SILK](Devil-Design/Devil-Design-SILK-Q2-0.4.qdsflmt) | 235 / 230 | 60 / 55 | 0 | 7.5 | Blend PLA i PET-G. Spokojny przepływ dla równomiernego połysku. [Dane materiału](https://devildesign.com/download/SILK_-_product_card.pdf). |

- **PA12 Natural** jest już w zestawie i obejmuje szpulę SOLO 0,33 kg. [Karta PA12 Devil Design](https://devildesign.com/download/PA12_-_product_card.pdf) nie określa temperatury ani czasu suszenia, więc nie wpisano cyklu 80°C do tego profilu.
- **ABS-T** pochodzi z karty producenta. Dostępność tej linii zależy od rynku. [Karta ABS-T](https://devildesign.com/download/ABS-T_-_product_card.pdf).

## Weryfikacja i kalibracja

Sprawdzono strukturę archiwów, ścieżki w manifestach, unikalność nazw i identyfikatorów oraz dziedziczenie ustawień z fabrycznych profili Q2. Porównano temperatury z dokumentacją materiałów. Profile nie przeszły testu importu w aplikacji ani fizycznego wydruku. Flow Ratio, Pressure Advance i retrakcja są wartościami odziedziczonymi z baz QIDI. Limity przepływu są zachowawczymi wartościami startowymi do indywidualnej kalibracji.

Ustawienie grzania komory zależy od materiału. Wartości dla poszczególnych profili są w tabelach. Dla tych materiałów użyj zamkniętej komory, zapewnij wentylację pomieszczenia i pozostaw Polar Cooler wyłączony podczas rozgrzewania komory. Polar Cooler ustawiasz z poziomu drukarki lub opcji wysyłania w QIDI Studio. Temperatury innych powierzchni niż fabryczne teksturowane PEI pochodzą z profili bazowych. Zgodność z QIDI Box zależy także od szpuli i toru podawania. Sprawdź [specyfikację QIDI Box](https://qidi3d.com/products/qidi-box) przed użyciem.

Własne profile i dokumentacja są dostępne na licencji [MIT](LICENSE). Archiwa zawierają jedynie własne presety i ich nadpisania. Fabryczne presety QIDI są ładowane z instalacji użytkownika.
