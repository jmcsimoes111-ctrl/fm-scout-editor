# Política de Privacidade / Privacy Policy / Politique de Confidentialité / Política de Privacidad

**FM Scout & Editor (macOS)** — Última atualização / Last updated: 2026-12-17

[Português](#português) • [English](#english) • [Français](#français) • [Español](#español)

---

## Português

### 1. Resumo
O **FM Scout & Editor** foi concebido com privacidade total desde a origem:
- **Zero recolha de dados pessoais.**
- **Zero telemetria, analytics, rastreamento ou relatórios remotos de erros.**
- **100% offline** — a aplicação não comunica com nenhum servidor externo em segundo plano.

### 2. Acesso Local à Memória do Jogo (`libFMBridge.dylib`)
Quando escolhes abrir o Football Manager através da aplicação, a biblioteca local `libFMBridge.dylib` cria um socket Unix estritamente local no teu Mac com permissões exclusivas do teu utilizador (`0600`) e verificação de identidade do processo local (`getpeereid`).
- Este canal é usado **exclusivamente** para ler e editar os dados do teu save na memória RAM do Football Manager enquanto jogas.
- Nenhum dado do teu save, equipa ou computador sai do teu Mac.
- A aplicação nunca lê dados de outras aplicações nem modifica diretamente ficheiros `.fm` sem ação explícita tua (como criar ou repor uma cópia de segurança).

### 3. Dados Guardados Localmente no Teu Mac
A aplicação guarda apenas ficheiros locais em `~/Library/Application Support/FMScoutEditor/`:
- Preferências da aplicação (ex.: idioma escolhido, caminho do jogo, perfil de offsets).
- As tuas *shortlists* e dados de workspace local.
- Cópias de segurança manuais de saves `.fm` que decidires criar na secção *Ajuda macOS*.

Podes apagar todos estes dados a qualquer momento eliminando essa pasta no Finder.

### 4. Ligações Externas, Atualizações Manuais (GitHub) e Donativos (Revolut)
A aplicação é 100% gratuita e inclui botões opcionais de atualização manual e apoio voluntário:
- **Atualizações (100% manuais):** apenas quando clicas explicitamente em *"Procurar Atualizações"* a app consulta a API pública de releases do GitHub (`api.github.com/repos/jmcsimoes111-ctrl/fm-scout-editor/releases/latest`) para verificar e transferir o `.dmg` oficial — sem verificações em segundo plano nem identificadores pessoais.
- **Donativos (*"Apoiar via Revolut"*):** apenas quando clicas explicitamente nesse botão é aberto o teu browser predefinido em `https://revolut.me/jooduc31`.
- A aplicação **nunca vê, recolhe, processa nem armazena** dados bancários, cartões ou informações de pagamento — qualquer donativo é processado exclusivamente pela Revolut ao abrigo da política de privacidade da Revolut.

### 5. Contacto e Alterações
Por se tratar de uma ferramenta independente sem contas nem servidores, não existem dados de utilizadores armazenados externamente para consultar ou eliminar. Quaisquer dúvidas podem ser colocadas através do repositório público no GitHub (`jmcsimoes111-ctrl/fm-scout-editor`).

---

## English

### 1. Summary
**FM Scout & Editor** is built with privacy by design:
- **Zero personal data collection.**
- **Zero telemetry, analytics, tracking, or remote crash reporting.**
- **100% offline** — the app makes no background network connections to any external server.

### 2. Local Game Memory Access (`libFMBridge.dylib`)
When you choose to launch Football Manager from the app, the bundled local library `libFMBridge.dylib` opens a strictly local Unix domain socket on your Mac restricted to your user account (`0600` permissions + same-UID `getpeereid` verification).
- This channel is used **solely** to read and edit your active save data in Football Manager's RAM while you play.
- No save data, club data, or system information ever leaves your Mac.
- The app never inspects other applications and never modifies `.fm` save files on disk unless you explicitly trigger a backup or restore action.

### 3. Data Stored Locally on Your Mac
The app stores only local files inside `~/Library/Application Support/FMScoutEditor/`:
- App preferences (e.g., selected language, game app path, offset schema profile).
- Your custom shortlists and local workspace data.
- Optional `.fm` save backups that you manually create from the *macOS Help* section.

You can remove all stored data at any time by deleting that folder in Finder.

### 4. External Links, Manual Updates (GitHub) & Voluntary Donations (Revolut)
The app is 100% free and includes optional manual update and voluntary support buttons:
- **Manual Updates (100% opt-in):** only when you explicitly click *"Check for Updates"* does the app query the public GitHub Releases API (`api.github.com/repos/jmcsimoes111-ctrl/fm-scout-editor/releases/latest`) to check and download the official `.dmg` — no background network checks and no personal identifiers.
- **Donations (*"Support via Revolut"*):** only when you explicitly click that button does the app open your default web browser to `https://revolut.me/jooduc31`.
- The app **never sees, collects, processes, or stores** any payment, banking, or personal information — any voluntary donation is handled solely by Revolut under Revolut's own privacy policy.

### 5. Contact & Updates
Because this independent utility uses no accounts or remote servers, no user data is stored externally. Questions can be raised via the public GitHub page (`jmcsimoes111-ctrl/fm-scout-editor`).

---

## Français

### 1. Résumé
**FM Scout & Editor** est conçu dans le respect total de votre vie privée :
- **Aucune collecte de données personnelles.**
- **Aucune télémétrie, analytique, suivi publicitaire ou rapport d'erreur à distance.**
- **100 % hors ligne** — l'application n'établit aucune connexion réseau en arrière-plan vers un serveur externe.

### 2. Accès Local à la Mémoire du Jeu (`libFMBridge.dylib`)
Lorsque vous lancez Football Manager depuis l'application, la bibliothèque locale `libFMBridge.dylib` ouvre un socket Unix strictement local sur votre Mac avec des permissions réservées à votre session utilisateur (`0600`) et une vérification d'identité locale (`getpeereid`).
- Ce canal sert **uniquement** à lire et modifier les données de votre partie dans la mémoire RAM de Football Manager pendant le jeu.
- Aucune donnée de sauvegarde ou de votre ordinateur ne quitte votre Mac.
- L'application n'accède jamais aux autres applications et ne modifie pas les fichiers `.fm` sur le disque sans action explicite de votre part (sauvegarde ou restauration).

### 3. Données Stockées Localement sur Votre Mac
L'application enregistre uniquement des fichiers locaux dans `~/Library/Application Support/FMScoutEditor/` :
- Vos préférences (langue choisie, chemin du jeu, profil d'offsets).
- Vos listes de présélection (*shortlists*) et données d'espace de travail local.
- Les sauvegardes manuelles `.fm` que vous choisissez de créer depuis la section *Aide macOS*.

Vous pouvez supprimer l'ensemble de ces données à tout moment en supprimant ce dossier dans le Finder.

### 4. Liens Externes, Mises à Jour Manuelles (GitHub) et Dons Volontaires (Revolut)
L'application est 100 % gratuite et propose des boutons facultatifs de mise à jour manuelle et de soutien :
- **Mises à jour (100 % manuelles) :** uniquement lorsque vous cliquez sur *« Rechercher des Mises à Jour »*, l'application interroge l'API publique GitHub Releases (`api.github.com/repos/jmcsimoes111-ctrl/fm-scout-editor/releases/latest`) pour vérifier et télécharger le `.dmg` officiel — aucune vérification en arrière-plan ni identifiant personnel.
- **Dons (*« Soutenir via Revolut »*) :** uniquement lorsque vous cliquez volontairement sur ce bouton, votre navigateur ouvre `https://revolut.me/jooduc31`.
- L'application **ne voit, ne collecte, ne traite ni ne stocke jamais** de données bancaires ou de paiement — tout don est traité exclusivement par Revolut conformément à sa propre politique de confidentialité.

### 5. Contact et Mises à Jour
Cet outil indépendant ne reposant sur aucun compte ni serveur distant, aucune donnée utilisateur n'est conservée à l'extérieur. Toute question peut être posée sur la page GitHub publique (`jmcsimoes111-ctrl/fm-scout-editor`).

---

## Español

### 1. Resumen
**FM Scout & Editor** está diseñado con privacidad total desde el principio:
- **Cero recopilación de datos personales.**
- **Cero telemetría, analíticas, rastreo ni envío remoto de errores.**
- **100 % sin conexión (offline)** — la aplicación no se conecta a ningún servidor externo en segundo plano.

### 2. Acceso Local a la Memoria del Juego (`libFMBridge.dylib`)
Cuando inicias Football Manager desde la aplicación, la biblioteca local `libFMBridge.dylib` abre un socket Unix estrictamente local en tu Mac con permisos exclusivos de tu usuario (`0600`) y verificación local de identidad (`getpeereid`).
- Este canal se utiliza **únicamente** para leer y editar los datos de tu partida en la memoria RAM de Football Manager mientras juegas.
- Ningún dato de tu partida ni de tu ordenador sale jamás de tu Mac.
- La aplicación nunca lee datos de otras aplicaciones ni modifica archivos `.fm` en disco salvo que tú ejecutes explícitamente una copia de seguridad o restauración.

### 3. Datos Guardados Localmente en Tu Mac
La aplicación guarda únicamente archivos locales en `~/Library/Application Support/FMScoutEditor/`:
- Preferencias de la app (idioma seleccionado, ruta del juego, perfil de offsets).
- Tus listas de preselección (*shortlists*) y datos del espacio de trabajo local.
- Copias de seguridad manuales de partidas `.fm` que decidas crear en la sección *Ayuda macOS*.

Puedes eliminar todos estos datos en cualquier momento borrando dicha carpeta desde el Finder.

### 4. Enlaces Externos, Actualizaciones Manuales (GitHub) y Donaciones (Revolut)
La aplicación es 100 % gratuita e incluye botones opcionales de actualización manual y apoyo voluntario:
- **Actualizaciones (100 % manuales):** solo cuando haces clic expresamente en *«Buscar Actualizaciones»*, la app consulta la API pública de GitHub Releases (`api.github.com/repos/jmcsimoes111-ctrl/fm-scout-editor/releases/latest`) para comprobar y descargar el `.dmg` oficial — sin conexiones en segundo plano ni identificadores personales.
- **Donaciones (*«Apoyar vía Revolut»*):** solo cuando haces clic expresamente en ese botón se abre tu navegador predeterminado en `https://revolut.me/jooduc31`.
- La aplicación **nunca ve, recopila, procesa ni almacena** datos bancarios ni información de pago; cualquier donación se gestiona exclusivamente a través de Revolut bajo su propia política de privacidad.

### 5. Contacto y Actualizaciones
Al tratarse de una utilidad independiente sin cuentas ni servidores remotos, no existe ningún dato de usuario almacenado externamente. Puedes plantear cualquier duda en la página pública de GitHub (`jmcsimoes111-ctrl/fm-scout-editor`).
