# PEP-DEX – Weg zur Produktionsreife

Stand: 22.12.2026, auf Basis von Satchel 1.1.0. **Vor Abschluss dieser Liste ist PEP-DEX nur für kleine Beträge gedacht.**

Technik (Engine, Coins, Wallet, Marktplatz) kommt unverändert aus Satchel und wird dort und hier automatisch getestet (`ci.yml`), auch mit echten Pepecoin- und Dogecoin-Nodes.

## Offen – braucht David oder Dritte

1. **Electrum-Server:** Für PEP gibt es zwei öffentliche Server, und beide müssen erreichbar sein. Ein dritter, eigener Server wäre gut. Neue Server gehören in Satchel (`coins/pep/coin.toml`), damit alle dieselbe Liste haben.
2. **Erprobung mit echten Installationen:** Swaps PEP↔LTC, PEP↔BTC, PEP↔DOGE mit kleinen Beträgen, jeweils Erfolg und Rückerstattung, auch mit geschlossenem Programm und Neustart.
3. **Externe Sicherheitsprüfung.**
4. **Rechtliche Prüfung** (MiCA, Geldwäsche-Regeln).
5. **Bildrechte** am Zauberer-Pepe klären.
6. **Übersetzungen** in `brands/pepdex/wording/` gegenlesen lassen.
7. **Erster Release:** Versions-Tag setzen → `release.yml` erstellt einen Entwurf → prüfen → veröffentlichen.
8. Optional: Code-Signatur (Windows, macOS).

## Bekannte Einschränkungen

- PEP und DOGE laufen nur über Electrum-Server, nicht über eine eigene Node.
- PEP und DOGE haben kein Taproot, daher nur klassische HTLC-Swaps.
- PEP-DEX-Versionen vor 1.1 können PEP und DOGE nicht mit Version 1.1 oder Satchel tauschen. Alle Teilnehmer brauchen 1.1 oder neuer.
