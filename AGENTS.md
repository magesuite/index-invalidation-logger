# MageSuite_IndexInvalidationLogger

## Overview

- Module: `MageSuite_IndexInvalidationLogger`
- Namespace: `MageSuite\IndexInvalidationLogger`
- Package: `creativestyle/magesuite-index-invalidation-logger`
- GitLab repo: `magesuite/index-invalidation-logger`
- Project: reusable MageSuite module (debugging tool)
- Depends on:
  - `Magento_Indexer`: `IndexerInterface`, plugged to log invalidations and full reindexes; the indexer grid the log link is added to
  - `Smile_ElasticsuiteCore` (not declared in `module.xml`): `Client\Client::updateAliases()`, plugged to log alias switches
  - `Magento_Backend`, `Magento_Ui`: admin controller and listing (not declared)
- Admin config: Advanced > System, group `system/index_invalidation_debugger`
- ACL: none declared; the controller uses the default `Magento_Backend::admin`
- Config reader: `Helper/Configuration.php`

## Summary

Debugging tool that logs every indexer invalidation, every full reindex and every Elasticsuite alias switch together with a stack trace, the URL or CLI command and the logged-in admin user, so developers can find out what keeps invalidating indexes. Logs are shown in an admin grid linked from System > Index Management and are purged by a daily cron after a configurable retention period.

## Features

### 1. Logging invalidations and full reindexes

- Entry: `Plugin/Framework/Indexer/Indexer/LogInvalidation.php`, `afterInvalidate` and `beforeReindexAll` on `Magento\Framework\Indexer\IndexerInterface`, global `etc/di.xml`, no sortOrder
- Config: `system/index_invalidation_debugger/is_logging_enabled`, default `1` (on after install)
- DB: `index_invalidation_log` (`context` JSON, `executed_at`, `stacktrace_id`), `index_invalidation_log_stacktrace` (`stacktrace`, md5 `hash`)
- Logic:
  - the stack trace is built from an exception's `getTrace()` without arguments, so identical call paths share one stacktrace row (dedup by hash, `Model/ResourceModel/InvalidationLogStacktrace.php`)
  - context: `index`, `type` (`invalidation` / `full_reindex`), `url` (web) or `cli` + `command` (`$_SERVER['argv']`), `admin_user` (`Model/Command/GenerateBasicLogData.php`)
  - `InvalidationLog` resource model moves `stack_trace` out of the context in `_beforeSave`
- Gotchas:
  - one insert per invalidation on a hot path; keep logging off on production unless investigating
  - the context is stored as JSON in `context`; the grid's fulltext search is a `LIKE` on that column

### 2. Logging Elasticsuite alias switches (KRG-2508)

- Why: extra logging to debug when search index aliases are switched
- Entry: `Plugin/Smile/ElasticsuiteCore/Client/Client/LogUpdateAliases.php`, `afterUpdateAliases` on `Smile\ElasticsuiteCore\Client\Client`, global `etc/di.xml`
- Logic:
  - `index` = JSON of the alias actions, `type` = `Update aliases`
- Gotchas:
  - does not check `is_logging_enabled`; alias switches are always logged

### 3. Admin log grid

- Entry: route `index_invalidation_logger/log/index` (`etc/adminhtml/routes.xml`, `Controller/Adminhtml/Log/Index.php`), layout `view/adminhtml/layout/index_invalidation_logger_log_index.xml`, listing `view/adminhtml/ui_component/index_invalidation_log_listing.xml`; link on the indexer grid via `view/adminhtml/layout/indexer_indexer_list.xml`
- Logic:
  - `Model/ResourceModel/InvalidationLog/Collection.php` joins the stacktrace table and builds HTML for `type`, `extra` and `stack_trace` in `_afterLoad`; stack traces open in a modal (`templates/log/modal.phtml`)
- Gotchas:
  - columns use `ui/grid/cells/html` and the collection does not escape URL, CLI command or stack trace (see Known inaccuracies)
  - no own ACL resource: every admin user can open the grid

### 4. Retention cron

- Entry: `Cron/LogsCleanup.php`, job `clean_index_invalidation_logs` (`etc/crontab.xml`, group `default`, `35 0 * * *`), logic in `Model/Command/CleanLogs.php`
- Config: `system/index_invalidation_debugger/logging_retention_period`, default `3` (days)
- Logic:
  - runs only while logging is enabled; deletes logs older than N days, then stacktraces no log references
- Gotchas:
  - with logging switched off, old logs are never purged

## Known inaccuracies

- XSS risk in the admin grid: the request URL (from storefront requests too), the CLI command and the stack trace are rendered as raw HTML
- `etc/module.xml` sequences only `Magento_Indexer`; `Smile_ElasticsuiteCore` is plugged without a sequence entry or composer requirement
- `index_invalidation_log.context` has the column comment "Access Token"
- the `executed_at` column uses an `integer` filter for a date value
- MGS-5282 ("Add support for PHP 8.3") is cited by the commit that added stacktrace cleanup and `db_schema_whitelist.json`; the ticket does not describe that change

## Tests

- None
