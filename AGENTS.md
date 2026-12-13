# WLB — ustalenia
- Finał 2026: 13 grudnia, hala. Alerty na grupę Telegram (nie prywatny czat): rekordy WLB i ich wyrównania dla dystansu/płci/wieku, wyłącznie hala; bez życiówek i najlepszych wyników sezonu.
- Po zakończeniu wszystkich serii konkurencji: pierwsza szóstka klasyfikacji całego cyklu per dystans/płeć/rocznik (min. 7 startów, 7 najlepszych rund); korekty wyników aktualizują alerty.
- Monitor: VM aplikacja 192.168.0.207, konto przemo, /home/przemo/opt/wlb-monitor; usługa/timer użytkownika wlb-monitor. SSH: ~/.ssh/wlb_monitor_ed25519. Konfiguracja prywatna ~/.config/wlb-monitor/config.json, nigdy w Git.
- Status wdrożenia i instrukcje: README.md. Nie ogłaszaj gotowości powiadomień bez testu dostarczenia na docelowy czat.
- Telegram: @WLB_2026_2027_bot, grupa WLB. 16.11.2026 API potwierdziło dostarczenie testu; timer włączony na 13.12.2026 o 08:00 Europe/Warsaw.
- Wyniki imienne: tylko sezon 2026. Sezony 2024–2025 usunięte 27.11.2026 z danych i historii repozytorium; rekordy z wszystkich sezonów pozostają. Sezon 2026 usunąć 90 dni po ogłoszeniu klasyfikacji końcowej.
- 13.12.2026: cron GitHub Actions `*/5` w dniu finału nie odpalił ani razu – strona stała na 9 rundach. Na dzień finału nie polegaj na schedule; uruchamiaj `gh workflow run update.yml` (ręcznie lub timerem systemd na VM).
