# Jarvis

[![Le noyau rouge de Jarvis s'allume, puis Jarvis montre un trou noir, un moteur qui se démonte et un cerveau](images/jarvis.webp)](https://cdn.jsdelivr.net/gh/lvminrr/jarvis@main/images/jarvis.mp4)

Cliquez sur l'image pour voir le film avec le son. Les images viennent de la vraie interface de Jarvis et la voix est la sienne ; la demande est mise en scène pour le film.

Jarvis est un assistant vocal pour Windows, en français. Dites son nom et votre demande : il répond à voix haute, agit sur le PC et dessine en 3D ce qu'il explique. La voix et l'écoute tournent sur votre ordinateur. La réflexion passe par l'IA de votre choix : Claude, ChatGPT, Gemini, Groq, Mistral, DeepSeek, Grok ou Cerebras.

**[Télécharger Jarvis](../../releases/latest/download/Jarvis.zip)** (13 Mo, puis 2 à 4 Go pendant l'installation)

## Ce qu'il vous faut

- Windows 10 (version 2004 ou plus récente) ou Windows 11, en 64 bits.
- 8 Go de mémoire au minimum, 16 Go conseillés : Jarvis en occupe 3 à 5.
- 6 Go libres sur le disque, ou 9 Go avec une carte graphique NVIDIA.
- Un micro. Vous pouvez aussi lui écrire.
- Une clé API pour l'IA qui répondra (voir plus bas). Certaines sont gratuites.

Une carte NVIDIA accélère la voix. Sans elle, le processeur s'en charge et chaque réponse commence environ deux secondes plus tard.

## Installer

1. Téléchargez `Jarvis.zip`, puis faites un clic droit dessus et choisissez « Extraire tout ». Prenez un dossier que vous garderez, par exemple dans Documents. Jarvis s'y installe et y range ses données.
2. Ouvrez le dossier extrait et double-cliquez sur `Installer.bat`.
3. Windows peut afficher « Windows a protégé votre ordinateur », car le fichier n'est pas signé. Cliquez sur « Informations complémentaires », puis sur « Exécuter quand même ».
4. Attendez la fin. L'installation prend de dix à trente minutes selon votre connexion. Si elle s'interrompt, relancez `Installer.bat` : elle reprend là où elle s'était arrêtée.

Jarvis s'ouvre tout seul à la fin. Ensuite, un raccourci « Jarvis » vous attend sur le Bureau et dans le menu Démarrer.

L'installateur n'a pas besoin des droits d'administrateur, sauf si la bibliothèque Visual C++ de Microsoft manque : Windows vous demande alors votre accord pour l'installer. Il télécharge Python, les bibliothèques et les modèles de voix depuis leurs sites officiels, et vérifie l'empreinte de chaque modèle.

## Premier lancement

Jarvis demande votre prénom et votre ville (pour la météo), puis quelle IA doit répondre. Il ouvre le micro seulement après votre accord.

Faites ensuite Réglages, « Calibrer ma voix ». Vous lisez dix phrases courtes, et Jarvis garde le micro et le volume qui vous comprennent le mieux.

## Choisir l'IA et obtenir une clé

Une clé API est un code qui permet à Jarvis de parler à une IA en votre nom. **Un abonnement ChatGPT Plus ou Claude Pro n'en contient pas.** La clé se crée sur le site pour développeurs du service, et l'usage y est facturé à part, à la consommation.

| IA | Où créer la clé | Coût |
|---|---|---|
| Claude | platform.claude.com | Payant |
| ChatGPT (OpenAI) | platform.openai.com | Payant |
| Google Gemini | aistudio.google.com | Offre gratuite, limitée |
| Groq | console.groq.com | Offre gratuite, une centaine de demandes par jour |
| Mistral | console.mistral.ai | Payant |
| DeepSeek | platform.deepseek.com | Payant |
| xAI Grok | console.x.ai | Payant |
| Cerebras | cloud.cerebras.ai | Payant |

Pour essayer sans payer, prenez Gemini ou Groq et cochez « Offre gratuite ». Avec celle de Gemini, Google peut utiliser vos phrases pour entraîner ses modèles.

Pour une clé payante, Jarvis vous demande un plafond par mois et cesse de l'utiliser quand il est atteint. Le compte est une estimation : fixez aussi une limite sur le site du service. Vous pouvez ajouter plusieurs clés. Jarvis choisit alors selon la difficulté de la demande, et une IA prend le relais si une autre tombe en panne.

Toutes les IA savent converser et piloter le PC. Elles peuvent aussi dessiner, mais le dessin n'a été essayé qu'avec Claude. Claude seul lit vos fichiers, confie un long travail à des agents, corrige ses sculptures 3D et cherche sur internet sans autre clé. Les autres ont besoin d'une clé Perplexity pour chercher sur internet.

## Lui parler

Dites « Jarvis », puis votre demande, d'une traite ou après sa réponse. Son nom peut aussi venir à la fin : « Il fait quel temps, Jarvis ? »

Après chaque réponse, il vous écoute encore dix secondes. Continuez sans redire son nom. L'anneau autour du cœur montre le temps qui reste. Passé ce délai, il faut l'appeler de nouveau.

Prenez votre temps. S'il répond trop vite, dites « attends plus longtemps avant de répondre » ou augmentez « Silence de fin » dans les réglages. Pour le couper, parlez par-dessus sa voix ou dites « stop ».

Vous pouvez aussi écrire dans sa fenêtre, ou appuyer sur Ctrl+Alt+J pour l'ouvrir.

## Ce que vous pouvez lui demander

- « Ouvre Spotify et baisse le son. »
- « Mets un minuteur de dix minutes. » « Rappelle-moi d'appeler le garage demain à 9 h. »
- « Il fait combien à Lyon demain ? »
- « Ouvre le Bloc-notes et écris ma liste de courses. »
- « Explique-moi comment marche un moteur. » Il construit une scène en 3D, que vous tournez à la souris.
- « Montre-moi un dragon. » S'il ne trouve pas de modèle, il le sculpte.
- « Range mes téléchargements. » « Résume ce PDF. » (avec Claude)
- « Parle moins vite. » « Change de couleur. » « Sois bref. »

Il se souvient de ce que vous lui dites de durable. Le panneau Mémoire montre ses souvenirs, que vous pouvez corriger ou supprimer.

## Ce qu'il fait sans demander

Ouvrir, chercher, cliquer, écrire et modifier un fichier se font sans question. « Annule les modifications » remet les fichiers comme avant, pendant sept jours.

Jarvis demande votre accord avant de supprimer, envoyer, publier, payer, éteindre le PC, lancer un programme inconnu ou se mettre à jour. Sans réponse en 90 secondes, il ne fait rien. Il n'a pas accès à un terminal. Le bouton « Arrêt d'urgence » coupe immédiatement ce qu'il est en train de faire.

Il se trompe parfois, comme toute IA. Relisez ce qui compte avant de dire oui.

## Sur votre téléphone

Jarvis peut discuter avec vous dans Telegram : messages, vocaux, photos et fichiers. Écrivez `/newbot` à @BotFather dans Telegram, choisissez un nom, et copiez la clé qu'il vous donne dans Réglages, Téléphone. Envoyez ensuite à votre nouveau contact le code affiché. Le PC doit être allumé et Jarvis ouvert.

## Vie privée

- Votre voix est transcrite sur ce PC et n'est pas enregistrée. Elle ne part en ligne que si vous choisissez une transcription en ligne.
- L'IA choisie reçoit le texte de vos demandes, la fin de la conversation et les souvenirs utiles. Claude reçoit aussi les fichiers et les captures d'écran que vous lui faites lire.
- Pendant les dix secondes qui suivent une réponse, ce qui se dit près du micro part aussi à l'IA, en texte, pour savoir si la phrase s'adresse à Jarvis.
- Vos clés sont dans le coffre de Windows. Vos conversations et vos souvenirs restent dans le dossier `donnees`, sur ce PC.
- Une fois par jour, Jarvis lit la page publique des versions sur GitHub. Il n'y envoie rien sur vous.
- Aucune donnée n'est envoyée à l'auteur de Jarvis.

## En cas de problème

- **Il n'entend pas son nom.** Vérifiez le micro dans Réglages, puis refaites « Calibrer ma voix ».
- **Il dit qu'il n'a pas d'IA pour répondre.** La clé manque, elle a été refusée, ou le plafond du mois est atteint. Tout se voit dans Réglages, Intelligence.
- **L'installation échoue.** Relancez `Installer.bat`. Un antivirus ou un réseau d'entreprise peut bloquer un téléchargement.
- **La fenêtre ne s'ouvre pas.** Installez « Microsoft Edge WebView2 Runtime » depuis le site de Microsoft. Windows 11 l'a déjà.

## Mettre à jour ou désinstaller

À partir de la version 1.1, Jarvis regarde à son démarrage, puis une fois par jour, si une nouvelle version est sortie sur la [page des versions](../../releases). Si c'est le cas, il vous dit ce qu'elle apporte et vous demande s'il peut l'installer. Répondez « oui » : il la télécharge, vérifie le fichier, se ferme, puis revient quelques minutes plus tard et vous dit si tout s'est bien passé. Si l'installation échoue, il remet la version d'avant.

Il propose chaque version une seule fois. Pour y revenir plus tard, dites-lui « Mets-toi à jour ».

La version 1.0 ne sait pas encore le faire. Pour la quitter, ou si vous préférez mettre à jour à la main :

1. Quittez Jarvis depuis son icône près de l'horloge.
2. [Téléchargez le nouveau `Jarvis.zip`](../../releases/latest/download/Jarvis.zip) et extrayez-le.
3. Copiez tout le contenu du nouveau dossier `Jarvis` dans l'ancien, celui où se trouve `Installer.bat`, et acceptez de remplacer les fichiers. Ne supprimez pas l'ancien dossier : il contient vos données.
4. Double-cliquez sur `Installer.bat` dans l'ancien dossier. Il télécharge seulement ce qui a changé, puis ouvre Jarvis.

Vos réglages, vos souvenirs et vos clés sont gardés.

Pour désinstaller, retirez d'abord vos clés dans Réglages, éteignez « Démarrer avec Windows », quittez Jarvis, puis supprimez son dossier et ses raccourcis.

## Crédits

- Transcription : Parakeet TDT 0.6B v3, NVIDIA, version ONNX de gagni, CC BY 4.0. Fin de phrase : Smart Turn v3, Pipecat, BSD-2.
- Voix : Supertonic 3, Supertone, licence OpenRAIL (son texte est installé avec le modèle et fixe des usages interdits). Voix de secours : Piper.
- Mémoire : Granite Embedding, IBM, Apache 2.0. Détection du nom : openWakeWord, dont les modèles de base sont en CC BY-NC-SA 4.0.
- Organes et squelette : BodyParts3D, © The Database Center for Life Science, CC BY 4.0. Chiffres écrits à la main : UCI Machine Learning Repository, CC BY 4.0.
- Objets téléchargés à la demande : Poly Haven (CC0) et Khronos glTF Sample Assets, auteur affiché dans la scène.

Projet personnel et gratuit, sans lien avec Marvel, Anthropic, OpenAI ni les autres services cités.
