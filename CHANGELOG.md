# Istoricul actualizărilor

## v1.1 (planificat)

- **Corectivă · Anularea arhivării.** Mutarea în arhivă se salvează în SQLite numai după confirmare. La anulare, sarcina rămâne finalizată în lista curentă, inclusiv după repornire. Urmărire: [issue #5](https://github.com/nbucatar-png/lista-de-sarcini-zilnice-lp07/issues/5).
- **Perfectivă · Filtrarea listei.** Adăugăm opțiunile „Toate”, „Active” și „Finalizate” pentru lista curentă. Dacă nicio sarcină nu corespunde, afișăm un mesaj. Vezi [issue #2](https://github.com/nbucatar-png/lista-de-sarcini-zilnice-lp07/issues/2).
- **Preventivă · Copia de siguranță.** Înainte de actualizare, salvăm o copie datată a bazei SQLite și verificăm restaurarea într-un director de test.
