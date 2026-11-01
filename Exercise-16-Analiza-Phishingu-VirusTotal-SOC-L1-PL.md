# Ćwiczenie 16 — Analiza phishingu i weryfikacja VirusTotal (SOC L1)

## 1. Cel ćwiczenia

Celem ćwiczenia było przeprowadzenie analizy podejrzanej wiadomości e-mail, identyfikacja charakterystycznych oznak phishingu, ocena potencjalnego wpływu incydentu oraz przygotowanie podstawowych działań reagowania z perspektywy analityka SOC L1.

Dodatkowo wykorzystano VirusTotal do sprawdzenia publicznej strony testowej phishingu.

**Zakres ćwiczenia:**
- Analiza nadawcy, adresu Reply-To i tematu wiadomości.
- Identyfikacja oznak socjotechniki.
- Interpretacja wyników SPF, DKIM i DMARC.
- Weryfikacja adresu URL w VirusTotal.
- Analiza przekierowań i żądań sieciowych.
- Ocena potencjalnego przejęcia konta.
- Przygotowanie osi czasu incydentu.
- Określenie działań SOC L1 i kryteriów eskalacji do SOC L2.

## 2. Analiza wiadomości e-mail

W ramach ćwiczenia przygotowano fikcyjną wiadomość phishingową:

| Pole | Wartość |
|---|---|
| From | security@micros0ft-login.example |
| Reply-To | verify-account@outlook.example |
| Subject | URGENT: Your account will be suspended |
| SPF | Fail |
| DKIM | None |
| DMARC | Fail |

### Zidentyfikowane oznaki phishingu

**1. Podejrzana domena nadawcy**

Adres `micros0ft-login.example` zawiera cyfrę `0` zamiast litery `o`. Jest to przykład techniki typosquattingu, polegającej na wykorzystaniu podobieństwa wizualnego domeny do znanej marki.

**2. Rozbieżność między From i Reply-To**

Adres odpowiedzi jest inny niż adres nadawcy. Sama różnica nie dowodzi phishingu, ale w połączeniu z pozostałymi sygnałami zwiększa podejrzenie.

**3. Presja czasu**

Temat wiadomości sugeruje pilne zawieszenie konta. Informacja o konieczności natychmiastowej weryfikacji tożsamości ma skłonić odbiorcę do pochopnego działania.

**4. Wyniki uwierzytelniania**

Wiadomość zawierała symulowane wyniki:
- SPF: Fail
- DKIM: None
- DMARC: Fail

Takie wyniki są sygnałem ostrzegawczym. W tym ćwiczeniu nie analizowano jednak rzeczywistych nagłówków wiadomości — wyniki zostały przygotowane jako element scenariusza szkoleniowego.

## 3. Analiza adresu URL

W wiadomości umieszczono przykładowy, zdefangowany adres:

`hxxps://micros0ft-login.example/verify`

Adresu nie otwierano.

Domena `.example` jest zarezerwowana do celów dokumentacyjnych i szkoleniowych. Nie jest to rzeczywista domena kampanii phishingowej.

## 4. Weryfikacja VirusTotal

Ponieważ domena z przykładowej wiadomości była fikcyjna, do demonstracji analizy wykorzystano publiczną stronę testową Google Safe Browsing:

`http://testsafebrowsing.appspot.com/s/phishing.html`

Wynik sprawdzenia w VirusTotal:

**10/93 silników oznaczyło adres jako phishing lub zagrożenie związane z oszustwem.**

Wynik pochodzi ze zrzutów ekranu z analizy przeprowadzonej 29.10.2026.

### Najważniejsze obserwacje

- Kilka silników bezpieczeństwa sklasyfikowało stronę jako phishing lub fraud.
- W kategoriach widoczne były m.in. oznaczenia Sophos: `phishing and fraud` oraz Webroot: `Phishing and Other Frauds`.
- Końcowy adres URL korzystał z HTTPS.
- Zaobserwowano przekierowanie z HTTP do HTTPS w obrębie tej samej domeny.
- Strona zwracała kod HTTP 200.
- W sekcji Network Requests widocznych było sześć wpisów dotyczących żądań sieciowych.
- Część zasobów graficznych nie została oznaczona jako złośliwa.
- Jeden z wpisów dotyczył odpowiedzi 404.

### Interpretacja

Wynik 10/93 potwierdza, że publiczna strona testowa jest rozpoznawana przez część silników jako strona phishingowa.

Nie oznacza to jednak, że każda analizowana wiadomość lub domena o podobnej nazwie jest z nią powiązana.

Kod HTTP 200, przekierowanie do HTTPS ani brak wykryć dla pojedynczych zasobów graficznych nie są dowodem bezpieczeństwa strony.

Nie należy również traktować samego błędu 404 jako wskaźnika infekcji.

### Adres IP

W analizie VirusTotal widoczny był adres:

`142.250.114.153`

Jest to adres serwera obsługującego stronę testową. Nie został uznany za złośliwy wskaźnik IOC i nie należy traktować go jako adresu infrastruktury atakującego.

## 5. Analiza potencjalnego wpływu incydentu

W scenariuszu szkoleniowym wiadomość otrzymało pięciu pracowników.

| Pracownik | Zachowanie |
|---|---|
| A | Otrzymał wiadomość, nie kliknął linku |
| B | Kliknął link, ale zamknął stronę |
| C | Kliknął link i podał dane logowania |
| D | Otrzymał wiadomość, nie kliknął linku |
| E | Nie ustalono, czy kliknął link |

Przypadek pracownika C wymaga natychmiastowej eskalacji.

W dalszej części symulacji zaobserwowano:
- Udane logowanie z nieznanego adresu IP `185.XX.XX.74`.
- Brak potwierdzonej informacji o wykorzystaniu MFA.
- Utworzenie zewnętrznej reguły przekazywania wiadomości e-mail.

Są to poważne sygnały możliwego przejęcia konta. W rzeczywistym środowisku wymagałyby korelacji z logami uwierzytelniania, audytem skrzynki pocztowej oraz informacjami o sesjach użytkownika.

## 6. Wskaźniki IOC

### Wskaźniki z symulacji

| Wskaźnik | Wartość | Uwagi |
|---|---|---|
| Sender | security@micros0ft-login.example | Fikcyjny adres |
| Reply-To | verify-account@outlook.example | Fikcyjny adres |
| Domain | micros0ft-login.example | Fikcyjna domena |
| URL | hxxps://micros0ft-login.example/verify | Fikcyjny, zdefangowany URL |
| Source IP | 185.XX.XX.74 | Fikcyjny adres z symulacji |
| Authentication | SPF Fail / DKIM None / DMARC Fail | Wyniki symulowane |
| Mail rule | External forwarding rule | Zdarzenie symulowane |

### Dane z publicznej strony testowej

| Wskaźnik | Wartość | Uwagi |
|---|---|---|
| Test URL | http://testsafebrowsing.appspot.com/s/phishing.html | Publiczna strona testowa |
| Final URL | https://testsafebrowsing.appspot.com/s/phishing.html | Końcowy adres |
| Domain | testsafebrowsing.appspot.com | Domena strony testowej |
| VirusTotal | 10/93 | Wynik widoczny podczas analizy |
| Serving IP | 142.250.114.153 | Adres serwera, nie potwierdzony IOC |

**Uwaga:** Wskaźniki z symulacji nie są rzeczywistymi IOC. Dane strony testowej nie powinny być łączone z fikcyjną domeną z wiadomości.

## 7. Oś czasu incydentu

Poniższa oś czasu jest fikcyjnym scenariuszem szkoleniowym. Godziny nie pochodzą z rzeczywistych logów.

| Godzina | Zdarzenie |
|---|---|
| 09:00 | Wiadomość phishingowa wysłana do pięciu pracowników |
| 09:05 | Jeden z pracowników zgłasza podejrzaną wiadomość |
| 09:12 | Pracownik C klika link i podaje hasło |
| 09:15 | Udane logowanie z nieznanego adresu IP |
| 09:18 | Utworzenie zewnętrznej reguły przekazywania poczty |
| 09:20 | SOC zabezpiecza dostępne dowody i rozpoczyna reakcję |
| 09:25 | Eskalacja incydentu do SOC L2 |

**Kluczowy moment:** Udane logowanie o 09:15 z nieznanego adresu IP jest istotnym punktem wymagającym dalszej analizy. Samo w sobie nie dowodzi przejęcia konta, ale w połączeniu z podaniem danych logowania i utworzeniem zewnętrznej reguły przekazywania poczty znacząco zwiększa podejrzenie kompromitacji.

## 8. Działania reagowania na incydent

### Priorytetowe działania

1. Zabezpieczenie dostępnych dowodów: wiadomości, nagłówków, logów i zrzutów ekranu.
2. Natychmiastowa zmiana hasła użytkownika.
3. Unieważnienie aktywnych sesji i tokenów.
4. Weryfikacja konfiguracji MFA.
5. Sprawdzenie i usunięcie nieautoryzowanych reguł przekazywania poczty.
6. Analiza historii logowań i adresów IP.
7. Sprawdzenie aktywności skrzynki pocztowej.
8. Eskalacja do SOC L2 / zespołu Incident Response.

Zabezpieczanie dowodów nie powinno niepotrzebnie opóźniać pilnego ograniczenia dostępu do potencjalnie przejętego konta. Dokumentowanie i containment powinny być prowadzone równolegle, jeśli to możliwe.

## 9. Ocena SOC L1

Na podstawie scenariusza incydent należy sklasyfikować jako:

**Podejrzenie phishingu z potencjalnym przejęciem konta użytkownika.**

Najważniejsze przesłanki:
- Podejrzana domena i adres nadawcy.
- Rozbieżność między From i Reply-To.
- Presja czasu w treści wiadomości.
- Symulowane niepowodzenie SPF i DMARC oraz brak DKIM.
- Podanie danych logowania przez jednego z pracowników.
- Udane logowanie z nieznanego adresu IP.
- Utworzenie zewnętrznej reguły przekazywania wiadomości.

**Decyzja SOC L1:** Zabezpieczenie dostępnych dowodów, rozpoczęcie pilnych działań ograniczających ryzyko oraz eskalacja do SOC L2.

## 10. Ograniczenia ćwiczenia

Ćwiczenie miało charakter edukacyjny i nie stanowi analizy rzeczywistego incydentu.

- Wiadomość e-mail i jej nagłówki były fikcyjne.
- Wyniki SPF, DKIM i DMARC były symulowane.
- Domena `.example` i adres IP `185.XX.XX.74` były elementami scenariusza.
- Oś czasu i zachowania pracowników zostały zasymulowane.
- VirusTotal wykorzystano do sprawdzenia publicznej strony testowej Google Safe Browsing.
- Nie analizowano rzeczywistych logów platformy pocztowej ani logów uwierzytelniania.
- Nie przeprowadzono analizy załączników.

Wynik VirusTotal dotyczy wyłącznie wskazanej strony testowej i nie stanowi dowodu powiązania jej z fikcyjną wiadomością.

## 11. Wnioski i zdobyte umiejętności

Podczas ćwiczenia przeprowadzono symulowaną analizę phishingu z perspektywy SOC L1.

Zdobyte i przećwiczone umiejętności:
- Identyfikacja typosquattingu i podejrzanych domen.
- Analiza pól From i Reply-To.
- Interpretacja wyników SPF, DKIM i DMARC.
- Weryfikacja adresów URL w VirusTotal.
- Analiza przekierowań i żądań sieciowych.
- Rozróżnianie rzeczywistych danych z narzędzia od fikcyjnych danych scenariusza.
- Przygotowanie osi czasu incydentu.
- Ocena ryzyka przejęcia konta.
- Dobór działań containment i eskalacji.
- Dokumentowanie ustaleń w formie raportu SOC.

**Najważniejsza lekcja:** Pojedynczy alert lub wskaźnik nie przesądza o incydencie. Analityk SOC powinien korelować dostępne dane, oddzielać fakty od hipotez i jasno dokumentować ograniczenia analizy.
