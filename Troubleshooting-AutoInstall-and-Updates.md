# Troubleshooting: AutoInstall and updates

Problems with automatic installation on cPanel and with module updates. Back to [Troubleshooting](Troubleshooting).

## AutoInstall

| Symptom | Cause | Fix |
|---------|-------|-----|
| "The domain ... was not found in any of your cPanel accounts" | The domain is not on an active cPanel service of this client in WHMCS. | Add it in cPanel and refresh the list, or use manual enrollment. |
| Certificate error when connecting to the server | The WHM server certificate is self-signed, expired, or the server is added to WHMCS by IP. | Fix the server certificate (recommended), or allow self-signed servers in [Settings > Automated SSL](Settings-Automated-SSL). |
| A task is in Error (after 5 attempts) | Server unreachable, domain removed from cPanel, WHM certificate error ... | Read its message on **More > Automation Queue**, fix the cause and click **Reset Task**. See [AutoInstall SSL](AutoInstall-SSL#automation-queue-page). |
| Wildcard switched to e-mail | The DNS zone in cPanel is not the authoritative one. | The client approves by e-mail. |
| Automatic installation disabled | The client reissued with their own CSR, so the module has no matching key. | The client installs manually, or reissues again keeping the automatic installation. |
| "Auto Reissue Failed" e-mail | The automatic reissue before expiry failed after all attempts. | Check the task message on the Automation Queue, fix, **Reset Task**; or reissue by hand. |

## Updates

**The Module update page says an automatic update is not possible.**
- *Cause:* a server check failed (Windows, folders not writable, the site cannot reach itself, OPcache).
- *Fix:* read the failed check, or use the manual update described in [Updating the Module](Updating-the-Module#manual-update).

**After a manual update the pages show errors.**
- *Cause:* OPcache keeps old files, or only one of the two folders was replaced.
- *Fix:* ask your host to restart PHP, and make sure both `modules/addons/GGSModule` and `modules/servers/GGSModule` were replaced.

**The module is missing after an update stopped half way.**
- *Fix:* run `php modules/.ggsmodule-update/recover.php` from the WHMCS folder, or load a module page: the module repairs this by itself. See [Updating the Module](Updating-the-Module#if-an-update-stopped-half-way).

## Related pages

- [AutoInstall SSL](AutoInstall-SSL)
- [Updating the Module](Updating-the-Module)
