<div align="center">

<img src="docs/images/logo.svg" width="96" alt="Logo de ClipPull">

# ClipPull

### Colle des liens. Choisis un format. Télécharge.

Une application Windows portable construite sur yt-dlp : plusieurs liens à la fois, vidéo ou audio,
une file visible avec vitesse et temps restant, sous-titres au besoin, interface en anglais et en français.

[![Télécharger](https://img.shields.io/badge/Télécharger-ClipPull.exe-2dd4bf?style=for-the-badge&logo=windows&logoColor=black)](https://github.com/Sd-tech-Sol/ClipPull/releases/latest)
[![Site web](https://img.shields.io/badge/Site_web-vidéos_%26_guides-60a5fa?style=for-the-badge&logo=googlechrome&logoColor=white)](https://sd-tech-sol.github.io/ClipPull/)
[![Bande-annonce](https://img.shields.io/badge/Bande--annonce-regarder-0f766e?style=for-the-badge&logo=youtube&logoColor=white)](https://sd-tech-sol.github.io/ClipPull/#videos)

[![Build](https://github.com/Sd-tech-Sol/ClipPull/actions/workflows/build.yml/badge.svg)](https://github.com/Sd-tech-Sol/ClipPull/actions/workflows/build.yml)
[![Version](https://img.shields.io/github/v/release/Sd-tech-Sol/ClipPull?color=2dd4bf)](https://github.com/Sd-tech-Sol/ClipPull/releases)
![Windows 10 · 11 x64](https://img.shields.io/badge/Windows-10_·_11_x64-0078d4)
![.NET · WPF](https://img.shields.io/badge/.NET_10-WPF-512bd4)
[![Licence : MIT](https://img.shields.io/badge/licence-MIT-2dd4bf.svg)](LICENSE)

<img src="docs/images/download-preview.webp" alt="La vraie fenêtre de ClipPull avec deux vidéos de démo inventées : liens collés, qualité choisie, puis les deux téléchargements terminés" width="100%">

[Site web](https://sd-tech-sol.github.io/ClipPull/) ·
[Vidéos](https://sd-tech-sol.github.io/ClipPull/#videos) ·
[Télécharger](#télécharger) ·
[Sous le capot](#sous-le-capot) ·
[English](README.md) · **Français**

</div>

<table>
<tr>
<td width="33%" valign="top"><b>📋 Plusieurs liens à la fois</b><br>Colle, glisse ou importe une liste .txt; les doublons sont retirés et les liens passent un après l'autre.</td>
<td width="33%" valign="top"><b>🎞️ Vidéo ou audio</b><br>Auto, meilleure, 1080p, 720p, 480p ou petit fichier, ou l'audio seul en M4A ou MP3.</td>
<td width="33%" valign="top"><b>📊 Une file lisible</b><br>Progression, vitesse et temps restant par lien; relance ce qui a échoué, retire ce qui est fini.</td>
</tr>
<tr>
<td valign="top"><b>💬 Sous-titres</b><br>Avec le média ou seuls, officiels avant automatiques, dans la langue choisie.</td>
<td valign="top"><b>🔐 Composants vérifiés</b><br>yt-dlp et FFmpeg viennent des versions officielles et sont vérifiés par SHA-256 avant usage.</td>
<td valign="top"><b>🏠 Aucune inscription</b><br>Pas de compte, pas de télémétrie, pas de serveur ClipPull. Les réglages restent sur ce PC.</td>
</tr>
</table>

**Nouveau ici?** Regarde la [bande-annonce et trois courts guides](https://sd-tech-sol.github.io/ClipPull/#videos) (voix anglaise, sous-titres anglais et français),
filmés dans la vraie application avec deux vidéos de démo inventées, servies sur cet ordinateur.

---

ClipPull est un téléchargeur média Windows portable construit autour de [yt-dlp](https://github.com/yt-dlp/yt-dlp). Colle un ou plusieurs liens, choisis quelques options simples, clique **Télécharger tout**, puis récupère les fichiers localement. Aucun compte ClipPull, aucune télémétrie et aucun serveur ClipPull ne sont requis.

## Télécharger

Les versions Windows portables sont publiées dans [GitHub Releases](https://github.com/Sd-tech-Sol/ClipPull/releases). Télécharge `ClipPull.exe`, place-le où tu veux et ouvre-le. Aucun installateur n'est requis.

## Plateformes

ClipPull transmet les URL à yt-dlp et peut donc fonctionner avec les sites pris en charge par ce moteur, notamment Facebook/Reels, TikTok, Instagram/Reels, YouTube/Shorts, X/Twitter, Vimeo et plusieurs autres. Le support réel peut changer lorsqu'une plateforme modifie son site ou ses protections.

## Fonctions principales

- Windows 10/11 x64 et un seul `ClipPull.exe` portable
- Interface en anglais et en français; l’anglais est utilisé au premier lancement et la langue se change instantanément dans les paramètres
- Plusieurs liens à la fois, traités séquentiellement
- File visible avec vitesse/temps restant, retrait des éléments en attente ou terminés, suppression des doublons et réessai des échecs
- Choix de qualité vidéo : Auto, meilleure, 1080p, 720p, 480p ou petit fichier; Auto privilégie un flux prêt à l’emploi et utilise une fusion FFmpeg vérifiée seulement au besoin
- Audio seulement en M4A ou MP3
- Sous-titres facultatifs : avec le média, sous-titres seulement (aucun téléchargement vidéo/audio), langue Automatique/English/Français/toutes disponibles, avec repli optionnel vers les sous-titres automatiques; les sous-titres officiels sont toujours privilégiés par rapport aux sous-titres automatiques, et ClipPull enregistre en SRT lorsque c'est possible sans installer FFmpeg sans ton accord
- Playlists facultatives avec limite de sécurité configurable
- Import ou glisser-déposer de listes de liens `.txt`
- Historique local facultatif avec `--download-archive` de yt-dlp
- Rapport d'erreurs copiable
- Aperçu avec titre, plateforme, durée et miniature lorsque disponibles
- Utilisation facultative d'une session de navigateur avec `--cookies-from-browser`
- Préférences et taille/état de la fenêtre conservés dans `%LOCALAPPDATA%\ClipPull\settings.json`
- Avis non bloquants de mise à jour de ClipPull provenant des releases GitHub officielles, sans téléchargement ni remplacement automatique de l’exécutable
- Section À propos avec version, licence, remerciements et liens du projet

## Mises à jour automatiques des dépendances

Au démarrage, ClipPull vérifie ses composants sans bloquer l'interface.

- **yt-dlp** est comparé à sa release GitHub officielle. Une nouvelle version n'est installée qu'après validation de son SHA-256 publié.
- **FFmpeg**, lorsqu'il est déjà installé, est comparé à la version approuvée dans [`dependencies.json`](dependencies.json). Toute nouvelle archive doit provenir de `BtbN/FFmpeg-Builds` et réussir la vérification SHA-256 avant activation.
- FFmpeg n'est pas téléchargé au démarrage pour quelqu'un qui n'en a jamais eu besoin. Il est installé à la demande pour les modes audio ou vidéo qui l'exigent.
- Une panne réseau ne bloque pas ClipPull lorsqu'une dépendance locale valide est déjà disponible.

## Sécurité et confidentialité

ClipPull ne réimplémente pas les extracteurs des plateformes. Il fournit une interface locale et lance le binaire officiel `yt-dlp.exe`.

- Les URL et paramètres sont transmis avec `ProcessStartInfo.ArgumentList` plutôt que par concaténation d'une commande shell.
- Les téléchargements de yt-dlp et FFmpeg sont vérifiés par hash avant installation ou remplacement.
- yt-dlp est lancé avec `--ignore-config` et `--no-plugin-dirs` afin de ne pas charger implicitement des configurations ou plugins externes.
- Les cookies du navigateur sont facultatifs et désactivés par défaut; ClipPull ne les exporte pas lui-même.
- L'historique et les réglages propres à ClipPull restent locaux.

## Sous le capot

```mermaid
flowchart LR
    L["Tes liens<br/>coller · glisser · .txt"] --> Q["File ClipPull<br/>WPF · MVVM"]
    Q --> Y["yt-dlp.exe<br/>version officielle, SHA-256 vérifié"]
    Y --> F["FFmpeg<br/>seulement si une fusion ou un MP3 le demande"]
    Y --> D["Ton dossier<br/>Téléchargements\\ClipPull par défaut"]
    F --> D
    U["GitHub Releases"] -. "vérifié au démarrage, jamais remplacé en silence" .-> Q
```

| Partie | Ce qu'elle fait | Construite avec |
|---|---|---|
| Interface | Liens, options, file, paramètres, anglais et français | .NET 10, WPF, WPF-UI |
| Moteur | Chaque téléchargement est un processus yt-dlp avec `--ignore-config` et `--no-plugin-dirs`; arguments passés en liste, jamais en chaîne de commande | yt-dlp |
| Outils média | Fusion et conversion audio, installés au besoin | FFmpeg (versions BtbN) |
| Mises à jour | yt-dlp et FFmpeg remplacés seulement après vérification SHA-256; ClipPull lui-même ne fait qu'avertir | GitHub Releases |
| Qualité | 52 tests xUnit : 43 lancés par GitHub Actions sous Windows avant chaque construction, 9 qui demandent de vrais sites média sont exclus de la CI | xUnit, GitHub Actions |
| Version | Un seul `ClipPull.exe` portable avec son SHA-256 publié | publication en fichier unique |

## Construire

Prérequis : Windows et .NET 10 SDK.

```powershell
./scripts/generate-icon.ps1
dotnet publish src/ClipPull/ClipPull.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=true -o dist
```

GitHub Actions construit aussi automatiquement l'exécutable Windows, calcule son SHA-256 et publie ou rafraîchit la release correspondant à la version du projet.

## Développement assisté par IA

ClipPull est un projet original de **Sébastien Dubé**. L'idée, la direction du produit, les exigences, les priorités, les approbations et les décisions finales lui appartiennent.

Le développement a été assisté par **OpenAI ChatGPT**, **Anthropic Claude Code** et **OpenAI Codex**, selon les rôles décrits dans la divulgation complète. Aucun outil d'IA n'est auteur, propriétaire ou mainteneur, et leur utilisation n'implique aucune affiliation avec OpenAI ou Anthropic ni aucune approbation de leur part.

**La responsabilité et la maintenance finales reviennent à Sébastien Dubé.** Voir [`AI_ASSISTANCE.md`](AI_ASSISTANCE.md) pour la divulgation complète.

## Limites

Les plateformes changent régulièrement leurs protections et leurs formats. Une URL peut cesser temporairement de fonctionner jusqu'à une mise à jour de yt-dlp. Le contenu authentifié peut aussi dépendre de la plateforme et du navigateur. Télécharge seulement du contenu que tu as le droit de conserver et respecte les droits d'auteur, les conditions du service et les lois applicables.

## Licence

Le code propre à ClipPull est distribué sous [licence MIT](LICENSE). yt-dlp et FFmpeg sont des projets tiers indépendants avec leurs propres licences; leurs binaires ne sont pas inclus dans `ClipPull.exe`.

Voir [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
