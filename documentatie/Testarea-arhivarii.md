# Verificarea arhivării unei sarcini

Aceste scenarii descriu rezultatele așteptate pentru cerința F3 din LC3. Se folosesc la verificarea modelului și, după implementare, la testarea aplicației.

| Caz | Stare inițială | Pași | Rezultat așteptat |
| --- | --- | --- | --- |
| Confirmare | Sarcină finalizată | Selectează sarcina, apasă „Arhivează” și confirmă. | Starea devine „arhivată”. Sarcina dispare din lista curentă și apare în arhivă. |
| Anulare | Sarcină finalizată | Selectează sarcina, apasă „Arhivează” și anulează. | Sarcina rămâne finalizată în lista curentă. Arhiva rămâne neschimbată. |
| Stare nepermisă | Sarcină activă | Selectează sarcina și încearcă să o arhivezi. | Aplicația semnalează că sarcina trebuie finalizată. Sarcina rămâne activă. |

După fiecare scenariu, redeschide aplicația și verifică dacă starea păstrată local corespunde rezultatului așteptat.
