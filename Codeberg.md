# Codeberg

Dynamic badges fetch live data from [**:codeberg: Codeberg**](https://codeberg.org/) and display it as a badge.<br>
They support metrics like stars ⭐, forks 🍴, downloads ⬇️, commits 📊, and more.
> **⚠️ Note**  
> This package does **not** include icons.  
> Place your own SVGs (with `fill="currentColor"`) in `icons/`, e.g. `icons/star.svg`.  
> Then reference them with `/star/`.

---

## URL Structure
`/codeberg/{owner}/{repo}/{metric}/{style}/{icon}-{iconColor}/{lang}/{backgroundColorMessage}-{textColorMessage}/{backgroundLabelColor}-{textColorLabel}`

| Example URL | Rendered Badge |
| ----------- | -------------- |
| `/codeberg/{owner}/{repo}/forks/flat/codefork-white/de/green-black/146eb4-white` | <img src="https://mini-badges.rondevhub.de/icon/codefork-white/1k-green-black/flat/Forks-146eb4-white" alt="Codeberg Forks Example" title="Forks Example"> |

---

## URL Input

You can use special placeholders for flexibility:

| Input | Output | Example URL | Badge |
| ----- | ------ | ----------- | ----- |
| Star (asterisk) `*` | Placeholder for default value | `/codeberg/{owner}/{repo}/forks/flat/codefork-white/*/green-black/*-white` | <img src="https://mini-badges.rondevhub.de/icon/codefork-white/1k-green-black/flat/Forks-*-white" alt="Forks Default Placeholder" title="Forks Default"> |

---
## Metrics

> ⚠️ The following previews are **demo outputs** only.  
> Real values are generated dynamically from :codeberg: **Codeberg**.

| Metric | Description | Example Badge |
| ------ | ------------ | --------------- |
| `name` | Name of the Repo | ![Name](https://mini-badges.rondevhub.de/icon/*/Mini--Badges/flat/Name "Name") |
| `created-at`| Repo created date (`-since`) | ![Created](https://mini-badges.rondevhub.de/icon/*/06.09.2025/flat/Created "Created") |
| `updated-at`| Date of the last update (`-since`)| ![Last update](https://mini-badges.rondevhub.de/icon/*/19.10.2025_17:25/flat/Last_update "Last update") |
| `stars` | Number of stars of the repo (`-all` = all public repos) | ![Stars](https://mini-badges.rondevhub.de/icon/*/28/flat/Stars "Stars") |
| `language` | Language of the repo | ![Language](https://mini-badges.rondevhub.de/icon/*/PHP/flat/Language "Language") |
| `license` | License of the repository | <img src="https://mini-badges.rondevhub.de/icon/*/MIT/flat/License" alt="License MIT" title="MIT License"> |
| `forks` | Number of forks (`-all` = all repos) | ![Forks](https://mini-badges.rondevhub.de/icon/*/6/flat/Forks "Forks Repo") |
| `downloads` | Number of downloads (`-latest` latest release, `-all` across all repos) | ![Downloads](https://mini-badges.rondevhub.de/icon/*/698/flat/Downloads "Downloads") |
| `issues` | Issues of a repo (`-open` open issues, `-closed` closed issues, <br>`-all` all issues, `-allopen` all open issues, `-allclosed` all closed issues )| <img src="https://mini-badges.rondevhub.de/icon/*/2.4k/flat/Issues" alt="Issues Repo" title="Issues"> |
| `prs`| Pull requests (`-open`,  `-closed`, `-all`, `-allopen`, `-allclosed`)| ![Pull requests](https://mini-badges.rondevhub.de/icon/*/25/flat/All_PRs "Pull requests")|
| `size`| Code size of a repo (`-all`) (only the default branch) | ![Size](https://mini-badges.rondevhub.de/icon/*/283_kb/flat/Size "Size")|
| `watchers`| Repo watchers (`-all`) | ![Watchers](https://mini-badges.rondevhub.de/icon/*/28/flat/Watchers "Watchers")|
| `branch-default` | Default Branch of the repo | ![Branch](https://mini-badges.rondevhub.de/icon/*/main/flat/Branch "Branch") |
| `release` | Latest release (`-tag`) | ![Latest release](https://mini-badges.rondevhub.de/icon/*/v.2.0/flat/Latest_release "Latest release") |
| `releases` | Number of releases (`-all`) | ![Releases](https://mini-badges.rondevhub.de/icon/*/5/flat/Releases "Releases") |
| `release@` **¹**| Check if given version is up-to-date<br>¹Example: `release@v.1.1.0-stable`| ![Check Release](https://mini-badges.rondevhub.de/codeberg/RonDevHub/Mini-Badges/release@v1.1.0-stable "Check Release") |
| `lastcommit`| Output all commits (`-info`, `-infos`) | ![Last commit](https://mini-badges.rondevhub.de/icon/*/19.10.2025_17:25/flat/Last_commit "Last commit") |
| `respos`| Count of all repos | ![Repos](https://mini-badges.rondevhub.de/icon/*/8/flat/Puplic_Repos "Repos") |
| `milestones` | Count of milestones (`-open`, `-closed`, `-all`, `-allopen`, `-allclosed`) | ![Milestones](https://mini-badges.rondevhub.de/icon/*/47/flat/Milestones "Milestones") |
| `milestonesinfo` | Info of milestones (`-open`, `-closed`) | ![Milestones info](https://mini-badges.rondevhub.de/icon/*/2--4_(50%)/flat/Milestones_Info "Milestones") |
| **Profil infos** | | |
| `username` | Displays the profile name | ![Name](https://mini-badges.rondevhub.de/icon/*/RonDevHub/flat/Hello,_my_name_is "Name") |
| `location` | Displays your Location | ![Location](https://mini-badges.rondevhub.de/icon/*/Germany/flat/I`m_from "Location") |
| `register` | Display date of account creation (`-since`) | ![Created](https://mini-badges.rondevhub.de/icon/*/28.08.2025_15:33/flat/Created "Created") |
| `followers`| Displays your followers| ![Followers](https://mini-badges.rondevhub.de/icon/*/12/flat/Followers "Followers")|
| `following`| Display your followings| ![Following](https://mini-badges.rondevhub.de/icon/*/24/flat/Following "Following")|
| `stars-give`| Number of stars you have given | ![Stars give](https://mini-badges.rondevhub.de/icon/*/5/flat/Stars_awarded "Stars give")|

---

✨ With these dynamic [**Codeberg**](https://codeberg.org/) badges, you can **visualize real-time [**Codeberg**](https://codeberg.org/) repository statistics** directly in your README files.