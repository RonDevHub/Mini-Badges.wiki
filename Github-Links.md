# Dynamic GitHub Badges

Dynamic badges fetch **live data from GitHub** and display it as a badge.  
They support metrics like stars, forks, downloads, commits, and more.

> **⚠️ Note**  
> This package does **not** include icons.  
> Place your own SVGs (with `fill="currentColor"`) in `icons/`, e.g. `icons/star.svg`.  
> Then reference them with `/star/`.

---

## Table of Contents

- [URL Structure](#url-structure)
- [URL Input](#url-input)
- [Metrics](#metrics)

---

## URL Structure
`/github/{owner}/{repo}/{metric}/{style}/{icon}-{iconColor}/{lang}/{backgroundColorMessage}-{textColorMessage}/{backgroundLabelColor}-{textColorLabel}`

| Example URL                                                                    | Rendered Badge                                                                                                                                           |
|--------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `/github/{owner}/{repo}/forks/flat/codefork-white/de/green-black/146eb4-white` | <img src="https://mini-badges.rondevhub.de/icon/codefork-white/1k-green-black/flat/Forks-146eb4-white" alt="GitHub Forks Example" title="Forks Example"> |

---

## URL Input

You can use special placeholders for flexibility:

| Input | Output | Example URL | Badge |
| ----- | ------ | ----------- | ----- |
| Star (asterisk) `*` | Placeholder for default value | `/github/{owner}/{repo}/forks/flat/codefork-white/*/green-black/*-white` | <img src="https://mini-badges.rondevhub.de/icon/codefork-white/1k-green-black/flat/Forks-*-white" alt="Forks Default Placeholder" title="Forks Default"> |

---

## Metrics

> ⚠️ The following previews are **demo outputs** only.  
> Real values are generated dynamically from GitHub.

| Metric | Description | Example Badge |
| ------ | ----------- | -------------- |
| `stars` | Number of stars of the repo (`-all` = all public repos) | <br>![Stars](https://mini-badges.rondevhub.de/icon/*/28/flat/Stars "Stars")<br>![Stars All](https://mini-badges.rondevhub.de/icon/*/603/flat/Stars_(All) "Stars All") |
| `license` | License of the repository | <img src="https://mini-badges.rondevhub.de/icon/*/MIT/flat/License" alt="License MIT" title="MIT License"> |
| `forks` | Number of forks (`-all` = all repos) | <br>![Forks](https://mini-badges.rondevhub.de/icon/*/6/flat/Forks "Forks Repo")<br>![Forks All](https://mini-badges.rondevhub.de/icon/*/256/flat/Forks_(All) "Forks All") |
| `downloads` | Number of downloads (`-latest` latest release, `-all` across all repos) | <br>![Downloads](https://mini-badges.rondevhub.de/icon/*/698/flat/Downloads "Downloads")<br>![Downloads Latest](https://mini-badges.rondevhub.de/icon/*/254/flat/Downloads_Latest_Release "Downloads Latest Release")<br>![Downloads All](https://mini-badges.rondevhub.de/icon/*/2.4k/flat/Downloads_(All) "Downloads All") |
| `issues` | Issues of a repo (`-open` open issues, `-closed` closed issues)| <img src="https://mini-badges.rondevhub.de/icon/*/2.4k/flat/Issues" alt="Issues Repo" title="Issues"> |
| `issues_all` | Issues across all repos | <img src="https://mini-badges.rondevhub.de/icon/*/2.4k/flat/Issues_(All)" alt="Issues All" title="All Issues"> |
| `top_language` | Main language of the repo | <img src="https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/top_language" alt="Top Language PHP" title="Top Language"> |
| `top_language_count-2` | Top 2 languages of the repo (default = 1) | <img src="https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/top_language_count-2" alt="Top 2 Languages" title="Top Languages"> |
| `top_languages_all-2` | Top 2 languages across all repos (default = 1) | <img src="https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/top_languages_all-2" alt="Top Languages All" title="Top Languages All"> |
| `created_at` | Repo creation date | <img src="https://mini-badges.rondevhub.de/icon/*/2024--08--25/flat/Created" alt="Repo Created Date" title="Repo Created"> |
| `size` | Repo size in KB | <img src="https://mini-badges.rondevhub.de/icon/*/154_kb/flat/Size" alt="Repo Size" title="Repo Size"> |
| `size_all` | Total repo sizes (all repos) | <img src="https://mini-badges.rondevhub.de/icon/*/4.5k_kb/flat/Size_(All)" alt="Repo Size All" title="Size All"> |
| `push` | Date latest Push (`-time`, `-datetime`, `-lines`, `-info`)| ![Pushes](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/push "Pushes of the Repo") |
| `commit` | Date latest Commit (`-time`, `-datetime`, `-lines`, `-info`)| ![Commits](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/commit "Commits of the Repo") |
| `lines` | Lines of code (`-added`, `-deleted`) | ![Lines](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/lines "Lines All") |
| `milestones` | Repo milestones (`-open`, `-closed`, `-all`) | ![Milestones](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/milestones-all "Milestones All") |
| `release` | Latest release | ![Latest Release](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/release "Latest Release") |
| `releases` | Release count | ![Releases](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/releases "Releases") |
| `watchers` | Repo watchers | ![Watchers](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/watchers "Watchers") |
| `watchers_all` | Watchers across all repos | ![Watchers All](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/watchers_all "Watchers All") |
| `repos_count` | Public repos count | ![Repos Count](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/repos_count "Repos Count") |
| `prs` | Pull requests (`-all`, `-merged`, `-mergedall`) | ![PRs](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/prs-merged "PRs Merged") |
| `successrate` | PR merge success rate (`-all` for all repos) | ![Success Rate](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/successrate "Success Rate All") |
| `subscribers` | Subscribers (`-all` for all repos) | ![Subscribers](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/subscribers-all "Subscribers All") |
| `branches` | Branch count (`-all` for all repos) | ![Branches](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/branches-all "Branches All") |
| `files` | Files count (`-all` for all repos) | ![Files](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/files-all "Files All") |
| `projects` | Projects count (`-all` for all repos) | ![Projects](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/projects-all "Projects All") |
| `tags` | Tags count (`-all` for all repos) | ![Tags](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/tags-all "Tags All") |
| `follower` | Followers  | ![Followers](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/follower "Follower") |
| `following` | Following | ![Following](https://mini-badges.rondevhub.de/github/RonDevHub/Mini-Badges/following "Following ") |
| `checkversion@` | Check if given version is up-to-date | ![Version Check](https://mini-badges.rondevhub.de/icon/*/✅/flat/Version_Check "Version OK") |
| `gists` | Gists stats (`-date`, `-forks`, `-list1`, `-listall`) | ![Gists](https://mini-badges.rondevhub.de/static/Gists/66 "All Gists") |
| `sponsors` | Shows the number of sponsors *(API only)* | ![Sponsors](https://mini-badges.rondevhub.de/static/Sponsors/6 "Sponsors") |
| `commits` | Output all commits of a repo (`@branchname`, `-all`, `-last`, `-last-info`) |   |
| `codesize` | Code size of a repo (`-all`) *(only the default branch)* |  |
| **Profil** | *(API only)* |  |
| `name` | Displays the profile name | ![Name](https://mini-badges.rondevhub.de/static/Hello,_my_name_is/RonDevHub "Name")  |
| `company` | Displays your Company | ![Company](https://mini-badges.rondevhub.de/static/Company/RonDevHub "Company")  |
| `location` | Displays your Location | ![Location](https://mini-badges.rondevhub.de/static/I'm_from/Somewhere_in_the_matrix_🌌 "Location")  |
| `status` | Displays your Status | ![Status](https://mini-badges.rondevhub.de/static/Status/I'm_working_on_the_badges "Status")  |
| `createdAt` | Display date of account creation (`-since`) | ![createdAt](https://mini-badges.rondevhub.de/static/Account_created/2024--08--14 "createdAt")  |
| `updatedAt` | Display date of account updated (`-since`) | ![updatedAt](https://mini-badges.rondevhub.de/static/Account_updated/2025--09--10 "updatedAt")  |

---

✨ With these dynamic GitHub badges, you can **visualize real-time GitHub repository statistics** directly in your README files.