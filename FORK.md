# openHR fork record

[openHR](https://github.com/opensoft/openHR) is a fork of [Frappe HR](https://github.com/frappe/hrms). The upstream project credits Frappe Technologies and the Frappe HR contributors. Attribution and the GPL-3.0 license are available in the inherited [README](README.md) and [license text](license.txt).

## OpenPractice QA reference

OpenPractice's native T-26 staffing acceptance used the openHR tag [v15.64.3](https://github.com/opensoft/openHR/tree/v15.64.3), which points to commit [`0a54d2c7b8b6043e2705b6f557b6ed65260670dd`](https://github.com/opensoft/openHR/commit/0a54d2c7b8b6043e2705b6f557b6ed65260670dd). The [upstream tag](https://github.com/frappe/hrms/tree/v15.64.3) points to the same commit. Use the commit to reproduce that test. [T-26 acceptance evidence](https://github.com/opensoft/openPractice-spec/blob/de65b804297fc5875ca016a2aceab789e47a0412/openspec/changes/add-staff-scheduling-and-hr-integrations/tasks.md#t-26-validation-evidence)

The [`openhr_ext` companion app](https://github.com/opensoft/openPractice-code/tree/1cfa7fb1e358a55145763bbcd94ce51f8141d9ae/integrations/openhr_ext) carries the openPractice-specific Frappe hooks and staffing readbacks used in that test. OpenPractice connects through the [staff schedule provider contract](https://github.com/opensoft/openPractice-spec/tree/de65b804297fc5875ca016a2aceab789e47a0412/contracts/staff-schedule-provider/1.0). General Frappe HR fixes belong in upstream.

## Version 15 maintenance

The [upstream release check](.github/workflows/track-version-15-upstream.yml)
runs monthly and can also run on demand. It verifies merge compatibility
between the latest published stable Frappe HR v15 release and openHR's
`version-15` branch and records both exact commits.

When the check finds a newer release, use those commits to open a
maintenance pull request to `version-15`. Review the upstream changes and
inherited CI before merging. Qualify the selected release with the companion
app and native T-26 test before changing the OpenPractice QA reference.
