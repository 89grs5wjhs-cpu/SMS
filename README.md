# SMS — strona pośrednia panelu zaleceń

Otwiera aplikację Wiadomości z numerem i treścią SMS-a. Korzysta z niej przycisk **SMS** w panelu zaleceń po plastyce powiek, bo aplikacja Claude nie otwiera linków `sms:` bezpośrednio, a zwykłe linki `https` tak.

- Numer i treść przychodzą wyłącznie w części adresu po znaku `#`. Ta część nigdy nie jest wysyłana na serwer, a strona od razu usuwa ją z paska adresu.
- Strona niczego nie zapisuje, nie ma statystyk i nie ładuje żadnych zewnętrznych plików.
- Na iPhonie używa formatu `sms:+48…&body=…`, na Androidzie `sms:+48…?body=…`.

Adres: https://89grs5wjhs-cpu.github.io/SMS/
