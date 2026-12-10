# Bypass Constrained Language Mode

## Constrained Language Mode - CLM

* 3 distinct levels
  * FullLanguage (default)
  * RestrictedLanguage
  * NoLanguage
* The language mode of the current PowerShell session or prompt
  * _**$ExecutionContext.SessionState.LanguageMode**_
* Under ConstrainedLanguage
  * In whitelisted : Full Functionality
  * Not in whitelisted : Numerous Restrictions
