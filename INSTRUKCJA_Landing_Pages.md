# 🎨 INSTRUKCJA: JAK UŻYĆ LANDING PAGES

## 🎉 Masz 2 gotowe landing pages!

### ✅ Landing Page B2C (klienci indywidualni)
📄 `Landing_Page_B2C_Certyfikaty.html`

### ✅ Landing Page B2B (firmy)
📄 `Landing_Page_B2B_Firmy.html`

---

## 📋 CO ZAWIERAJĄ:

### **Landing Page B2C:**
- ✅ Hero section z CTA
- ✅ Jak to działa? (3 kroki)
- ✅ 5 USPs (dlaczego MWAT)
- ✅ 6 certyfikatów z cenami i przyciskami zamówienia
- ✅ 3 testimoniale (opinie klientów)
- ✅ FAQ (6 pytań i odpowiedzi)
- ✅ Formularz zamówienia (kompletny)
- ✅ Footer z kontaktem
- ✅ **Responsive design** (działa na telefonach!)
- ✅ **Twoje dane kontaktowe już wpisane**

### **Landing Page B2B:**
- ✅ Hero section dla firm
- ✅ Dla kogo? (targetowanie)
- ✅ 4 problemy vs rozwiązania
- ✅ Jak to działa dla firm (5 kroków)
- ✅ Nasze usługi (szkolenia + formy + ceny grupowe)
- ✅ **Case Study** (firma BauPro - konkretne liczby!)
- ✅ 7 USPs dla firm
- ✅ Formularz B2B (szczegółowy)
- ✅ Pilny kontakt (dla urgent cases)
- ✅ Footer
- ✅ **Responsive design**
- ✅ **Twoje dane kontaktowe już wpisane**

---

## 🚀 OPCJA 1: WRZUĆ NA SYSTEME.IO (NAJPROŚCIEJ)

### Krok 1: Załóż konto
1. Idź na **systeme.io**
2. Załóż darmowe konto (14 dni trial)
3. Zaloguj się

### Krok 2: Stwórz nowy funnel
1. W panelu kliknij **"Funnels"** → **"Create"**
2. Wybierz **"Blank funnel"**
3. Nazwij go np. "Landing B2C Certyfikaty"

### Krok 3: Dodaj stronę
1. Kliknij **"Add a step"** → **"Sales page"**
2. Wybierz **"Blank page"**
3. W edytorze kliknij **"<> HTML"** (w lewym dolnym rogu)
4. **Skopiuj CAŁY kod** z pliku `Landing_Page_B2C_Certyfikaty.html`
5. **Wklej** do editora HTML w Systeme.io
6. Kliknij **"Save"**

### Krok 4: Podłącz formularz
1. W kodzie HTML znajdź `<form action="#"` (około linii 700)
2. Zmień `action="#"` na URL webhook Systeme.io:
   - W Systeme.io: **Settings** → **Webhooks** → **Create webhook**
   - Skopiuj URL
   - Wklej do `action="TU_WKLEJ_WEBHOOK"`

3. Albo prostsze rozwiązanie:
   - W Systeme.io stwórz zwykły formularz
   - Skopiuj jego kod
   - Zastąp formularz w HTML kodem z Systeme.io

### Krok 5: Opublikuj!
1. Kliknij **"Publish"**
2. Skopiuj link do strony
3. **GOTOWE!** Możesz teraz wysyłać ludzi na ten link!

---

## 🚀 OPCJA 2: WRZUĆ NA WŁASNĄ DOMENĘ

### Jeśli masz hosting (np. home.pl, nazwa.pl):

1. **Zaloguj się do panelu hostingu**
2. **Wejdź w File Manager** (lub FTP)
3. **Stwórz folder** np. `/public_html/certyfikaty/`
4. **Wgraj plik HTML**:
   - B2C → nazwa pliku: `index.html`
   - B2B → folder `/public_html/firmy/` → `index.html`
5. **Otwórz w przeglądarce**:
   - B2C: `www.partner-mwat.pl/certyfikaty/`
   - B2B: `www.partner-mwat.pl/firmy/`

### Formularz na własnej domenie:
- **Opcja A:** Użyj **Formspree.io** (darmowy do 50 formularzy/msc)
  - Zarejestruj się na formspree.io
  - Stwórz nowy formularz
  - Skopiuj URL endpoint
  - W HTML zmień `action="#"` na `action="FORMSPREE_URL"`
  
- **Opcja B:** Użyj **Google Forms**
  - Stwórz formularz w Google Forms
  - Przekieruj ludzi na Google Forms zamiast formularza HTML

- **Opcja C:** Użyj **Zapier**
  - Stwórz Zap: Webhook → Google Sheets/Email/Systeme.io
  - URL webhook wklej do `action=`

---

## 🚀 OPCJA 3: UŻYJ GOOGLE SITES (DARMOWE!)

1. Idź na **sites.google.com**
2. Kliknij **"Blank"** (pusta strona)
3. Kliknij **"Insert"** → **"Embed"**
4. Wklej **cały kod HTML**
5. Kliknij **"Publish"**
6. Wybierz adres: `certyfikaty-mwat.sites.google.com`
7. **GOTOWE!**

**UWAGA:** Google Sites ma ograniczenia dla formularzy - lepiej użyć Google Forms zamiast HTML form.

---

## 📝 CO ZROBIĆ PRZED PUBLIKACJĄ:

### ✅ Checklist:
- [ ] **Sprawdź kontakty** - czy wszędzie jest +48 510 517 273
- [ ] **Sprawdź email** - czy wszędzie jest kontakt@partner-mwat.pl
- [ ] **Sprawdź domenę** - czy wszędzie jest www.partner-mwat.pl
- [ ] **Podłącz formularz** do systemu (Systeme.io, Zapier, Formspree)
- [ ] **Przetestuj formularz** - wyślij testowe zgłoszenie
- [ ] **Otwórz na telefonie** - czy wygląda dobrze?
- [ ] **Sprawdź wszystkie linki** - czy działają?

---

## 🎨 JAK EDYTOWAĆ KOLORY / TEKST?

### Zmiana kolorów:
W pliku HTML znajdź sekcję `:root` (około linii 20):
```css
:root {
    --primary-red: #D32F2F;    /* Zmień na swój kolor */
    --dark-gray: #424242;
    --success-green: #4CAF50;
}
```

### Zmiana tekstu:
- Otwórz plik HTML w **Notatniku** (Windows) lub **TextEdit** (Mac)
- Użyj **Ctrl+F** (Cmd+F na Mac) żeby znaleźć tekst
- Zmień co chcesz
- Zapisz plik

---

## 🔗 JAK PODŁĄCZYĆ DO POSTÓW NA FACEBOOK?

W postach zamiast `[Link]` wstaw:
- B2C: `www.partner-mwat.pl/certyfikaty/`
- B2B: `www.partner-mwat.pl/firmy/`

Lub jeśli używasz Systeme.io:
- B2C: `twoja-domena.systeme.io/certyfikaty`
- B2B: `twoja-domena.systeme.io/firmy`

---

## 📊 JAK ŚLEDZIĆ STATYSTYKI?

### Google Analytics (darmowe):
1. Załóż konto na **analytics.google.com**
2. Stwórz właściwość dla swojej strony
3. Skopiuj kod śledzący (tracking code)
4. Wklej go w HTML **przed zamykającym `</head>`** (około linii 600)

### W Systeme.io:
- Statystyki wbudowane! Zobacz w **Dashboard** → **Funnels** → **Stats**

---

## 💡 WSKAZÓWKI:

### 1. **Najpierw wrzuć na Systeme.io**
   - Najszybsze
   - Masz od razu hosting
   - Formularze działają out-of-the-box
   
### 2. **Potem podepnij własną domenę** (opcjonalnie)
   - W Systeme.io: Settings → Domain → Add custom domain
   - Wpisz: `certyfikaty.partner-mwat.pl`
   - Dodaj DNS record u swojego dostawcy domeny

### 3. **Testuj na telefonie!**
   - Wyślij sobie link SMS-em
   - Otwórz na telefonie
   - Sprawdź czy wszystko działa

---

## 🚨 NAJCZĘSTSZE PROBLEMY:

### Problem: "Formularz nie działa"
**Rozwiązanie:** Najprawdopodobniej nie podłączyłeś formularza do systemu. Zobacz sekcję "Podłącz formularz" wyżej.

### Problem: "Strona wygląda źle na telefonie"
**Rozwiązanie:** Upewnij się, że skopiowałeś CAŁY kod HTML. Jeśli brakuje CSS, strona nie będzie responsywna.

### Problem: "Kolory się nie zmieniają"
**Rozwiązanie:** Edytuj zmienne CSS w sekcji `:root`, nie poszczególne elementy.

---

## 🎉 GOTOWE!

Masz teraz:
- ✅ 2 profesjonalne landing pages (B2C + B2B)
- ✅ Responsywne (działają na telefonach)
- ✅ Gotowe do wrzucenia na Systeme.io lub własną stronę
- ✅ Z formularzami (tylko podłącz do systemu)
- ✅ Z Twoimi danymi kontaktowymi

**Czas wdrożenia: 30-60 minut**

**Budżet:** 0-110 PLN/msc (w zależności od opcji)

---

Powodzenia! 🚀

*Masz pytania? Zobacz sekcję FAQ w głównym PODSUMOWANIU lub napisz do mnie!*
