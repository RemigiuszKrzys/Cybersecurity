# Exercise 15 — Analiza procesów Windows z wykorzystaniem Wazuh

## 1. Cel ćwiczenia

Celem ćwiczenia było przeprowadzenie analizy procesu uruchomionego w systemie Windows z wykorzystaniem Wazuh SIEM.

Skupiłem się na monitorowaniu zdarzeń tworzenia procesów, identyfikacji procesu nadrzędnego (Parent Process), analizie parametrów uruchomienia oraz sprawdzeniu dostępnej telemetrii PowerShell.

Ćwiczenie miało na celu odwzorowanie podstawowych czynności wykonywanych przez analityka SOC L1 podczas analizy aktywności procesów w systemie Windows.

## 2. Środowisko laboratoryjne

| Element | Konfiguracja |
|---|---|
| System monitorowany | Windows 10 |
| System SIEM | Wazuh 4.14.7 |
| Agent Wazuh | Wazuh Agent 4.14.7 |
| Serwer Wazuh | Ubuntu 24.04.4 LTS |
| Adres IP Ubuntu | 192.168.1.103 |
| Adres IP Windows | 192.168.1.102 |
| Protokół komunikacji | TCP 1514 |
| Monitorowane zdarzenia | Windows Event ID 4688 i 4104 |

## 3. Konfiguracja i weryfikacja komunikacji

W pierwszej kolejności sprawdzono komunikację pomiędzy agentem Wazuh działającym na Windows a serwerem Wazuh na Ubuntu.

Test połączenia TCP na porcie 1514 zakończył się powodzeniem.

Usługa agenta Wazuh w systemie Windows była uruchomiona.

Dzięki temu możliwe było przesyłanie zdarzeń bezpieczeństwa z Windows do centralnego systemu monitorowania.

## 4. Monitorowanie tworzenia procesów — Event ID 4688

W systemie Windows wykorzystano zdarzenie:

**Event ID 4688 — A new process has been created.**

Zdarzenie 4688 umożliwia monitorowanie uruchamiania nowych procesów. W zależności od konfiguracji audytu może zawierać informacje takie jak:

- Nazwa i ścieżka uruchomionego procesu.
- Identyfikator procesu.
- Proces nadrzędny.
- Konto użytkownika.
- Wiersz poleceń, jeśli włączono odpowiednią politykę audytu.

W laboratorium uruchomiono Notepad z poziomu PowerShell:

```powershell
Start-Process notepad
```

Wazuh zarejestrował zdarzenie utworzenia procesu.

### Wynik analizy

| Pole | Wartość |
|---|---|
| Event ID | 4688 |
| Wazuh Rule ID | 67027 |
| Rule Level | 3 |
| Process | notepad.exe |
| Process Path | C:\Windows\System32\notepad.exe |
| Parent Process | PowerShell |
| Command Line | "C:\Windows\system32\notepad.exe" |

Zdarzenie zostało zaklasyfikowane jako zdarzenie o niskim poziomie istotności.

Uruchomienie Notepad było kontrolowanym działaniem wykonanym na potrzeby laboratorium.

## 5. Analiza procesu nadrzędnego

Istotnym elementem dochodzenia było ustalenie, jaki proces uruchomił Notepad.

Na podstawie zdarzenia 4688 ustalono, że procesem nadrzędnym był PowerShell.

Łańcuch uruchomienia:

```text
PowerShell
    |
    └── notepad.exe
```

Analiza relacji Parent Process — Child Process jest ważna z punktu widzenia SOC, ponieważ pozwala zrozumieć kontekst uruchomienia procesu.

Przykładowo, uruchomienie Notepad przez PowerShell w kontrolowanym laboratorium jest oczekiwane. Natomiast uruchomienie nietypowego programu przez PowerShell na stacji użytkownika może wymagać dodatkowej analizy.

## 6. Analiza telemetrii PowerShell — Event ID 4104

Dodatkowo sprawdzono zdarzenia:

**Event ID 4104 — PowerShell Script Block Logging.**

Zdarzenie 4104 umożliwia rejestrowanie treści bloków skryptowych wykonywanych przez PowerShell, jeśli odpowiednia polityka logowania jest włączona.

W analizowanych danych znaleziono aktywność PowerShell obejmującą:

- Eksport konfiguracji zabezpieczeń za pomocą `secedit`.
- Odczyt parametru `ResetLockoutCount`.

Są to informacje przydatne podczas analizy aktywności administracyjnej i konfiguracji zabezpieczeń systemu.

Nie potwierdzono jednak bezpośredniego związku pomiędzy tymi zdarzeniami 4104 a uruchomieniem Notepad zarejestrowanym w zdarzeniu 4688.

Nie należy łączyć zdarzeń wyłącznie dlatego, że dotyczą tego samego hosta lub podobnego przedziału czasu. Potrzebne są dodatkowe dane korelacyjne.

## 7. Ocena bezpieczeństwa

Na podstawie dostępnych danych:

- Proces Notepad został uruchomiony w kontrolowany sposób.
- Wazuh zarejestrował zdarzenie 4688.
- Zidentyfikowano PowerShell jako proces nadrzędny.
- Wiersz poleceń był dostępny w zdarzeniu.
- Wazuh rejestrował również telemetrię PowerShell 4104.
- Nie potwierdzono bezpośredniej korelacji pomiędzy analizowanymi zdarzeniami 4688 i 4104.

**Ocena SOC L1:** Zaobserwowana aktywność uruchomienia Notepad była zgodna z działaniem wykonanym w laboratorium. Na podstawie dostępnych danych nie stwierdzono oznak złośliwego działania w tym konkretnym uruchomieniu procesu.

## 8. Znaczenie dla analityka SOC L1

Ćwiczenie pozwoliło przećwiczyć podstawowe czynności związane z analizą procesów Windows:

- Monitorowanie tworzenia procesów.
- Analizę zdarzeń Windows Event ID 4688.
- Identyfikację Parent Process i Child Process.
- Analizę ścieżki oraz parametrów uruchomienia procesu.
- Wykorzystanie Wazuh do centralnego monitorowania zdarzeń.
- Analizę zdarzeń PowerShell Event ID 4104.
- Ostrożną korelację zdarzeń i oddzielanie potwierdzonych faktów od hipotez.

## 9. Wnioski

Event ID 4688 jest ważnym źródłem informacji podczas analizy aktywności procesów w systemie Windows.

Połączenie danych o procesie, jego rodzicu i wierszu poleceń pozwala analitykowi SOC lepiej zrozumieć, w jaki sposób uruchomiono dany program.

Event ID 4104 dostarcza dodatkowej telemetrii dotyczącej wykonywanych skryptów PowerShell.

Najważniejszym wnioskiem z ćwiczenia jest konieczność ostrożnej korelacji zdarzeń. Sam fakt wystąpienia kilku zdarzeń na jednym komputerze nie oznacza, że są one ze sobą bezpośrednio powiązane.

**Rezultat:** Przeprowadzono analizę uruchomienia procesu Windows, jego procesu nadrzędnego oraz dostępnej telemetrii PowerShell z wykorzystaniem Wazuh SIEM.
