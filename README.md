# Strażnik GibCorda

Co 10 minut z serwerów GitHuba (spoza naszej sieci) sprawdza, czy działa https://gibcord.pl:
strona i API, panel, przekaźnik rozmów (TURN po TLS na porcie 5349) oraz ważność certyfikatu.

Gdy coś nie działa przez 3 próby z rzędu, otwiera zgłoszenie (issue) „GibCord nie działa” — właściciel dostaje
powiadomienie. Gdy wszystko wróci do normy, zgłoszenie zamyka się samo.
