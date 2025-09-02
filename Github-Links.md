# 🔄 Dynamic GitHub Badges

Dynamic badges fetch **live data from GitHub** and display it as a badge.  
They support metrics like stars ⭐, forks 🍴, downloads ⬇️, commits 📊, and more.

> **⚠️ Note**  
> This package does **not** include icons.  
> Place your own SVGs (with `fill="currentColor"`) in `icons/`, e.g. `icons/star.svg`.  
> Then reference them with `/star/`.

---

## 📑 Table of Contents

- [URL Structure](#url-structure)
- [URL Input](#url-input)
- [Metrics](#metrics)

---

## 🔹 URL Structure
`/github/{owner}/{repo}/{metric}/{style}/{icon}-{iconColor}/{lang}/{backgroundColorMessage}-{textColorMessage}/{backgroundLabelColor}-{textColorLabel}`

| Example URL | Rendered Badge |
| ----------- | -------------- |
| `/github/{owner}/{repo}/forks/flat/codefork-white/de/green-black/146eb4-white` | <img src="https://mini-badges.rondevhub.de/icon/codefork-white/1k-green-black/flat/Forks-146eb4-white" alt="GitHub Forks Example" title="Forks Example"> |

---

## 🔹 URL Input

You can use special placeholders for flexibility:

| Input | Output | Example URL | Badge |
| ----- | ------ | ----------- | ----- |
| Star (asterisk) `*` | Placeholder for default value | `/github/{owner}/{repo}/forks/flat/codefork-white/*/green-black/*-white` | <img src="https://mini-badges.rondevhub.de/icon/codefork-white/1k-green-black/flat/Forks-*-white" alt="Forks Default Placeholder" title="Forks Default"> |

---

## 📊 Metrics

> ⚠️ The following previews are **demo outputs** only.  
> Real values are generated dynamically from GitHub.

| Metric | Description | Example Badge |
| ------ | ----------- | -------------- |
| `stars` | Number of stars of the repo (`-all` = all public repos) | <br>![Stars](https://mini-badges.rondevhub.de/icon/*/28/flat/Stars "Stars")<br>![Stars All](https://mini-badges.rondevhub.de/icon/*/603/flat/Stars_(All) "Stars All") |
| `license` | License of the repository | <img src="https://mini-badges.rondevhub.de/icon/*/MIT/flat/License" alt="License MIT" title="MIT License"> |
| `forks` | Number of forks (`-all` = all repos) | <br>![Forks](https://mini-badges.rondevhub.de/icon/*/6/flat/Forks "Forks Repo")<br>![Forks All](https://mini-badges.rondevhub.de/icon/*/256/flat/Forks_(All) "Forks All") |
| `downloads` | Number of downloads (`-latest` latest release, `-all` across all repos) | <br>![Downloads](https://mini-badges.rondevhub.de/icon/*/698/flat/Downloads "Downloads")<br>![Downloads Latest](https://mini-badges.rondevhub.de/icon/*/254/flat/Downloads_Latest_Release "Downloads Latest Release")<br>![Downloads All](https://mini-badges.rondevhub.de/icon/*/2.4k/flat/Downloads_(All) "Downloads All") |
| `issues` | Issues of a repo | <img src="https://mini-badges.rondevhub.de/icon/*/2.4k/flat/Issues" alt="Issues Repo" title="Issues"> |
| `issues_all` | Issues across all repos | <img src="https://mini-badges.rondevhub.de/icon/*/2.4k/flat/Issues_(All)" alt="Issues All" title="All Issues"> |
| `top_language` | Main language of the repo | <img src="https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/top_language" alt="Top Language PHP" title="Top Language"> |
| `top_language_count-2` | Top 2 languages of the repo (default = 1) | <img src="https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/top_language_count-2" alt="Top 2 Languages" title="Top Languages"> |
| `top_languages_all-2` | Top 2 languages across all repos (default = 1) | <img src="https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/top_languages_all-2" alt="Top Languages All" title="Top Languages All"> |
| `created_at` | Repo creation date | <img src="https://mini-badges.rondevhub.de/icon/*/2024--08--25/flat/Created" alt="Repo Created Date" title="Repo Created"> |
| `size` | Repo size in KB | <img src="https://mini-badges.rondevhub.de/icon/*/154_kb/flat/Size" alt="Repo Size" title="Repo Size"> |
| `size_all` | Total repo sizes (all repos) | <img src="https://mini-badges.rondevhub.de/icon/*/4.5k_kb/flat/Size_(All)" alt="Repo Size All" title="Size All"> |
| `pushed_at` | Last push date | <img src="https://mini-badges.rondevhub.de/icon/*/2025--07--13/flat/Last_push" alt="Last Push Date" title="Last Push"> |
| `pushed_at-info` | Last push + lines added/deleted | <img src="https://mini-badges.rondevhub.de/icon/*/2024--08--25_+1_--1/flat/Last_push_info" alt="Last Push Info" title="Push Info"> |
| `pushed` | Push count | <img src="https://mini-badges.rondevhub.de/icon/*/20/flat/Pushed" alt="Pushed Count" title="Pushes"> |
| `pushed_all` | Push count across all repos | <img src="https://mini-badges.rondevhub.de/icon/*/90/flat/Pushed_(All)" alt="Pushes All" title="All Pushes"> |
| `pushed_at_all` | Last push across all repos | <img src="https://mini-badges.rondevhub.de/icon/*/2025--09--01/flat/Last_push_(All)" alt="Last Push All" title="Last Push All"> |
| `last_commit` | Last commit date | ![Last Commit](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/last_commit "Latest Commit") |
| `commits` | Commit count of repo | ![Commits Repo](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/commits "Commits Repo") |
| `commits_all` | Commit count across all repos | ![Commits All](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/commits_all "Commits All") |
| `commits_stat` | Commit stats (`-week`, `-month`, `-year`, `-all`) | ![Commits Stat](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/commits_stat-week "Commit Stats All") |
| `pushes_stat` | Push stats (`-week`, `-month`, `-year`, `-all`) | ![Push Stats](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/pushes_stat-week "Push Stats All") |
| `lines` | Lines of code (`-added`, `-deleted`) | ![Lines](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/lines "Lines All") |
| `milestones` | Repo milestones (`-open`, `-closed`, `-all`) | ![Milestones](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/milestones-all "Milestones All") |
| `release` | Latest release | ![Latest Release](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/release "Latest Release") |
| `releases` | Release count | ![Releases](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/releases "Releases") |
| `watchers` | Repo watchers | ![Watchers](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/watchers "Watchers") |
| `watchers_all` | Watchers across all repos | ![Watchers All](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/watchers_all "Watchers All") |
| `repos_count` | Public repos count | ![Repos Count](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/repos_count "Repos Count") |
| `prs` | Pull requests (`-all`, `-merged`, `-mergedall`) | ![PRs](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/prs-merged "PRs Merged") |
| `successrate` | PR merge success rate (`-all` for all repos) | ![Success Rate](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/successrate-all "Success Rate All") |
| `subscribers` | Subscribers (`-all` for all repos) | ![Subscribers](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/subscribers-all "Subscribers All") |
| `branches` | Branch count (`-all` for all repos) | ![Branches](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/branches-all "Branches All") |
| `files` | Files count (`-all` for all repos) | ![Files](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/files-all "Files All") |
| `projects` | Projects count (`-all` for all repos) | ![Projects](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/projects-all "Projects All") |
| `tags` | Tags count (`-all` for all repos) | ![Tags](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/tags-all "Tags All") |
| `follower` | Followers (`-name` last follower name) | ![Followers](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/follower-name "Last Follower Name") |
| `following` | Following (`-name` last following) | ![Following](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/following-name "Last Following Name") |
| `checkversion@` | Check if given version is up-to-date | ![Version Check](https://mini-badges.rondevhub.de/icon/*/✅/flat/Version_Check "Version OK") |
| `gists` | Gists stats (`-date`, `-forks`, `-list1`, `-listall`) | ![Gists](https://mini-badges.rondevhub.de/static/Gists/66 "All Gists") |

---

✨ With these dynamic GitHub badges, you can **visualize real-time GitHub repository statistics** directly in your README files.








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
| :-------: | :------- | :-------- |
| `stars` | Anzahl der Sterne eines/aller Repros<br>Standard des angegebenen Repos<br>`-all` aller öffentlicher Repos | <br>![Stars](https://mini-badges.rondevhub.de/icon/*/28/flat/Stars "Stars")<br>![Stars All](https://mini-badges.rondevhub.de/icon/*/603/flat/Stars_(All) "Stars All") |
| `license` | Anzeige der Lizenz des Repos | <img src="https://mini-badges.rondevhub.de/icon/*/MIT/flat/License">|
| `forks` | Anzeige der Forks eines/aller Repos<br>Standard des angegebenen Repos<br>`-all` aller öffentlichen Repos | <br>![Forks](https://mini-badges.rondevhub.de/icon/*/6/flat/Forks "Forks")<br>![Forks All](https://mini-badges.rondevhub.de/icon/*/256/flat/Forks_(All) "Forks All") |
| `downloads` | Anzeige der Downloads des/aller Respos<br>Standard, Anzahl aller Downloads des Repos<br>`-latest` Anzahl Downloads des aktuellsten Releases<br>`-all` Alle Downloads der öffentlichen Repos | <br>![Downloads](https://mini-badges.rondevhub.de/icon/*/698/flat/Downloads "Downloads")<br>![Downloads Latest](https://mini-badges.rondevhub.de/icon/*/254/flat/Downloads_Latest_Release "Downloads Latest")<br>![Downloads All](https://mini-badges.rondevhub.de/icon/*/2.4k/flat/Downloads_(All) "Downloads All") |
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
| `pushed_at_all-info` | Letzter Push aller öffentlicher Repos,<br>mit Datum und Angaben zu hinzugefügten und gelöschten Zeilen | ![Latest Push Info](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/pushed_at_all-info "Latest Push Info")|
| `last_commit` | Datum des letzten Commits des Repos | ![Latest Commit](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/last_commit "Latest Commit")|
| `commits` | Anzahl der Commits des Repos | ![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/commits "Commits Repo")|
| `commits_all` | Anzahl aller Commits der öffentlichen Repos | ![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/commits_all "Commits All")|
| `commits_stat` | Commits Statistik Anzahl:<br>ohne`-` Standart täglich<br>`-week` wöchentlich<br>`-month` monatlich<br>`-year` jährlich<br>`-all` Gesamtstatistik | <br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/commits_stat "Commits All")<br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/commits_stat-week "Commits All")<br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/commits_stat-month "Commits All")<br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/commits_stat-year "Commits All")<br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/commits_stat-all "Commits All")|
| `pushes_stat` | Pushes Statistik Anzahl:<br>ohne`-` Standart täglich<br>`-week` wöchentlich<br>`-month` monatlich<br>`-year` jährlich<br>`-all` Gesamtstatistik | <br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/pushes_stat "Commits All")<br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/pushes_stat-week "Commits All")<br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/pushes_stat-month "Commits All")<br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/pushes_stat-year "Commits All")<br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/pushes_stat-all "Commits All")|
| `lines` | Anzahl der Zeilen eines Repos:<br>ohne`-` Standart Alle<br>`-added` hinzugefügte<br>`-deleted` gelöschte| <br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/lines "Commits All")<br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/lines-added "Commits All")<br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/lines-deleted "Commits All")|
| `milestones` | Anzahl der Meilensteine eines/aller Repos:<br>ohne`-` Standart alle des Repos<br>`-open` alle offenen Meilensteine des Repos<br>`-closed` alle geschlossenen Meilensteine des Repos<br>`-all` alle Meilensteine der öffentlichen Repos<br>`-allopen` alle offenen der öffentlichen Repos<br>`-allclosed`alle geschlossenen Meilensteine eines Repos| <br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/milestones "Commits All")<br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/milestones-open "Commits All")<br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/milestones-closed "Commits All")<br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/milestones-all "Commits All")<br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/milestones-allopen "Commits All")<br>![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/milestones-closed "Commits All")|
| `release` | Ausgabe des letzten Releases des Repos | ![Latest Release](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/release "Latest Release")|
| `releases` | Anzahl der Releases des Repos | ![Releases](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/releases "Releases")|
| `releases_all` | Anzah der Releases der öffentlichen Repos | ![Releases](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/releases_all "Releases")|
| `watchers` | Anzahl der Watchers des Repos | ![Watchers](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/watchers "Watchers")|
| `watchers_all` | Anzahl der Watchers aller öffentlichen Repos | ![Watchers All](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/watchers_all "Watchers All")|
| `repos_count` | Anzahl der öffentlichen Repos | ![Watchers All](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/repos_count "Watchers All")|
| `prs`| Anzahl der Pull Requests:<br>ohne `-` Anzahl des Repos<br> `-all` aller Repos<br>`-merged` merged des Repos<br>`-mergedall` alle merged Pull Requests | <br>![RRs Count](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/prs "PRs Cont")<br>![RRs Count](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/prs-all "PRs Cont All")<br>![RRs Count](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/prs-merged "PRs Cont Merged")<br>![RRs Count](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/prs-mergedall "PRs Cont merged all") |
| `successrate` | Anzahl der gemergeden PRs ins Verhältnis zu den geöffneten PRs:<br>Sandard des Repos<br>`-all` Aller öffentlichen Repos | <br>![Successrate](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/successrate "Successrate")<br>![Successrate All](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/successrate-all "Successrate All") |
| `subscribers` | Anzahl der Subscribers:<br>Standard: Des Repos<br>`-all` Aller öffentlicher Repos | <br>![Subscribers](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/subscribers "Subscribers")<br>![Subscribers All](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/subscribers-all "Subscribers All") |
| `branches` | Anzahl der Branches:<br>Standard: Des Repos<br>`-all` Aller öffentlicher Repos | <br>![Branches](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/branches "Branches")<br>![Subscribers All](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/branches-all "Branches All") |
| `files` | Anzahl der Files:<br>Standard: Des Repos<br>`-all` Aller öffentlicher Repos | <br>![Files](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/files "Files")<br>![Files All](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/files-all "Files All") |
| `projects` | Anzahl der Projekte:<br>Standard: Des Repos<br>`-all` Aller öffentlicher Repos | <br>![Projects](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/projects "Projects")<br>![Projects All](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/projects-all "Projects All") |
| `tags` | Anzahl der Tags:<br>Standard: Des Repos<br>`-all` Aller öffentlicher Repos | <br>![Tags](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/tags "Tags")<br>![Tags All](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/tags-all "Tags All") |
| `follower` | Anzahl der Follower Benutzers:<br>Standard: Gesamtanzahl<br>`-name` Name des letzten Followers | <br>![Follower](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/follower "Follower")<br>![Last Follower Name](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/follower-name "Last Follower") |
| `following` | Anzahl der Following Benutzers:<br>Standard: Gesamtanzahl<br>`-name` Name des letzten Following | <br>![Following](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/following "Following")<br>![Last Following Name](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/following-name "Last Following Name") |
| `checkversion@` | Checkt angegene Version ob diese noch aktuell ist<br>Beispiel `checkversion@v1.2.0` | <br>![Versionscheck](https://mini-badges.rondevhub.de/icon/*/✅/flat/Version_Check "Version OK")<br>![New release available](https://mini-badges.rondevhub.de/icon/*/v.2.0.0/flat/New_release_available: "New release available") |
| `gists` | Daten zu Gists<br>Standard Anzahl der Gists<br>`-date`Datum des letzten Gists<br>`-forks` Anzahl der Forks aller Gists<br>`-size@gistname` Größe des Gists 'gistname'  🪲<br>`-forks@gistname` Anzahl der Forks von 'gistname'  🪲<br>`-list1` Auflistung der Gists eines Benutzers Zahl bestimmt Anzahl der Ausgabe<br>`-listall` Listet alle Gists eines Benutzers auf| <br>![Gists](https://mini-badges.rondevhub.de/static/Gists/66/flat)<br>![Gists](https://mini-badges.rondevhub.de/static/Last_Gist/2025--05--15/flat)<br>![Gists](https://mini-badges.rondevhub.de/static/Gist_Forks/24/flat)<br>![Gists](https://mini-badges.rondevhub.de/static/🪲/Metric--Bug-red/flat)<br>![Gists](https://mini-badges.rondevhub.de/static/🪲/Metric--Bug-red/flat)<br>![Gists](https://mini-badges.rondevhub.de/static/Last_1_Gists/Install_and_basic_config/flat)<br>![Gists](https://mini-badges.rondevhub.de/static/All_Gists/Install_and_basic_config*Linux_Mint_config*/flat)<br> |