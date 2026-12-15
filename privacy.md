---
layout: default
title: Privacy Policy
nav_order: 7
---

<h1>Privacy policy</h1>
    <p class="updated">Last updated: <time datetime="2026-12-15">December 15, 2026</time></p>
    <p>Batch Folder Color and Icon is developed by <a href="https://3thousand30.com/">3thousand30</a>. This policy covers the Windows app and its documentation.</p>
    <p class="lead">Folder styling happens locally. 3thousand30 does not receive your selected folders, filenames, imported images, previews or styling settings through the app.</p>

    <h2>What the app accesses</h2>
    <p>Batch Folder Color and Icon reads the folders you choose, their existing icon settings, and any PNG or ICO overlay image you select. Including subfolders reviews the selected directory tree. It changes folder icon metadata and creates icon assets; it does not upload folder contents for processing.</p>
    <p>The app requires no account and includes no advertising SDK, analytics service, or app-operated telemetry or crash reporting to 3thousand30. Microsoft components are covered separately below.</p>
    <p>The 256 built-in icons are bundled with the app. Searching or filtering them and choosing their colors happens on your PC, without downloading artwork or sending your choices to a server.</p>

    <h2>Information stored locally</h2>
    <table>
      <thead><tr><th scope="col">Location</th><th scope="col">Information and purpose</th></tr></thead>
      <tbody>
        <tr><td>App settings</td><td>Appearance choices, saved looks, imported-image paths and styled-folder paths in <code>preferences.json</code>. Native theme preferences are kept in <code>native-ui.json</code>.</td></tr>
        <tr><td>Recovery history</td><td>Folder paths, original <code>desktop.ini</code> contents, relevant file attributes and recovery records used for Undo. Existing metadata may contain names, paths or comments.</td></tr>
        <tr><td>Styled folders</td><td><code>desktop.ini</code> and a hidden <code>.folder-glam</code> directory containing generated ICO files and recovery metadata. Imported artwork can be embedded in the generated icons.</td></tr>
      </tbody>
    </table>
    <p>Settings and recovery history normally live under <code>%LOCALAPPDATA%\3thousand30\FolderGlam</code>. Local settings and recovery records use Windows filesystem permissions and are not encrypted by Batch Folder Color and Icon.</p>
    <p>The current native build does not use a WebView2 profile or browser storage. A profile from an earlier development build may remain in the local data directory until you remove it.</p>

    <h2>Retention and your controls</h2>
    <p>Settings, history and generated icon assets remain until you remove them. Closing the app does not clear them. Restore can retain recovery data so the restore can be undone. Removing a folder from the styled-folder list does not remove its icon assets or earlier recovery records.</p>
    <p>To clear local preferences and Undo history, close the app and remove its local data directory above. This removes your ability to use that history. Removing the app does not automatically remove portable assets from styled folders.</p>
    <p>Use <strong>Restore previous icon</strong> before removing a folder's <code>.folder-glam</code> directory. Deleting it while its icon is active can break the icon and remove recovery information.</p>
    <p>If folders or app data are backed up, shared or synchronized by Windows, OneDrive or another service, those services may copy the metadata and generated icons according to your settings. Batch Folder Color and Icon does not operate a cloud-sync service.</p>

    <h2>Microsoft components</h2>
    <p>The interface uses native Windows components. Windows and the Microsoft Store may independently process diagnostic, installation, licensing or crash information under <a href="https://www.microsoft.com/en-us/privacy/privacystatement">Microsoft's privacy statement</a>.</p>

    <h2>Documentation, links and support</h2>
    <p>These pages use the same Just the Docs theme as other 3thousand30 app documentation, with browser-based search. We do not add analytics, advertising, tracking services or contact forms. When hosted on GitHub Pages, GitHub logs visitor IP addresses for security, as described in <a href="https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection">its Pages documentation</a> and <a href="https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement">privacy statement</a>.</p>
    <p>Website and support links open only when you choose them. External destinations and your browser or mail provider have their own privacy practices.</p>
    <p>If you email support, we receive your email address, message and any attachments you choose to send, and use them to respond. Avoid sending confidential files or private folder paths. Contact us if you want to ask about or request deletion of information you have provided.</p>

    <h2>Contact and changes</h2>
    <p>For privacy questions, email <a href="mailto:hello@3thousand30.com">hello@3thousand30.com</a>. Material changes to this policy will be reflected here with an updated date.</p>
