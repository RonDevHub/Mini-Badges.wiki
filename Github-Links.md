> **⚠️ Hinweis:**
> Dieser Download enthält **keine** Icons. Lege deine SVGs (mit `fill="currentColor"`) in `icons/` ab, z.B. `icons/star.svg`. Dann `/star/` nutzen.

 Function of dynamic Github links

- [URL Aufbau](#url-structure)
- [URL input](#url-input)
- [Metrics](#metrics)

## URL structure
`/github/{owner}/{repo}/{metric}/{style}/{icon}-{iconColor}/{lag}/{backgroundColorMessage}-{textColorMessage}/{backgroundLabelColor}-{textColorLabel}`

| Beispiel | Ausgabe |
| --- | --- |
|`/github/{owner}/{repo}/forks/flat/codefork-white/de/green-black/146eb4-white` | <img src="https://mini-badges.rondevhub.de/icon/codefork-white/1k-green-black/flat/Forks-146eb4-white"> |
##  URL input
| URL input                | Badge output    |  Beispiel URL | Ausgabe |
| :-----------             | :------------   | :----------- | :----------- |
| Star (asterisk) `*`      | Placeholder Default Value| `/github/{owner}/{repo}/forks/flat/codefork-white/*/green-black/*-white` | <img src="https://mini-badges.rondevhub.de/icon/codefork-white/1k-green-black/flat/Forks-*-white"> |
## Metrics
| Metrics | Output | Ausgabe<br><small>(Ausgaben der Badge sind nicht real<br>und dienen nur zur Vorschau)</small>|
| :-------: | :------- | :--------: |
| `stars` | Anzahl der Sterne eines Repros | <img src="https://mini-badges.rondevhub.de/icon/*/28/flat/Stars">|
| `stars_all` | Anzahl aller Sterne aller öffentlichen Repos | <img src="https://mini-badges.rondevhub.de/icon/*/603/flat/Stars_(All)">|
| `license` | Anzeige der Lizenz des Repos | <img src="https://mini-badges.rondevhub.de/icon/*/MIT/flat/License">|
| `forks` | Anzeige der Forks des Repos | <img src="https://mini-badges.rondevhub.de/icon/*/6/flat/Forks">|
| `forks_all` | Anzeige aller Forks des Benutzers | <img src="https://mini-badges.rondevhub.de/icon/*/256/flat/Forks_(All)">|
| `downloads` | Anzeige der Downloads des Respos | <img src="https://mini-badges.rondevhub.de/icon/*/698/flat/Downloads">|
| `downloads_all` | Anzeige aller Downloads aller öffentlichen Respos | <img src="https://mini-badges.rondevhub.de/icon/*/2.4k/flat/Downloads_(All)">|
| `issues` | Anzeige der Issues eines Repos | <img src="https://mini-badges.rondevhub.de/icon/*/2.4k/flat/Issues">|
| `issues_all` | Anzeige aller Issues aller öffentlichen Respos | <img src="https://mini-badges.rondevhub.de/icon/*/2.4k/flat/Issues_(All)">|
| `top_language` | Anzeige der Top Sprache eines Repos | <img src="https://mini-badges.rondevhub.de/icon/*/PHP/flat/Top_language">|
| `top_language_count-2` | Anzeige der Top Sprachen des Respos<br>mit `-2` Top 2 Sprachen usw.<br>Standard `top_language_count` eine Sprache| <img src="https://mini-badges.rondevhub.de/icon/*/PHP_94_HTML_6/flat/Top_languages">|
| `top_languages_all-2` | Anzeige der Top Sprachen aller öffentlicher Repos<br>mit `-2` Top 2 Sprachen usw.<br>ohne `-` Standardwert 1 | <img src="https://mini-badges.rondevhub.de/icon/*/PHP_94_HTML_6/flat/Top_languages_(All)">|
| `created_at` | Datum der Erstellung des Resos | <img src="https://mini-badges.rondevhub.de/icon/*/2024--08--25/flat/Created">|
| `size` | Datum der Erstellung des Resos | <img src="https://mini-badges.rondevhub.de/icon/*/154_kb/flat/Size">|
| `size_all` | Datum der Erstellung des Resos | <img src="https://mini-badges.rondevhub.de/icon/*/4.5k_kb/flat/Size_(All)">|
| `pushed_at` | Letzter Push des Resos | <img src="https://mini-badges.rondevhub.de/icon/*/2025--07--13/flat/Last_push">|
| `pushed_at-info` | Letzter Push des Resos & Zeilen hinzugefügt, Zeilen gelöscht | <img src="https://mini-badges.rondevhub.de/icon/*/2024--08--25_+1_--1/flat/Last_push_info">|
| `pushed` | Anzahl der Pushs des Repos | <img src="https://mini-badges.rondevhub.de/icon/*/20/flat/Pushed">|
| `pushed_all` | Anzahl der Pushs aller öffentlicher Repos | <img src="https://mini-badges.rondevhub.de/icon/*/90/flat/Pushed_(All)">|
| `pushed_at_all` | Datum des letzten Pushs aller öffentlicher Repos | <img src="https://mini-badges.rondevhub.de/icon/*/2025--09--01/flat/Last_push_(All)">|
| `pushed_at_all-info` | Letzter Push aller öffentlicher Repos, mit Datum und Angaben zu hinzugefügten und gelöschten Zeilen | <img src="https://mini-badges.rondevhub.de/icon/*/2025--09--01_+1_--1/flat/Last_push_info_(All)">|




