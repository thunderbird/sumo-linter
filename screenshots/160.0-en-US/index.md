# Thunderbird 160.0, en-US: Settings and Account Settings

Made by `tools/checklist/tb_shot.py tour` (sumo-linter #55, #56). Each step has the pane
as it first shows and, if there is a next step, the same pane with the next item
to click outlined. A step with a letter is an item whose label ends with an ellipsis:
first the pane with the item outlined, then what the click opens.

| Step | Clicked | Item outlined | Screenshot | Next item | With the next item outlined | Note |
|---|---|---|---|---|---|---|
| 1 | Settings › General |  | 01-settings-paneGeneral.png | Appearance | 01-settings-paneGeneral-next.png |  |
| 1a | Settings › General › Add… | 01a-settings-paneGeneral-addSearchEngine-next.png | 01a-settings-paneGeneral-addSearchEngine.png |  |  | window |
| 1b | Settings › General › Edit defaults… | 01b-settings-paneGeneral-checkDefaultButton-next.png | 01b-settings-paneGeneral-checkDefaultButton.png |  |  | tab dialog |
| 1c | Settings › General › Manage languages… | 01c-settings-paneGeneral-manageMessengerLanguagesButton-next.png | 01c-settings-paneGeneral-manageMessengerLanguagesButton.png |  |  | tab dialog |
| 1d | Settings › General › Customize fonts… | 01d-settings-paneGeneral-advancedFonts-next.png | 01d-settings-paneGeneral-advancedFonts.png |  |  | tab dialog |
| 1e | Settings › General › App icon options… | 01e-settings-paneGeneral-dockOptions-next.png | 01e-settings-paneGeneral-dockOptions.png |  |  | tab dialog |
| 1f | Settings › General › Customize alerts… | 01f-settings-paneGeneral-customizeMailAlert-next.png | 01f-settings-paneGeneral-customizeMailAlert.png |  |  | tab dialog |
| 1g | Settings › General › Select audio… |  |  |  |  | a file dialog: needs --file-dialogs |
| 1h | Settings › General › Choose… |  |  |  |  | disabled |
| 1i | Settings › General › New… | 01i-settings-paneGeneral-newTagButton-next.png | 01i-settings-paneGeneral-newTagButton.png |  |  | tab dialog |
| 1j | Settings › General › Edit… |  |  |  |  | disabled |
| 1k | Settings › General › Return Receipts… | 01k-settings-paneGeneral-showReturnReceipts-next.png | 01k-settings-paneGeneral-showReturnReceipts.png |  |  | tab dialog |
| 1l | Settings › General › Connection options… | 01l-settings-paneGeneral-catProxiesButton-next.png | 01l-settings-paneGeneral-catProxiesButton.png |  |  | tab dialog |
| 1m | Settings › General › Offline… | 01m-settings-paneGeneral-offlineSettingsButton-next.png | 01m-settings-paneGeneral-offlineSettingsButton.png |  |  | tab dialog |
| 2 | Settings › Appearance |  | 02-settings-paneAppearance.png | Composition | 02-settings-paneAppearance-next.png |  |
| 3 | Settings › Composition |  | 03-settings-paneCompose.png | Privacy & Security | 03-settings-paneCompose-next.png |  |
| 3a | Settings › Composition › Manage directories… |  |  |  |  | disabled |
| 3b | Settings › Composition › Edit keywords… | 03b-settings-paneCompose-attachment_reminder_button-next.png | 03b-settings-paneCompose-attachment_reminder_button.png |  |  | tab dialog |
| 3c | Settings › Composition › Add… |  |  |  |  | hidden |
| 4 | Settings › Privacy & Security |  | 04-settings-panePrivacy.png | Chat | 04-settings-panePrivacy-next.png |  |
| 4a | Settings › Privacy & Security › Exceptions… | 04a-settings-panePrivacy-remoteContentExceptions-next.png | 04a-settings-panePrivacy-remoteContentExceptions.png |  |  | tab dialog |
| 4b | Settings › Privacy & Security › Exceptions… | 04b-settings-panePrivacy-cookieExceptions-next.png | 04b-settings-panePrivacy-cookieExceptions.png |  |  | tab dialog |
| 4c | Settings › Privacy & Security › Show Cookies… | 04c-settings-panePrivacy-showCookiesButton-next.png | 04c-settings-panePrivacy-showCookiesButton.png |  |  | tab dialog |
| 4d | Settings › Privacy & Security › View Saved Passwords… | 04d-settings-panePrivacy-showPasswords-next.png | 04d-settings-panePrivacy-showPasswords.png |  |  | tab dialog |
| 4e | Settings › Privacy & Security › Change Primary Password… |  |  |  |  | disabled |
| 4f | Settings › Privacy & Security › Manage Certificates… | 04f-settings-panePrivacy-manageCertificatesButton-next.png | 04f-settings-panePrivacy-manageCertificatesButton.png |  |  | tab dialog |
| 4g | Settings › Privacy & Security › Security Devices… | 04g-settings-panePrivacy-viewSecurityDevicesButton-next.png | 04g-settings-panePrivacy-viewSecurityDevicesButton.png |  |  | tab dialog |
| 4h | Settings › Privacy & Security › Add… | 04h-settings-panePrivacy-keyServerAdd-next.png | 04h-settings-panePrivacy-keyServerAdd.png |  |  | window |
| 5 | Settings › Chat |  | 05-settings-paneChat.png | Export for Mobile | 05-settings-paneChat-next.png |  |
| 5a | Settings › Chat › Browse… |  |  |  |  | disabled |
| 6 | Settings › Export for Mobile |  | 06-settings-paneQrExport.png | Account Settings | 06-settings-paneQrExport-next.png |  |
| 7 | Account Settings › Mail for dummy@example.invalid |  | 07-account-account1.png | Server Settings | 07-account-account1-next.png |  |
| 7a | Account Settings › Mail for dummy@example.invalid › Choose… |  |  |  |  | disabled |
| 7b | Account Settings › Mail for dummy@example.invalid › Edit Card… | 07b-account-account1-editVCard-next.png | 07b-account-account1-editVCard.png |  |  | html dialog |
| 7c | Account Settings › Mail for dummy@example.invalid › Edit outgoing server… | 07c-account-account1-editSmtp-next.png | 07c-account-account1-editSmtp.png |  |  | tab dialog |
| 7d | Account Settings › Mail for dummy@example.invalid › Manage Identities… | 07d-account-account1-manageIdentitiesbutton-next.png | 07d-account-account1-manageIdentitiesbutton.png |  |  | tab dialog |
| 8 | Account Settings › Server Settings |  | 08-account-account1-am-server.png | Copies & Folders | 08-account-account1-am-server-next.png |  |
| 8a | Account Settings › Server Settings › Choose Folder… |  |  |  |  | a drop-down menu: not clicked |
| 8b | Account Settings › Server Settings › Advanced… | 08b-account-account1-am-server-imapAdvancedButton-next.png | 08b-account-account1-am-server-imapAdvancedButton.png |  |  | tab dialog |
| 8c | Account Settings › Server Settings › Advanced… |  |  |  |  | hidden |
| 8d | Account Settings › Server Settings › Advanced… |  |  |  |  | hidden |
| 8e | Account Settings › Server Settings › Browse… |  |  |  |  | hidden |
| 8f | Account Settings › Server Settings › Browse… |  |  |  |  | a file dialog: needs --file-dialogs |
| 9 | Account Settings › Copies & Folders |  | 09-account-account1-am-copies.png | Composition & Addressing | 09-account-account1-am-copies-next.png |  |
| 9a | Account Settings › Copies & Folders › Archive options… | 09a-account-account1-am-copies-archiveHierarchyButton-next.png | 09a-account-account1-am-copies-archiveHierarchyButton.png |  |  | tab dialog |
| 10 | Account Settings › Composition & Addressing |  | 10-account-account1-am-addressing.png | Manage spam | 10-account-account1-am-addressing-next.png |  |
| 10a | Account Settings › Composition & Addressing › Global Composing Preferences… |  |  |  |  | goes to a Settings pane: not clicked |
| 10b | Account Settings › Composition & Addressing › Edit Directories… |  |  |  |  | disabled |
| 10c | Account Settings › Composition & Addressing › Global Addressing Preferences… |  |  |  |  | goes to a Settings pane: not clicked |
| 11 | Account Settings › Manage spam |  | 11-account-account1-am-junk.png | Synchronization & Storage | 11-account-account1-am-junk-next.png |  |
| 11a | Account Settings › Manage spam › Choose Folder… |  |  |  |  | a drop-down menu: not clicked |
| 11b | Account Settings › Manage spam › Global spam settings… |  |  |  |  | goes to a Settings pane: not clicked |
| 12 | Account Settings › Synchronization & Storage |  | 12-account-account1-am-offline.png | End-To-End Encryption | 12-account-account1-am-offline-next.png |  |
| 12a | Account Settings › Synchronization & Storage › Offline folder settings… | 12a-account-account1-am-offline-selectImapFoldersButton-next.png | 12a-account-account1-am-offline-selectImapFoldersButton.png |  |  | tab dialog |
| 12b | Account Settings › Synchronization & Storage › Select newsgroups for offline use… |  |  |  |  | hidden |
| 13 | Account Settings › End-To-End Encryption |  | 13-account-account1-am-e2e.png | Return Receipts | 13-account-account1-am-e2e-next.png |  |
| 13a | Account Settings › End-To-End Encryption › Add Key… | 13a-account-account1-am-e2e-addOpenPgpButton-next.png | 13a-account-account1-am-e2e-addOpenPgpButton.png |  |  | tab dialog |
| 13b | Account Settings › End-To-End Encryption › Select… | 13b-account-account1-am-e2e-signingCertSelectButton-next.png | 13b-account-account1-am-e2e-signingCertSelectButton.png |  |  | window |
| 13c | Account Settings › End-To-End Encryption › Select… | 13c-account-account1-am-e2e-encryptionCertSelectButton-next.png | 13c-account-account1-am-e2e-encryptionCertSelectButton.png |  |  | window |
| 13d | Account Settings › End-To-End Encryption › Generate and save a CSR file as… | 13d-account-account1-am-e2e-generateCSRButton-next.png | 13d-account-account1-am-e2e-generateCSRButton.png |  |  | window |
| 14 | Account Settings › Return Receipts |  | 14-account-account1-am-mdn.png | Outgoing Server | 14-account-account1-am-mdn-next.png |  |
| 14a | Account Settings › Return Receipts › Global Preferences… |  |  |  |  | goes to a Settings pane: not clicked |
| 15 | Account Settings › Outgoing Server |  | 15-account-smtp.png |  |  |  |
| 15a | Account Settings › Outgoing Server › Add… | 15a-account-smtp-addButton-next.png | 15a-account-smtp-addButton.png |  |  | tab dialog |
| 15b | Account Settings › Outgoing Server › Edit… |  |  |  |  | disabled |
