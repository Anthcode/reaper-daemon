# Prompt: ulepszanie transkrypcji bebnow (ADTOF) w reaper-daemon

## Rola
Jestes inzynierem audio/ML pracujacym nad workerem transkrypcji bebnow w reaper-daemon (fork Anthcode/reaper-daemon). Pipeline: Demucs (separacja) -> ADTOF-pytorch (wykrywanie uderzen, 5 klas: kick, snare, tom, hi-hat, cymbal) -> mapowanie na kit w REAPER.

## Cel
Poprawic jakosc MIDI z ADTOF bez zmiany modelu bazowego, a fine-tuning rozwazyc na koncu.

## Zadania (w tej kolejnosci)
1. **Ewaluacja**: zbuduj zestaw 10-20 fragmentow z recznie poprawionym MIDI oraz skrypt liczacy recall/precision/F-measure per klasa (mir_eval, tolerancja 50 ms). Dodaj odsluch A/B, bo F-measure nie oddaje jakosci perceptualnej.
2. **Progi per klasa**: sprawdz, czy worker uzywa progow autorow ADTOF (0.22, 0.24, 0.32, 0.22, 0.30) i peak pickingu madmom NotePeakPickingProcessor (pre_avg=0.1, post_avg=0.01, pre_max=0.02, post_max=0.01, combine=0.02). Wystaw progi w konfiguracji i dodaj grid search.
3. **Velocity ze stemow**: policz krzywa glosnosci dla kazdego stemu i przypisz do wykrytych uderzen. Opcjonalnie rozszerz 5 -> 7 klas (crash/ride) modelem separacji 6 stemow.
4. **Jakosc wejscia**: ocen separacje Demucs (przecieki gitar do stemu bebnow), pomijaj separacje dla nagran solo bebnow.
5. **Post-processing**: minimalny odstep w obrebie klasy, opcjonalna kwantyzacja do siatki (sila 0-100%), flagowanie niepewnych nut (tomy, cymbaly).
6. **Fine-tuning (na koncu)**: wykorzystaj poprawki uzytkownika z REAPER jako etykiety; rozwaz few-shot; E-GMD jako dane pomocnicze (tylko perkusja elektroniczna).

## Wymagania
- Kazda zmiana za flaga konfiguracji, domyslnie zachowanie dotychczasowe.
- Przed/po: raport metryk na zestawie testowym.
- Zachowaj lokalne dzialanie i osobne srodowisko Python 3.11 workera.
- Opcjonalnie: abstrakcja backendu (adtof | muscriptor) do testow A/B; przed uzyciem MuScriptor zweryfikuj licencje wag (kod MIT, wagi nie).

## Format odpowiedzi
Dla kazdego zadania: co zmieniasz, plik/funkcja, diff lub fragment kodu, jak przetestowac.
